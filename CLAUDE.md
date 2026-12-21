# CLAUDE.md

Guidance for Claude Code sessions in this repository.

## What this is

`retry` is a Home Assistant custom integration (distributed via the Home Assistant Marketplace, domain `retry`) that adds two actions:

- `retry.action`: the engine. It calls one inner action (`action: light.turn_on`, …) and retries it on failure with a templated backoff. Optionally it validates the result (`expected_state`, `validation`) and runs `on_error` after the final failure.
- `retry.actions`: the UI-friendly wrapper. It walks a script `sequence`, rewrites every `call_service` step into a `retry.action` call carrying the shared retry parameters (the step's own data goes into `inner_data`, so it can't collide with retry's parameter names), and runs the result as an ad-hoc `script.Script`.

README.md is the user-facing spec for every parameter. Keep it in sync with the code.

## Layout

| Path | Role |
|------|------|
| `custom_components/retry/__init__.py` | Almost all logic: schemas, `RetryParams` (parse/validate, target resolution), `RetryAction` (per-entity retry loop), `_wrap_actions` (retry.actions rewriting), service registration in `async_setup` |
| `custom_components/retry/config_flow.py` | Single-instance config flow + options flow (`disable_initial_check`, `disable_repair`) |
| `custom_components/retry/const.py` | Constants / parameter names |
| `custom_components/retry/diagnostics.py` | Returns the options |
| `services.yaml`, `strings.json`, `translations/*.json`, `icons.json` | Action UI metadata. `translations/en.json` mirrors `strings.json` with the `[%key:…%]` references expanded |
| `tests/test_init.py` | Nearly all behavior tests (~90 cases) |
| `tests/common.py` | Test helpers (`MockConfigEntry`, …) re-exported from the installed pytest package |
| `config/configuration.yaml` | Dev HA instance config for `scripts/develop` |

## Commands

```bash
scripts/setup            # rebuild .venv (uv, symlinked to its cache): pytest-homeassistant + pytest-cov (pre-releases allowed), ruff, mypy, pyright, prek; install hooks
scripts/lint             # ruff format + ruff check --fix + mypy --strict custom_components/retry + pyright (everything)
scripts/lint --no-fix    # what CI runs
pytest                   # pytest.ini adds --cov ... --cov-fail-under=100 (100% line coverage is REQUIRED)
pytest tests/test_init.py -k retry_id -o addopts=""   # quick targeted run without the coverage gate
scripts/develop          # run a dev HA on :8123 with ./config
```

`scripts/lint`, `scripts/develop` and the hooks use `.venv` on their own. Activate it (`source .venv/bin/activate`) before running `pytest` or other tools.

The pre-commit hooks (`prek.toml`) run lint and the full pytest suite.

## Architecture notes (non-obvious)

- **Services are registered in `async_setup`**, not per entry. Each call looks up the single config entry (`get_config_entry()`) and fails with `ServiceValidationError` if the entry is missing or not loaded. When no entry exists, `async_setup` starts an import flow (the `retry:` YAML key or the UI both end up with one entry).
- **Callers render templates before the handler runs.** When `retry.action`/`retry.actions` is called from an automation or script, HA's `template_complex` / `render_complex` renders every `{{ }}` string nested anywhere in `data` *before* the service handler runs. That is why `backoff` and `validation` use the special `[[ … ]]` / `[% … %]` / `[# … #]` syntax, converted by `_fix_template_tokens`. It lexes the string with a plain Jinja environment whose delimiters are the artificial tokens, and replaces only the delimiter tokens, so brackets inside the template (nested lists, string literals) are kept. The catch: `on_error` templates and templates inside a `retry.actions` `sequence` are rendered by the caller, with the caller's variables. `{% raw %}` defers them (`_wrap_actions` skips its early `RetryParams` validation for steps containing templates, `is_complex`, since unrendered templates would fail the inner action's schema). It also skips steps with a literal `enabled: false`, and ignores `ServiceNotFound` there: like HA, a missing action fails only when its step runs, so a branch which isn't taken can't fail the call. Extending `[[ ]]` to `on_error`/`sequence` was rejected: the special syntax is a hack that shouldn't spread beyond `backoff`/`validation`.
- **Full script validation.** The schemas only run `cv.SCRIPT_SCHEMA`. The handlers also run `script.async_validate_actions_config()` (the async part automations get), on the `retry.actions` `sequence` and on `retry.action`'s `on_error`. It's required for device actions/conditions, e.g. to resolve the entity registry ID the UI stores to an entity_id.
- **Extra keys.** `retry.action` allows them: they are the inner action's data. `retry.actions` rejects them (like HA's own action schemas), so a typo such as `retires` fails instead of being ignored. It only drops the frontend's `metadata`, as HA's schemas do.
- **`retry.actions` keeps `on_error` raw.** `_script_schema_validate_only` validates it but passes the original structure on, so it isn't double-converted into `Template` objects.
- **Target resolution** (`RetryParams._entity_ids`): a string `entity_id` is first normalized, best-effort, with `cv.comp_entity_ids`. That way comma-separated/padded ids and any-case `ALL`/`NONE` resolve like their canonical forms. Strings entity services would reject (e.g. `""`) are used as-is. Only strings have non-canonical forms; list items are lowercased by the target helper. It then uses `homeassistant.helpers.target.async_extract_referenced_entity_ids` (HA already expands old-style `group.*` and `GenericGroup` entities). `_expand_group` additionally expands group-*platform* entities (light/switch/… groups) through their `entity_id` attribute. Indirect references (area/device/floor/label) are filtered to the action's domain/integration, except `homeassistant.*`. The target's `exclude` block (HA 2026.11+) is resolved once, by `async_extract_excluded_entity_ids` (a no-op fallback on older HA), and subtracted both before and after `_expand_group` (HA's referenced helper gets the target without it), and from `entity_id: all`. Excluded group-platform entities are deliberately not expanded, like in HA: native HA still calls the members of an excluded light group targeted via an area, and retry must not silently skip them. An exclude block alone isn't a target (`_has_target`). Each resolved entity gets its own `RetryAction` loop, run with `asyncio.gather`.
- **Splitting is deliberately not automatic.** Every action with a target field is split per entity unless `ignore_target` is set. Detecting "real" entity actions (e.g. `cv.is_entity_service_schema()`) was tried and rejected: plain actions registered with `hass.services.async_register` give no signal whether `entity_id` is a target (`ffmpeg.start`, `homeassistant.turn_on`) or a parameter (`logbook.log`), so any rule misclassifies some actions and makes the behavior harder to predict. The README tells users when `ignore_target` is needed.
- **All exceptions are retried, deliberately.** Classifying errors as permanent (e.g. `ServiceValidationError`, `Unauthorized`) was rejected. It's another magic list that some integrations would defeat by raising those errors for temporary conditions, and the cost of retrying a permanent error is only time and log noise, since the same exception surfaces at the end.
- **Availability and state checks use `Entity` objects** from `hass.data[DATA_INSTANCES]` (`_get_entity`), not the state machine. This matches HA's own "skip unavailable entities" logic in `entity_service_call`.
- **`retry_id`** (default: entity_id, else the action name) lives in the module-global `_running_retries: {retry_id: (context.id, count)}`. A newer call with a different `Context` takes ownership. The older loop notices at its next attempt boundary and raises `IntegrationError`. Loops sharing a context (e.g. several entities of one call) share the counter. `async_retry` releases the ID in a `finally`, so cancellation and errors on the failure path (e.g. `on_error`) don't leave a stale entry.
- **The backoff is rendered in advance** (`RetryAction._backoffs`), for all attempts, when the action starts. It can therefore fail only before the 1st attempt, and must not depend on states or time.
- **Repairs** are created on the final failure. The issue id is the SHA-256 of `str(RetryAction)`, which includes the inner action data, so identical actions share a ticket. The readable string is the `action` placeholder. They're persistent and fixable: "fixing" is HA's default `ConfirmRepairFlow` (used since retry has no `repairs.py`), so the user acknowledges the ticket with Submit, which deletes it. They're deliberately never deleted automatically, e.g. on a later success: a ticket reports that an action failed even after all retries (e.g. a flaky device or wireless link), which stays relevant after the next run succeeds.
- `TargetSelection` is imported with a fallback to `TargetSelectorData`. Older HA (e.g. 2025.8) only has the latter, which is deprecated in current HA and breaks in 2026.12.

## Rejected on purpose

Decisions from a code review (2026-10), so they aren't proposed again. The bigger ones (automatic per-entity splitting, permanent exceptions, `[[ ]]` beyond `backoff`/`validation`, clearing repairs on success) are explained in the notes above.

- **Filtering `homeassistant.turn_on/off/toggle` indirect targets to supporting domains:** correct only for those three actions; for `reload_config_entry` it would drop every entity. Documented in the README instead.
- **Including unloaded registry entities in indirect targets:** orphaned registry entries are common and would make area-wide calls fail. Like HA, indirect targets cover loaded entities only (documented).
- **Restricting `event` steps in `retry.actions`/`on_error` for non-admins:** non-admins can already trigger any automation with `automation.trigger`.
- **Stopping running loops when the config entry unloads:** HA checks the entry only when an action call starts, and has no mechanism to stop calls in progress.
- **Propagating `stop` out of `retry.actions`:** no clean way (the sequence is a separate top-level script). Documented.
- **Patching a module-level `sleep` alias in tests:** it would change the product code for the tests, and make HA's own sleeps real.
- **Pinning `hassfest@master`/`hacs/action@main`:** the officially documented refs; hassfest must track current HA rules.
- **Deferred until someone needs them:** a per-attempt timeout, an opt-in retry on `ServiceNotFound`, and a `_running_retries` snapshot in diagnostics.

## Testing conventions

- The fixtures (`hass`, `hass_client`, `freezer`, …) and helpers (`MockConfigEntry`, …) come from HA core's `pytest-homeassistant` package (released with HA, same version numbers, 2026.11+). It replaced `pytest-homeassistant-custom-component`, discontinued after 0.13.375 (HA 2026.10.4). Test files import these helpers from `tests/common.py`. It re-exports them from `pytest_homeassistant.common`, falling back to `pytest_homeassistant_custom_component.common` only when `pytest_homeassistant` itself is missing (the minimum-version job, see "Compatibility"). Add new helpers there. `TYPE_CHECKING`-only imports (e.g. `pytest_homeassistant.typing`) need no fallback. `pytest.ini` follows the package's recommended config, including `-p no:respx` (HA must install its httpx alias before respx is imported). The autouse `enable_custom_integrations` wrapper in `conftest.py` is needed only by the old package. The `hass` fixture uses `tests/testing_config` as its config directory, where HA writes its default blueprints (git-ignored).
- `tests/test_init.py::async_setup()` loads the integration plus template binary sensors (`binary_sensor.test` = on, `binary_sensor.test2` = off; `binary_sensor.test` has the label "Test Label", id `test_label`). It registers a mock `test_service` under the `retry`, `binary_sensor`, `template` and `homeassistant` domains (raises `RetryTestMockError` unless `raises=False`), plus `retry.test_on_error_service`. It returns the list of received `ServiceCall`s. `async_call()` calls `retry.action` (or `retry.actions` with `plural=True`) and suppresses the expected errors.
- The autouse `sleep` fixture patches `asyncio.sleep` **globally**: `custom_components.retry.asyncio` *is* the asyncio module. Backoffs therefore take no time, and `sleep.await_args_list` also records HA-internal sleeps.
- `tests/conftest.py` fails any test that logs WARNING or above, unless the message starts with an allow-listed prefix. Use `@pytest.mark.allowed_logs(["prefix", ...])` for expected warnings.
- Coverage must stay at 100% (`.coveragerc` excludes `if TYPE_CHECKING:` and `except ImportError:`).
- Tests must also pass on the minimum HA version (see "Compatibility"): use `from __future__ import annotations` in test files, and make assertions on behavior which differs between versions conditional (e.g. `hasattr(script.Script, "async_unload")`).

## Compatibility

- Declared minimum is HA **2025.8** (`hacs.json`); dev and CI run the latest HA on Python 3.14 (`.ruff.toml` targets py314). CI (`validate.yml`, "Tests (minimum Home Assistant version)") also runs the tests on the minimum, without the coverage gate, since some code runs only on newer versions.
- To test on the minimum version: `uv venv --python-preference only-managed --python 3.13 <dir>`, then `uv pip install "pytest-homeassistant-custom-component==0.13.272" "pycares<5"` (0.13.272 pins HA 2025.8.3), and run `pytest --no-cov`. `pytest-homeassistant` exists only from HA 2026.11, so the minimum stays on the old, discontinued package until the minimum is raised to 2026.11 or later; then switch the job to `pytest-homeassistant==<that version>` and drop the fallback in `tests/common.py` and the `enable_custom_integrations` wrapper. Raising the minimum means updating `hacs.json`, this pin and the CI job.
- `pytest-homeassistant` requires Python 3.14.2+, and each release pins its HA version (pre-releases included, e.g. betas).
- APIs that changed across versions: `Script.async_unload()` exists only from HA 2026.5 (2026.4 and older have no public way to unload an ad-hoc `Script`, so `_async_run_script` unloads only when it's available and older versions keep leaking one `Script` per run). `TargetSelection` is missing in 2025.8 (hence the fallback import). The target `exclude` block and `async_extract_excluded_entity_ids` exist only from HA 2026.11 (fallback import; the exclude tests are skipped on older versions).
- HA 2026.9 replaces `voluptuous` with the `probatio` shim at `import homeassistant`. In standalone scripts, import `homeassistant` before `voluptuous`, or schema compilation fails.

## Conventions

- ruff with `select = ["ALL"]` (see `.ruff.toml`) and `mypy --strict` (product code). pyright (`standard`, see `pyrightconfig.json`) checks the product and the tests; the same file configures Pylance in the editor. Docstrings on everything. Match the existing style of `noqa` comments for FBT and PLR rules.
- Adding or changing a parameter means updating `const.py`, the schema in `__init__.py`, `services.yaml` (both `action` and `actions`), `strings.json` **and** `translations/en.json`, `README.md`, and tests. The other translations (`he`, `pt`, `sk`) are community-maintained and partly incomplete.
- Spell-checking runs on everything (cspell). Add new words to `.cspell.json`.
- Releases: publishing a GitHub release runs `release.yml`, which writes the tag into `manifest.json` `version` (it's `1.0.0` in git) and uploads `retry.zip`.

## Working with a live Home Assistant

Sessions may have a Home Assistant MCP connector attached to the maintainer's **production** instance. That instance uses `retry.action`/`retry.actions` in dozens of automations. Harmless test calls are OK (log entries are fine), but don't change the system meaningfully:

- Use temporary helpers/scripts, pass `repair: false`, and delete everything afterwards.
- Never touch real devices, e.g. area-wide `homeassistant.turn_off`.
