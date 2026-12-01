# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Home Assistant custom integration (distributed via HACS) for Klereo swimming pool
controllers. The component lives in `custom_components/klereo/` and is copied as-is to
the same path under the Home Assistant host's `config/`. The root holds `README.md`,
`hacs.json` (HACS reads it there, never inside the component), `LICENSE`,
`.github/workflows/`, `pytest.ini`, `ruff.toml`, `.coveragerc` and `tests/`. There is no
build system; `tests/` holds a pytest suite that runs against a stub Home Assistant, and
`.github/workflows/validate.yml` runs it.

**ruff** is the linter: `pip install -r requirements-lint.txt` then `ruff check .` from
the root. `ruff.toml` selects the rules that find mistakes — pyflakes, syntax errors,
bugbear — and nothing that restyles: there is no `ruff format` and no import sorting,
the code keeping its own layout. The suites' one-line `a; b` style and their lambdas
called within the loop that defines them are exempted under `tests/`. ruff is pinned
there, so a release adding a rule cannot turn CI red by itself; Dependabot proposes the
bumps.

All source paths below are relative to `custom_components/klereo/`.

## Testing changes

`pip install -r requirements-test.txt`, then `python -m pytest` from the root, runs the
suite in `tests/`. That file is **pytest, `requests` and `voluptuous`**, plus `pytest-cov` for CI — no Home
Assistant, no network. `tests/klereo_stub.py` installs fake `homeassistant.*` modules into
`sys.modules`, and `tests/conftest.py` imports it before anything else so the component's
own imports resolve against the stub. **`requests` is deliberately not stubbed**: it is
the integration's own runtime dependency — Home Assistant itself ships it, which is why
`manifest.json` lists **no requirements** (hassfest rejects a core dependency there) — four
modules import it at module scope, and the `KlereoAPI` suites drive the real library with a
monkeypatched session rather than a fake exception hierarchy — `test_api.py` scripts its
replies to walk the JWT renewal and replay, the one path that leads a user to reauth. `voluptuous` is real for
the same reason: the flows build their forms with it, and `test_options.py` fills them
in to check the defaults and the required fields.
The stub also carries the fakes the suites drive the code with: `Api` (records every
call and can be told what `command_status` should answer), `Coordinator`, `Hass` (whose
`keep_tasks`/`run_tasks` let a test step through a background confirmation) and
`FakeEntry`, plus `ConfigEntries` and `ConfigEntryData` for the flows and the setup,
and the `ConfigFlow`/`OptionsFlow` bases and selectors those import. `conftest.py` additionally patches `asyncio.sleep` to a no-op, so the seven
`COMMAND_POLL_DELAYS` waits cost nothing.

Assertions go through the `check` fixture rather than bare `assert`: it records every
failure and reports them together at the end of the test, so one run tells you all of
what broke instead of only the first. A suite is one test function taking `check` and
ending on `check.assert_ok()`. `tests/README.md` lists what each suite covers.

The suites were written against the tables and resolvers, not against captures, and that
is deliberate: **no observed mode list ever matched the one the codeowner supplied**, so
a test asserting what a pool was seen doing would pin the wrong rule. They assert the
firmware's rules, the payload-driven variants, the refusals and the optimistic/confirm
dance. When a rule legitimately changes, the failing suite is the record of the old one —
update it and say so, rather than reading it as a regression.

What that suite does **not** do is exercise Home Assistant itself. **`tests_ha/`** does:
the same integration inside a real Home Assistant via
`pytest-homeassistant-custom-component`, with only Klereo faked (`tests_ha/pool.py`, a
synthetic payload that also applies the writes it receives). It covers entity
registration, the device, the registry flags, the flows end to end, reload, the
coordinator's real scheduling, the services and the translation loader. Run it with
`pip install -r tests_ha/requirements.txt` then `python -m pytest -c tests_ha/pytest.ini
tests_ha` — **the `-c` is required**, the two suites cannot share a process, the stub
replacing `homeassistant.*` in `sys.modules`. `tests_ha/requirements-min.txt` installs
Home Assistant 2024.11.0 on Python 3.12, and CI runs both. **Its first run on 2024.11
caught a real bug**: the options flow read `self.config_entry`, which Home Assistant only
provides from 2024.12, so it now reads the entry through `self.handler`, and the stub's
`OptionsFlow` refuses `config_entry` so the stubbed suite catches it too. Anything that
touches a Home Assistant API belongs in a `tests_ha/` test, run against **both** versions.
`tests_ha/README.md` lists its suites and the two things to know when writing one
(background tasks, clock margins).

The HTTP calls themselves are still faked by both. For those, and before any release, still copy `custom_components/klereo/` into a
running Home Assistant's `config/custom_components/`, restart HA, add the integration via
the UI config flow (username / password / poolID), and read the logs. Everything logs through `logging.getLogger(__name__)`, so raise the
`custom_components.klereo` logger to `debug` in `configuration.yaml` when debugging.
**INFO is kept for what someone asked for** — a `SetOut`/`SetParam`, an interval change —
and everything routine is DEBUG: the poll every five minutes, setup, a JWT renewal, the
servers' replies and each entity added. The username is an email address and is never
logged. Log with `%s` arguments, not f-strings.

`.github/workflows/validate.yml` runs **ruff**, **pytest** (on Python 3.12 and 3.13), the
**`tests_ha/` suite** (Home Assistant 2024.11.0 and latest), **hassfest** and the
**HACS action** on every push to `main`, every PR and weekly. Both suites run under
**coverage** (`--cov`, configured in `.coveragerc`), each held to an 80% floor on its
own since each covers what the other cannot — the stubbed one at 90%, the Home Assistant one at 84% — and each job writes its
table to the run summary. The workflow's token is read-only. Actions are **pinned to a
commit SHA** with the version in a comment, which Dependabot (`.github/dependabot.yml`)
moves together; hassfest and the HACS action stay on their branches, being wrappers
around floating images (`ghcr.io/home-assistant/hassfest`, `ghcr.io/hacs/action:main`)
that a SHA would not pin. Dependabot also bumps `requirements-lint.txt`, monthly rather than weekly, ruff shipping a patch most weeks. Its pip
`directory: /` reads `tests_ha/` too, so `requirements-min.txt`'s three pins —
`pytest-homeassistant-custom-component` (the release installing the minimum Home
Assistant), `josepy` and `pycares` — are **ignored by name** in `dependabot.yml`; their
first bumps, PRs #16 to #18, would have dropped the minimum from CI or brought back the
failures the pins fix. A new deliberate pin there needs its own `ignore` line. hassfest is strict about `manifest.json`: keys must read
`domain`, `name`, then alphabetical; `requirements` must not list a package Home
Assistant itself depends on — `requests` sat there until hassfest started rejecting it in
October 2026, failing a weekly run with no commit of ours; and an integration defining `async_setup` must also
define a `CONFIG_SCHEMA` — this one has neither, being config-entry only, and declares
`cv.config_entry_only_config_schema(DOMAIN)`. The HACS action additionally requires the
repository itself to carry a description, topics and a license, none of which live in the
tree. Its `brands` check is ignored permanently: that repository no longer accepts custom
integrations.

Bump `version` in `manifest.json` when publishing a release that HACS should pick up.
**Tags read `X.Y.Z`, with no "v"**, and releases are titled `vX.Y.Z`;
`.github/workflows/release.yml` runs `.github/scripts/check_release.py` on every release
published or edited, and fails it when the tag carries a "v", when it differs from the
manifest's `version` at that tag, or when a `compare/A...B` link in the description names
something that is not a tag or does not end at the release — 1.5.1 first shipped with
`compare/v1.5.0...v1.5.1`, a link to nothing. A title off the convention, or a link not
starting at the previous release, only warns. It runs once the release exists, so it
reports rather than prevents: fix the release, and the `edited` run confirms it.
`hacs.json` declares the minimum Home Assistant version (2024.11.0, set by the
`config_entry` argument the coordinator is built with — it was added in that release and
raises `TypeError` on 2024.10 and earlier); raise it if newer HA APIs are adopted.

## Architecture

Cloud polling against the Klereo Connect PHP endpoints. The server is per config entry:
the `user` step offers `DEF_SERVER` (`https://connect.klereo.fr`) and accepts any other,
so a dev or staging server can be pointed at. `KlereoAPI._base_url()` trims it and appends
`KLEREO_PATH` (`/php`), tolerating a trailing slash or an already-typed `/php`. An entry
created before this existed has no `server` key and falls back to production, so nothing
migrates. **The credentials are sent wherever this points**, so treat a typo there as a
credential disclosure, not just a connection failure.

- `klereo_api.py` — `KlereoAPI`, the only networking layer. Plain **synchronous**
  `requests`; it must never be called directly from the event loop. Auth is lazy: every
  `get_index()`/`list_pools()` need no poolID — that is what lets the config flow list an
  account's pools before one is chosen, and why `poolid` is optional on the constructor.
  Every
  authenticated call goes through `_post()`, which lazily calls `get_jwt()` (the SHA-1 of
  the password POSTed to `GetJWT.php` — the API is **built from that hash**, the entry's
  `password_hash`, and never sees the password; `hash_password()` makes it — with
  `version` set to `HA_VERSION`, the integration's own version from `manifest.json`,
  digits only, then `-HA`: `170-HA` for 1.7.0, so the server can tell releases apart;
  `const.py` reads the manifest at import, so a release bump is the only edit), sends `Authorization: Bearer <jwt>`, and on a 401/403
  clears the token and replays the request **once** before `raise_for_status()`. Every
  request carries `timeout=HTTP_TIMEOUT` (30 s) so a hung server cannot pin an executor
  thread, and all of them share one `requests.Session` so the five endpoints stop paying
  for a TLS handshake each. Note `self.jwt` is mutated from executor threads: a poll and a
  switch press overlapping can both renew it, which costs a spare `GetJWT` but is
  otherwise harmless — there is no lock. `turn_on_device`/`turn_off_device` are thin wrappers over `set_out()`.
  Failures raise `KlereoAuthError` (bad credentials, refused JWT) or `KlereoError`
  (anything else) — never a raw `KeyError`/`IndexError`. The API also answers *some*
  failures with HTTP 200 and an error payload, so `_payload_error()` inspects the body;
  when that error text matches `AUTH_HINTS` it is treated like a 401. **Those hints are a
  heuristic** — no real expired-token payload has been observed yet, so confirm them
  against a live capture before relying on them.
- `__init__.py` / `coordinator.py` — `async_setup_entry` builds the `KlereoAPI` and a
  `KlereoCoordinator`, the `DataUpdateCoordinator` subclass that carries it as `.api` and
  whose `_async_update_data` wraps `api.get_pool` in `hass.async_add_executor_job` (this
  is the bridge between HA's async world and the blocking `requests` calls), polling at
  `scan_interval(entry.options)` — `UPDATE_INTERVAL` (300 s) unless the options flow set
  another, clamped to `SCAN_INTERVAL_MIN`..`MAX` (300..3600 s). **The floor is the default** — the
  codeowner's call, every poll being a request to the Klereo server: the interval can be
  lengthened, never shortened below 300 s. **The coordinator is the entry's
  `runtime_data`** — the platforms take the payload and the API from it, the listener
  and the diagnostics read it with `getattr(entry, "runtime_data", None)`, and Home
  Assistant drops it on unload; nothing lives in `hass.data`.
  `PLATFORMS = ["sensor", "switch", "number", "select"]`. Each declares
  `PARALLEL_UPDATES`: 0 for `sensor`, which only reads the payload, and 1 for the three
  that write, so a scene driving several outs sends its `SetOut`s to the Klereo server
  one after the other rather than all at once.
  `async_migrate_entry` takes a **version 1** entry, which stored the password, to
  **version 2**, which stores `password_hash` — the same hash `GetJWT` was always sent, so
  nobody retypes anything. Home Assistant refuses an entry newer than the flow's
  `VERSION`, so going back to a release before 1.6.0 means adding the pool again; the
  migration itself returns `False` on anything above 2. The hash still opens the account,
  being exactly what the server checks: it is a secret, redacted from the diagnostics,
  and what it buys is that a password reused elsewhere is no longer kept in clear.
  The coordinator's update maps `KlereoAuthError` to `ConfigEntryAuthFailed` (triggering the
  reauth flow) and `KlereoError`/`RequestException` to `UpdateFailed`.
  `async_entry_updated` is the entry's update listener, and it **reloads only when the
  interval changed**: Home Assistant calls it on every `async_update_entry`, the reauth
  and reconfigure steps included, and those reload on their own — comparing the options
  with the coordinator's `update_interval` is what keeps them from reloading twice.
- `diagnostics.py` — the **Download diagnostics** file. **The pool payload is kept by
  allowlist, not redacted by denylist**: `PAYLOAD_KEYS` names the top-level keys the
  integration reads, every other key is listed by name in `pool_other_keys` and never
  shown, because `GetPoolDetails` carries the owner's address, the installer and the
  billing and nobody has enumerated all of it. Kept keys that still identify someone —
  `poolNickname` (also the entry's title), `podSerial`, `register` — go through
  `async_redact_data` with the credentials, so they read `**REDACTED**` rather than
  vanish. **A top-level key the integration starts reading must be added to
  `PAYLOAD_KEYS`**, or it will be missing from every diagnostics file; `tests_ha/
  test_diagnostics.py` plants an address, an email and an IBAN and checks none reaches
  the download.
- `entity.py` — `klereo_device_info()`, the single source of the device every entity of a
  pool attaches to (`identifiers={(DOMAIN, str(poolid))}`, named from `poolNickname`).
  Its `configuration_url` is the **entry's own server**, through
  `klereo_configuration_url()` — `/php` and trailing slashes trimmed, anything that is not
  http(s) falling back to production — so a pool on a dev server links there.
  Both platforms build it once in `async_setup_entry` and pass it to each entity. Optional
  fields are only set when the payload carries them, so a missing one is absent rather
  than the string `"None"`: `sw_version` from **`tabSW`**, the board software version like
  "212D" — *not* `PodSW`, which is the pod application number — `hw_version` from
  **`tabHW`**, the board's hardware revision, and `serial_number` from `podSerial`. A
  value belongs here rather than among the diagnostic sensors exactly when `DeviceInfo`
  has a field for it. `DeviceInfo` has no free-form field, so the pool's `register.pin`, its
  `device` number, its `params.VolumeEau` water volume and the four runtime counters are
  published as **diagnostic sensors** instead (`INFO_SENSORS` in `sensor.py`), which is how Home Assistant surfaces
  extra device metadata on the device page. Each row is an
  `InfoSensor(key, label, getter, icon, unit, enabled, device_class, state_class)`,
  everything that varies living in the row rather than in subclasses. A row whose getter returns `None` creates no entity,
  so a missing value is absent rather than shown as `"None"` — but `0` is a real answer
  and does create one. A row's icon is applied **only where it carries no
  `device_class`**, the same rule `KlereoSensor` follows — the filtration runtime has one
  and so takes Home Assistant's. `enabled=False` — the water volume — still
  registers the entity, one click away on the device page, but keeps it out of the
  recorder until asked for; a fixed property of the installation does not deserve a row
  every poll. **That flag is read only when an entity is first registered**, so changing it
  later leaves existing installs as they are. `device` is the slot on the physical pod: the two systems sharing a `podSerial`
  and a `pin` are device 0 and device 1.
  **The device is keyed on the poolID, and must stay that way**: one physical pod can serve
  several systems — two captured pools share a `podSerial` and a `register.pin` — so keying
  on the serial would merge them into a single device. Two HA devices showing the same
  serial is correct here, and the registry only enforces uniqueness on `identifiers`.
  `DeviceInfo` is imported from `helpers.device_registry`, its canonical home;
  `helpers.entity` only re-exports it.
- `config_flow.py` — the `user` step takes credentials only and calls `list_pools()`,
  then the `pool` step offers what the account holds, minus what is already configured,
  through a `SelectSelector` in dropdown mode — a combo box that filters as the user types,
  which `vol.In` does not, and a professional account can hold hundreds of pools. Options
  are pre-sorted by name case-insensitively, hence `sort=False`.
  A `KlereoError` there (not a `KlereoAuthError`, which is a real credential failure)
  routes to the `manual` step, where the poolID is typed as before — GetIndex being down
  must not block setup. `_test_credentials` still performs a real `get_pool()` in the
  executor, so a bad login *and* a bad poolID are caught before the entry is created. `async_step_reauth`/`async_step_reauth_confirm` handle the
  `ConfigEntryAuthFailed` the coordinator raises. Form error keys (`invalid_auth`,
  `cannot_connect`) must exist in `strings.json` **and** `translations/*.json` — HA reads
  the latter at runtime, so adding a key to only one of them shows a raw slug in the UI.
  **The password is hashed the moment it is typed** — `user`, `reauth_confirm` and
  `reconfigure` alike — and the entry holds `username`, `password_hash`, `server` and
  `poolid`; `VERSION` is 2.
  The `user` step also takes the server, carried into the entry data and used by
  `list_pools()`, `_test_credentials()` and the coordinator alike, so a dev server is
  exercised end to end rather than only at setup.
  `async_step_reconfigure` changes the server and the credentials of an existing entry,
  validating them with a `get_pool()` on the **same poolID** before updating the entry
  data and reloading; the pool is the `unique_id`, so it is not offered. The password is
  **required again rather than carried over** — the credentials go wherever the server
  points, and retyping it makes a new address a deliberate act. `KlereoOptionsFlow` holds
  only the poll interval, in `entry.options` under `CONF_SCAN_INTERVAL`, as whole seconds;
  connection details are entry data and belong to reconfigure, which is Home Assistant's
  split between the two. Neither needs a migration: an entry without options polls every
  300 s.
  The entry's `unique_id` is the poolID, so a pool can only be configured once;
  `async_setup_entry` backfills it on entries created before that existed.
- `number.py` — two entities, added independently: a pool may have either, both or
  neither. **The water setpoint** is `params.ConsigneEau`, the temperature the controller
  aims for, created whenever the payload carries it as a number — absent on a pool with no
  heating. It writes through `api.set_param()`. It is **degrees
  Celsius directly, sent as a float**, so nothing converts in either direction — and being
  a float format it escapes the integer rounding `SetParam` applies to the `c`/`C`/`v`
  parameters. The controller keeps it to **a tenth of a degree**, which `SETPOINT_STEP`
  reflects; `async_set_native_value()` also rounds before sending and holds the rounded
  value, since a `number.set_value` service call can pass any float past the entity's step
  and showing 26.35 while the pool holds 26.4 would be a discrepancy this entity invented.
  `SETPOINT_MIN`/`MAX`, **0–40 °C, are confirmed by the codeowner**; `params.EauMin`/
  `EauMax` are the water probe's alarm thresholds, not the setpoint's bounds, so they are
  deliberately not used. They constrain the control only; a reading outside them still
  displays.
- Also in `number.py`: the filtration speed, the one out whose `status` is a speed index. It is
  created only when the pool declares `PumpMaxSpeed > 1`, so pools with no speed control
  keep just their switch; the range is `0..min(PumpMaxSpeed, MAX_PUMP_SPEED)`, resolved by
  `klereo_pump_max_speed()` which the filtration's own rules share. Values 0, 1
  and 3 have been seen and **0 is a real answer, not a missing one** — only an absent or
  non-integer field falls back to the protocol's 7. The switch over the same out stays,
  unchanged, so existing automations keep working — turning it on sends speed 1.
- **The water-treatment outs ship disabled.** `OUTS_DISABLED_BY_DEFAULT` is
  `TREATMENT_OUT_INDEXES` — the pH corrector (2), the disinfectant (3), the flocculant (8)
  and hybrid chlorine (15), the same four `SetOut` reserves to level 16 — and
  both the switch and the mode select set `entity_registry_enabled_default` from it. Not
  because they matter less: a stray tap on a dashboard toggle there puts chemicals in the
  pool, or pulls a regulated output out of regulation. Lighting, the auxiliaries, the
  heating and the filtration carry no such cost and stay enabled — which is also why the
  filtration speed entity is untouched, being on out 1. As with the water volume sensor,
  **the flag is read only at first registration**, so this changes what a new install
  starts with and leaves existing ones alone.
- `select.py` — one entity per writable out, its drive mode. Offered exactly where
  `klereo_out_mode_states()` answers — so every out has one, save a heating or
  disinfectant whose kind the payload does not name. The options are resolved by `_resolve_modes()` **at setup and after every poll**:
  `HeaterMode`, `TraitMode` and `PumpMaxSpeed` decide them, and a heater swapped for a
  heat pump shows its new modes without a reload. A kind no longer established leaves no
  options and the entity unavailable; an option gone from the list under a service call
  is refused with `out_read_only`. The filtration speed's `native_max_value` follows
  `PumpMaxSpeed` the same way. The write sends
  `OUT_STATE_KEEP` as `newState` **wherever the target mode accepts it**, so changing the
  mode normally leaves the output doing what it was doing; the pH corrector's Manuel is the
  exception, taking only "off", so selecting it stops the dosing. `current_option` returns `None` rather than a name when the out
  carries a mode outside its permitted list: a reserved value must be left alone, and Home
  Assistant rejects a state that is not among the options anyway.
- **Every platform adds its entities through `entity.klereo_add_entities()`**, at setup
  and again after every poll: the platform's `build(coordinator, first)` yields a `(key,
  factory)` for each entity the payload calls for, and only keys not seen yet are built —
  so a probe or an out wired after setup, an identity value that starts appearing, or a
  heating whose `HeaterMode` starts naming its kind gets its entity at the next poll, with
  no reload. The keys are the platform's own (an index, an `INFO_SENSORS` key, `"speed"`),
  not the `unique_id`. The factory is lazy for a reason: building an entity can log — an
  unknown probe type warns, a missing `PumpMaxSpeed` warns — and that must happen once,
  when it is made, not every five minutes. For the same reason **what a builder says about
  an entity it does *not* create is guarded by `first`**, said at setup and not at every
  poll. The coordinator listener is removed with the entry. An item that leaves the
  payload keeps its entity, which reads **unavailable** — every class's `available`
  adds "still in the payload" to the coordinator's own test, the equipment being gone
  rather than its value unknown; nothing is removed from the registry,
  so its history survives a pod that drops an out for one poll.
- `sensor.py` / `switch.py` — both are `CoordinatorEntity` subclasses built from the
  payload as above. Entities are keyed by the Klereo `index` field and
  re-scan `coordinator.data` on every property read rather than caching — always through
  `entity.klereo_items()`/`klereo_item()`, which read an absent or null `probes`/`outs` as
  empty and skip an entry with no `index`, and with `.get()` on every field of a probe or
  an out, so a payload missing one yields `None` rather than a `KeyError` that takes the
  platform down. Each entity keeps
  `_key` (`klereo<poolid>probe<index>`) separate from `_name`. **Every entity class sets
  `_attr_has_entity_name = True`**, so Home Assistant shows "<pool> <name>" and builds a
  new entity_id from both — `sensor.<pool>_pin`, where a bare `sensor.pin` became
  `sensor.pin_2` on a second pool. `_name` must therefore **not** contain the pool's name.
  An entity already in the registry keeps its entity_id, held by `unique_id`; only its
  friendly name gains the prefix. `tests/test_naming.py` checks every class carries the
  flag. **`unique_id` is built from
  `_key` and must never follow the name**, or renaming a probe in Klereo would orphan the
  entity and lose its history. `_name` is the `IORename` label when there is one, else
  `_key`.
  **The names the integration makes up itself are translated**: the diagnostic sensors
  (`translation_key` = the `INFO_SENSORS` row's key), the water setpoint
  (`water_setpoint`), and the speed and mode controls (`filtration_speed`, `out_mode`),
  which carry the out's own name as the `{out}` placeholder — "Mode {out}" in French.
  Those classes no longer override `name`, which is what lets Home Assistant read the
  `entity` section of `strings.json`; `_name` stays as the English label for the log, and
  `KlereoCommandMixin._shown_name` gives the translated one to error messages. A key
  missing from a translation file leaves the entity **with no name of its own**, so
  `tests_ha/test_translations.py` lists them all. Home Assistant builds a **new**
  install's entity_ids in its own language for French, among others —
  `number.<pool>_consigne_eau` — while an existing install keeps the English ones it was
  given. Probe and out names, the user's or the firmware's, are never translated. `KlereoOut` is also a `RestoreEntity`, for the filtration alone: turning that
  out on has to name a speed, and **a stopped pump reports `status: 0`**, so the speed it
  was last running at is nowhere in the payload. `_learn_speed()` takes it from every poll
  that shows the pump running, `_on_state()` sends it back instead of `OUT_STATUS_ON`
  where the mode's rule says its states are speeds, and it is published as the `LastSpeed`
  attribute — which is also how `async_added_to_hass()` recovers it after a restart that
  happened while the pump was stopped. A speed that no longer fits the pool's
  `PumpMaxSpeed` is not in the rule's states and is ignored, falling back to speed 1.
  A sensor falls back once more before the key: `PROBE_LABELS` in `const.py`
  gives the controller's own name for each probe **index** (0-31). That table is keyed on
  the index, not the type, and the two disagree on a few installs — a type 10 generic at
  index 20 whose label reads "Température air 3" — so it is only ever a fallback, never
  applied over an `IORename` name. On the captured pools every mismatched slot carried a
  user name, so the conflict stays hidden. `OUT_LABELS` does the same for outs, and the
  speed entity in `number.py` names itself from it too.
  `KlereoSensor`
  resolves its unit once in `__init__` and exposes `native_value`. Icons come from
  `PROBE_ICONS` and `OUT_ICONS` in `const.py`, **only where the entity has no
  `device_class`**: where it has one, Home Assistant already picks a fitting icon and
  overriding it would also lose the state-aware variants. Every name there was checked
  against the Material Design Icons set — an unknown one renders blank; `device_class` and
  `state_class` are kept as plain strings in `const.py` so no enum member missing from an
  older Home Assistant can break the import.

### Shape of the `GetPoolDetails.php` payload

`api.get_pool()` returns `response[0]`, and that dict is what `coordinator.data` holds.
It varies a lot between installations — a controller may drive a boiler rather than a
pool, with `outs: []`, no `ExtraParams`, a probe reading -16 °C (a freezer) and a generic
probe the owner named "Luminosité (lux)". Assume every section can be empty or absent.
The rest of the code depends on these keys:

- `idSystem` — pool id, used in entity naming (`klereo<poolid>probe<index>`, `klereo<poolid>out<index>`).
- `probes[]` — one sensor each; fields `index`, `type`, `filteredValue`, `filteredTime`.
  The state reports `filteredValue`, the smoothed reading. **It freezes while the
  filtration is off** — one pool was seen with `filteredTime` 6207 against `directTime`
  603, its pressure probe reporting 2337 against a live 1216 — which is deliberate, since
  a water measurement without circulation means nothing, but it does mean a sensor can sit
  hours behind. `directValue`/`directTime` are exposed as attributes so the two can be
  compared.
  `type` selects the unit through `PROBE_TYPES` in `const.py`, keyed by the firmware's
  `e_TypeCapteurs` enum (0-15, the authoritative list — a type outside it logs a warning).
  Every mapped unit is confirmed against the firmware. `GENERIC` (10), `UNKNOWN` (15) and
  `TURBIDITE` (9) carry no unit on purpose. Type 7 carries both TAC and TH, which the
  firmware does not distinguish; its `°f` is the French degree of alkalinity/hardness, not
  Fahrenheit, and must never be given a temperature `device_class`. A `filteredValue` of
  `-1000` means the probe is absent or unreadable and becomes `None`.
  **Each type is shown to its own resolution**, from `PROBE_DIGITS` — °C, pH, °f, g/L,
  mg/L and m³/h to a tenth, % and mV to the unit, mbar to the ten, the codeowner's choice. It is `round()`'s
  digits: `suggested_display_precision` takes them where they are 0 or more, leaving the
  recorded state as the pod sent it, but that field cannot go below 0, so the pressure's
  -1 is applied to `native_value` itself. A type not in the table is shown as it comes.
- `params` points at some probes: `EauCapteur`, `pHCapteur`, `TraitCapteur` and
  `PressionCapteur` hold probe *indexes*, and each probe's `seuilMin`/`seuilMax` mirror the
  matching `params` bounds (`EauMin/Max`, `pHMin/Max`, `OrpMin/Max`, `AirMin/Max`,
  `PressureMin/Max`) — **usually**: one pool's pressure probe bounds 200..2400 against a
  `PressureMax` of 1100, so this is a hint, not an invariant. `params.HeaterMode` and
  `params.TraitMode` are read too, and decide what the heating and the disinfectant may be
  set to — see the writes section below. `params.VolumeEau`, the pool's water volume in
  m³, and the four `_TotalTime` counters are read as well and published as diagnostic
  sensors; all are **read-only**, having no `SetOut` equivalent and describing how the pool
  is built or what it has done rather than anything Home Assistant may command. The
  counters are **in seconds** and are published in hours by `_params_hours()` — a pool
  running since spring reports a number like 3283200, which nobody reads — with
  `device_class` `duration` and `state_class` `total_increasing`, that class absorbing a
  counter reset without charting a negative spike. `_runtime()` builds the four rows:
  `Filtration_TotalTime`, `PHMinus_TotalTime`, `ElectroChlore_TotalTime` and
  `Chauff_TotalTime`, tracking outs 1 to 4. **The labels follow the output's role, not the
  key's wording** — `ElectroChlore_` counts out 3 whatever the pool is treated with, so
  naming that sensor after electro-chlorination would be wrong on a bromine or oxygen
  pool.
  Each of the **four dosing outs** is also published as the **volume it dosed**.
  `params.PHMinus_Debit` and `params.Chlore_Debit` give the pumps' flow rates in **tenths
  of a litre per hour**, so a 1.5 L/h peristaltic pump reports 15, and `_params_ml()`
  multiplies flow by running time — `mL = seconds x flow x ML_PER_FLOW_UNIT /
  SECONDS_PER_HOUR`. Hours of pump time are a proxy nobody can act on, two pools with the
  same hours and different pumps having dosed different amounts. The counters above
  **stay** alongside, being the raw figure and already carrying history.

  **There is one flow per pump, not per output**: `PHMinus_Debit` drives the pH corrector
  and `Chlore_Debit` the other three — the disinfectant, the flocculant and hybrid
  chlorine all meter from it. **The running times, though, live in three different
  places**, which is why a volume row takes a *source* rather than a `params` key:
  `_seconds_param()` for the pH corrector and the disinfectant, `_seconds_out()` for the
  flocculant, whose only counter is `outs[8].totalTime`, and `_seconds_extra()` for hybrid
  chlorine, whose counter is `ExtraParams.HybChl_TotalTime`. The out's key is
  `totalTime`, **lowercase t** — what every capture shows, and confirmed by the codeowner;
  read under the wrong spelling the row would produce no sensor and say nothing about why,
  which is what `OUT_TOTAL_TIME_KEY` exists to pin.

  **The disinfectant alone carries a gate.** Out 3 drives a dosing pump only where
  `params.TraitMode` is in `PUMP_DOSED_TREATMENTS` — chlorine and oxygen. Bromine feeds a
  brominator and an electrolyser runs a cell, so there the counter is running time and
  nothing else, and the hours sensor remains the whole answer; multiplying it by a pump
  flow would state a volume of product that never went in. `TRAIT_NONE`, `TRAIT_IGNORE`, a
  reserved value and a missing `TraitMode` read the same way, the kind not being
  established — the same rule the mode tables follow. **The gate is on that row only**: a
  bromine pool still gets its flocculant and hybrid chlorine volumes, those being their
  own pumps.

  A **flow of zero or less creates no entity**, which is the normal case rather than a
  defensive check — a controller that declares no pump has nothing to multiply, and a
  volume pinned at 0 mL forever would be noise. A counter of zero *is* a real answer and
  does create one. The value is rounded to whole millilitres, sub-millilitre precision
  being accuracy a peristaltic pump does not have. A key spelled differently on some firmware costs nothing: the getter returns
  `None` and no entity is created. It is how `PROBE_TYPES` was
  first derived, before the firmware enum confirmed it. **`PressionCapteur` is unreliable**: a pool was seen with
  `PressionCapteur: -1` while carrying a working type 6 probe, though another points at
  its pressure probe correctly — so trust `probes[].type`, not these pointers. Probe dicts are not uniform either — flow probes carry `DebitK`/
  `debitO` where the others carry `calib1..3`.
- `IORename[]` carries the user's own names, read by `klereo_io_names()`: `ioType: 1`
  entries index into `outs[]`, `ioType: 2` into `probes[]`. `ioType: 3` and `4` were seen
  on the *same* `ioIndex` as a cover probe, naming its two end states ("Ouverte"/"Fermée"),
  so **always filter on `ioType` first** — matching `ioIndex` alone would rename that probe
  "Ouverte". Entries exist for indexes that have no probe or out, and are simply unused.
- `outs[]` — one switch each; fields `index`, `type`, `mode`, `status`, `realStatus`,
  `updateTime`. **`status` is not a boolean, and its meaning depends on the output**: on
  the filtration it is a variable-speed index, 0 (stopped) to 7; on every other output it
  is `0` off, `1` on, `2` *unknown*. So `is_on` returns `None` on a 2 it did not read from
  the filtration — reporting it as on or off would both be wrong. Not every pool exposes every out — one has
  `outs: []`, another only index 0, a lighting output. Roles are fixed by index rather than
  declared — confirmed by the firmware's own slot names in `OUT_LABELS`, index 1 being the
  filtration, which is what `FILTRATION_OUT_INDEX = 1` rests on and which matches the
  `totalTime` of outs 1/2/3/4 tracking `params` `Filtration_`, `PHMinus_`,
  `ElectroChlore_` and `Chauff_TotalTime`. Installations that are not pools reuse the
  slots — a boiler names out 0 "Circulateur" where the table reads "Éclairage". **`outs[].type` is not the role** — it is 0 on every
  output of one pool, and 8 on the disinfectant and the heater of the other. The codeowner
  confirmed it is *not* the firmware's `e_OutTypes` and has yet to establish what it does
  encode, so don't map it against that enum; like `mode`, it stays an attribute only.

`SetParam.php` writes a `params` entry, and `api.set_param()` sends `poolID`, `paramID`
(the `params` key itself), `newValue` and a `label`. `comMode` is omitted, the endpoint
defaulting it to 0; the `label` replaces the server's own, trading the parameter's offset
and length for provenance in the command log.

**It queues rather than applies.** The endpoint inserts a UDP command for the pod and
answers one `{cmdID, poolID}` per matched system, so `GetPoolDetails` keeps reporting the
old value until the pod fetches it. A success means *accepted*, never *applied*.

`CommandStatus.php` turns that `cmdID` into an answer. It takes an optional `cmdID`,
scopes its query to the issuing user, needs no access level, and returns **at once** — one
query, no loop. Its `status` is the pod server's `CommandSender.h` enum, in
`COMMAND_STATUS`: 0 and 1 are still pending, **9 alone is success**, and 10 upwards are
named failures — the pod refusing on access, not being connected, needing a firmware
update. Its `response` is always a **list**; with a `cmdID` it holds that one row, and
**without one the account's thirty most recent commands**, which is why the integration
always sends it. An unknown or foreign `cmdID` comes back as an empty list rather than an
error, so `command_status()` answers `None` instead of raising. Its `startTime` and
`updateTime` are MySQL DATETIME strings, where `WaitCommand` converts the same columns to
epoch seconds; nothing reads them.

`WaitCommand.php` does the same job in a single call and is deliberately **not** used. It
blocks for just under 25 s while polling its own row 500 times at 50 ms, holding a PHP
worker and a MySQL connection throughout — a cost that lands on the Klereo server once per
command and multiplies by every Home Assistant driving a pool. It would also pin an
executor thread here for the duration. Polling `CommandStatus` on `COMMAND_POLL_DELAYS`
(1, 2, 3, 5, 5, 5, 5 — seven requests over 26 s) costs the server seven short queries
instead, and sleeping between them frees the thread.

`KlereoCommandMixin` in `entity.py` follows every write, as a task the **config entry**
owns — `entry.async_create_background_task()`, which cancels on unload. `hass` owning it
instead left a reload or a shutdown mid-confirmation free to write state onto an entity
that no longer existed, and to refresh a coordinator whose entry had been unloaded. **One confirmation per entity**, too: a second write cancels the first,
whose verdict concerns a value nobody is showing any more and whose `_clear_optimistic()`
would wipe the one the new write just set — two quick presses on a switch did exactly
that. `async_will_remove_from_hass()` cancels as well, for an entity that goes on its own.

**Every write goes through `KlereoCommandMixin._send()`**, which runs it in the executor
and turns a `KlereoError` or a `RequestException` into a `HomeAssistantError` carrying the
`command_failed` translation key and the server's reason. Left alone, those escaped the
service call as an unexpected exception: a traceback in the log and no message in the UI.
It is a plain `HomeAssistantError`, not a `ServiceValidationError` — the user's input is
not at fault. A refused write sets no optimistic value and starts no confirmation.

**The wait never blocks the service call** — 26 s on a switch press would be unusable — so it runs as a background
task while the entity returns at once. That also removed the optimistic value's flicker:
a write no longer refreshes immediately, which used to replace the optimistic value with a
payload the pod had not updated yet. It refreshes once the command has landed. On a
failure the optimistic value is dropped and the reason logged; on a command the server
does not know, an unreadable status or the delays running out it is dropped too, since the
command may well have been applied and only the confirmation lost — the payload is left to
answer.

**A failure also fires `klereo_command_failed`** (`EVENT_COMMAND_FAILED`) on the event
bus, with `entity_id`, `pool_id`, `command` (the `what` the log uses), `cmd_id`,
`status`, `reason` (`COMMAND_STATUS`'s text, or `status N` outside it) and `detail` —
the only way an automation learns of a refusal, the service call having returned long
before. **Only a status above `COMMAND_DONE` fires it**: pending, unknown and unreadable
outcomes say nothing about the command having failed, and an automation notifying on
them would cry wolf. A write refused before it is queued raises from the service call
instead, and fires nothing.

Two of its refusals are worth knowing. The server rejects the literal `NaN`, so
`set_param()` refuses non-numbers and non-finite values before the round trip. And
**authorization is per account and per parameter**, from `MySystems.access`: below
`ACCESS_COMMAND_MIN` (10) the server refuses every command, and below `ACCESS_PARAM_ANY`
(16) it accepts only the parameters on an allowed list that is not published — so a pool
owner may get `Vous n'êtes pas autorisé à faire cette action` on a parameter a
professional account writes fine.

`entity.klereo_access()` reads that level from the payload and
`entity.klereo_may_command()` turns it into a yes or no, which the setpoint checks before
writing: below 10 it raises `account_read_only`, naming the level, rather than making a
round trip that comes back in French with no hint that the account is the reason. **An
absent `access` means unknown, never refused** — the codeowner confirmed `GetPoolDetails`
**always** carries it, as `GetIndex` does, so an absent or non-integer one is a malformed
payload, and a malformed payload must not lock anyone out of their own pool. The 16
threshold is deliberately *not* enforced locally: without the allowed list, only the
server can say, so that refusal still travels.

`SetOut.php` gates on the same field with the same two thresholds, and its source settles
the second one where `SetParam`'s could not: below 16 it refuses **exactly
`TREATMENT_OUT_INDEXES`** — the pH corrector, the disinfectant, the flocculant and hybrid
chlorine — and allows every other out from level 10. `entity.klereo_out_refusal()` returns
the translation key for that, `account_read_only` or `out_needs_full_access`, and the
switch, the mode select and the filtration speed all check it before writing.

So one list answers two questions — which controls ship disabled, and which the server
reserves — and `OUTS_DISABLED_BY_DEFAULT` is now that same constant rather than a second
copy of it. They coincide because they are one idea: the outputs that put chemicals in the
water.

**No error text either endpoint can produce matches `AUTH_HINTS`**, so a refusal that does
reach the server surfaces as a plain `KlereoError` instead of triggering a JWT renewal and
the reauth flow. All fourteen are pinned by a test, `GENERIC_ERROR` — *"Désolé, le service
n'est pas disponible pour le moment"* — included. That check matters more than it looks: a
false positive there would have the integration renew its token, replay, and then ask the
user for credentials over a problem that has nothing to do with them. Any new hint added
to `AUTH_HINTS` has to be run past that list.

Writes to an out go through `SetOut.php` with `poolID`, `outIdx`, `newMode` and `newState`.
`newState` takes the same encoding as `status` above — so turning the filtration on
sends speed 1, and speeds 2-7 are reachable but not exposed by a plain switch. Because a write is not reflected in coordinator data until the next poll,
`KlereoOut` keeps an optimistic `self._optimistic_state` (True/False/None) that `is_on`
prefers over `out['status']`. It is cleared in `_handle_coordinator_update()`, so fresh
server data always wins; a write also fires `coordinator.async_request_refresh()` so that
handover happens in seconds rather than at the next poll, 300 s away by default.

`SetOut.php` also **silently rewrites one combination**: Manuel with `newState` 1 on outs
2, 3, 4 or 8 is turned into `newState` 0 and queued anyway, the server appending `!` to
the command's label. The comment there reads *"Manuel ON not allowed for
(pH-Des-Chauf-Floc)"*. That is the same rule the codeowner gave for those four outputs,
arrived at independently, and `OUT_MODE_STATES` already refuses it client-side — so the
integration never sends it. Were that refusal ever removed, the pool would quietly stop
the output instead of starting it.

Two smaller things from the same source. `comMode` defaults to **1** on `SetOut` and **0**
on `SetParam`; neither is sent, so both take their default. And the server's own
`$RegOutNames` and `$ModeNames` match `OUT_LABELS` and `OUT_MODES` slot for slot,
confirming mode 5 as *Choc* and naming two the integration has no rules for, 7
*Non config.* and 9 *Capteur*.

`newMode` is an out's drive mode, named in `OUT_MODES` (0 Manuel, 1 Plages horaires,
2 Minuterie, 3 Régulé, 4 Synchronisé, 6 Maintenance, 8 Impulsion). **It used to be
hardcoded to 2**, so every write silently put its output into timer mode, including
outputs for which 2 is not even permitted. `set_out()` now takes it explicitly and has no
default; the switch and the speed entity pass the out's *current* mode through, so a write
changes the state and nothing else.

**The two fields are not independent**, and **the rules differ per output**:
`OUT_MODE_STATES` is keyed by out index, then by mode, and the codeowner supplies it one
output family at a time. The same mode number does not take the same states everywhere.

`2` — `OUT_STATE_KEEP`, the same number that reads back as *unknown* — usually means
"apply the mode and leave the output's state alone", which is what makes a mode change
possible without also commanding the output. On the **switched outs** (lighting and the
auxiliaries) every mode accepts it; Manuel, Minuterie, Maintenance and Impulsion take `0`
and `1` as well, while **Plages horaires and Synchronisé take nothing else**, the schedule
owning the output there.

The **filtration** (index 1) is where the encoding stops being uniform, and it is why a
mode's rule is a `ModeRule` naming what its states *mean* rather than a bare list. Its
Manuel takes a **speed index**, 0 to the pool's own `PumpMaxSpeed`; Plages horaires and
Régulé take the keep sentinel; Maintenance takes 0 (Arrêt) and 1 (Marche) and has no keep.
So `newState: 2` is the keep sentinel in two of its modes, **speed 2** in Manuel, and not
permitted at all in the fourth — one number, three meanings on one output, told apart only
by the mode. Hence `ModeRule(states, keep, speed)`: `keep` is the value that leaves the
output alone or `None`, and `speed` marks the states as speed indexes. Inferring either
from `states` would start the pump on a mode change, or let the speed control write a 2
the controller reads as "leave it alone".

The **heating output** (4) and the **disinfectant** (3) are payload-dependent for a
different reason: their rules come from what the pool is equipped with. `PAYLOAD_VARIANTS`
maps each to the `params` key that decides — `HeaterMode` and `TraitMode` — and to the
variants it selects, so a third such output is a line there rather than another special
case. `params.HeaterMode` says what the output drives — 1 a dry-contact heater,
2 and 4 a Klereo heat pump (K-LINK and ModBus), 3 HEAT_NOTARGET, 0 no heating. A heater
takes Manuel and Régulé; a heat pump takes Manuel, Auto, Refroidit and Réchauffe. Manuel
is stop-only on both, and every other mode takes `OUT_STATE_KEEP` alone. **Mode 3 is
"Régulé" on the heater and "Réchauffe" on the pump** — the same number on the same output,
named differently by what it is wired to. `HEATER_NONE`, a value outside the enum, and a
missing `HeaterMode` all read alike: the kind is not established, so the output stays
read-only and its modes go unnamed rather than being guessed from the wrong table.

The **disinfectant** reads `params.TraitMode` (the firmware's `e_Traitements`) the same
way, and its families barely resemble each other. Chlorine takes Manuel, Volume fixe and
Régulé; bromine adds Synchronisé filtration and calls mode 2 *Temps fixe*; oxygen matches
chlorine but names mode 3 *Régulé température*; an **electrolyser** — whatever bus it is
driven over — has no dosing mode at all, offering Manuel plus four regulation modes, and
uses mode 2 for *Régulé température*, where it takes the keep sentinel alone rather than
on/off. So mode 2 carries **four different labels and two different state sets** on this
one output, depending only on `TraitMode`. Mode 5 (*Choc*) exists nowhere else, which is
why `OUT_MODES` does not name it and the variant's own table does. `TRAIT_NONE`,
`TRAIT_IGNORE`, a value outside the enum and a missing `TraitMode` all leave the output
read-only.

That is why **nothing reads the mode tables directly**. `entity.klereo_out_mode_states()`
is the single answer to both "may this be written" and "which modes may it offer" — it
returns `None` for a read-only out and, otherwise, `{mode: ModeRule}` whose keys are the
modes in the firmware's order. `entity.klereo_out_mode_name()` is the matching
answer for wording, and it names **only a mode the out permits**: a reserved one reads
`None` everywhere — the switch's `ModeName` attribute included, and error messages fall
back to the raw number — since `OUT_MODES` would name it after another out's mode, a
hybrid chlorine in mode 0 reading "Manuel" until 1.7.4. An out with no rules at all keeps
the generic name. Both take `pool_data`, and there is no `WRITABLE_OUT_INDEXES`
constant any more: writability is a property of a pool *and* an out, not of an out alone.

The **dosing pumps** — the pH corrector (2) and the flocculant (8) — break the pattern
twice. Their Manuel accepts **only `0`**: a dosing pump put back under manual control is
stopped, it cannot be commanded on and it cannot keep its state, so selecting Manuel there
does stop the dosing, which is the firmware's rule and not the integration's choice. `KlereoOutMode._state_for()` therefore
sends `rule.keep` where the mode has one, the mode's single permitted state where it does
not (stopping the output), and otherwise **the out's current `status`** — which is how the
filtration keeps its speed across a move into Manuel, the protocol having no sentinel
there. A status outside the permitted list raises `out_mode_ambiguous_state` rather than
guessing. Their mode 2 is
also named **"Volume fixe"** rather than "Minuterie" — functionally identical, the
codeowner confirmed, only the label differs. The pH corrector adds Régulé to the pair; the
flocculant has no regulation and takes those two modes only.

`KlereoOut._writable_mode()` refuses a turn_on/turn_off the out's current mode does not
accept, with the `out_mode_no_switching` key, rather than sending a combination the
firmware does not define. **That is the codeowner's decision, not a fallback**:
forcing `0` (Manuel) would make a switch behave the way people expect, but it would also
pull the pH corrector, the disinfectant or the heater out of regulation and disturb the
water treatment. The accepted cost is that toggling a regulated output may appear to do
nothing, the regulator still owning its state — so don't "fix" an inert switch on such an
output by writing a mode.

**Every output now carries its rules.** Lighting (0), the filtration (1), the pH corrector
(2), the flocculant (8), hybrid chlorine (15) and the auxiliaries (5-7, 9-14) answer from
their index; the heating (4) and the disinfectant (3) answer from the payload and stay
read-only while their `params` key names no kind. So `out_read_only` is no longer a
property of an output but of a pool that has not said what it is equipped with — it still
lives in the `exceptions` section of `strings.json` and both translations, and an out that
raises it still reports state.

Hybrid chlorine takes **one mode and no other**, Volume fixe, so its select offers a single
option: it reports the mode and can only re-assert it. The switch over the same out is the
real gain, that mode accepting 0, 1 and keep.

**The filtration speed entity is writable too, in Manuel only.** `number.py` looks up the
out's current mode and refuses with `out_speed_not_settable` unless `rule.speed` is set —
not merely unless the value is permitted, since in Plages horaires the permitted 2 is the
keep sentinel and Maintenance's 0/1 are off and on. Writing either from a speed control
would send a number the controller reads as something else.

The modes an out permits are the keys of its rules — `OUT_MODE_STATES`, the tables
`PAYLOAD_VARIANTS` selects, or `filtration_mode_states()` — so the list and the states can
never disagree: lighting and auxiliaries take 0/1/2/4/6/8, the filtration 0/1/3/6, the pH
corrector 0/2/3, the flocculant 0/2, hybrid chlorine 2 alone, a dry-contact heater 0/3, a
heat pump 0/1/2/3, a chlorine or oxygen disinfectant 0/2/3, a bromine one 0/2/3/4 and an
electrolyser 0/2/3/4/5.

The `(0, 3)` once recorded for the disinfectant was wrong in every direction, and it is
gone: chlorine and oxygen take 0/2/3, bromine 0/2/3/4, an electrolyser 0/2/3/4/5. That
list had also covered the pH corrector and the flocculant, which turned out to take
`(0, 2, 3)` and `(0, 2)` — three outputs, three contradictions. Hybrid chlorine had 2/3
*observed* on it and takes 2 alone. **No observed list ever matched the supplied one**,
which is the standing reason not to infer a rule from a capture. Values outside a rule's
list are reserved and must be left alone where an out already carries one.

## Known rough edges (pre-existing, don't assume they are intentional)

- A heating or disinfectant whose `params` key names no kind gets no `select` and no
  write; its mode is visible as the switch's `Mode`/`ModeName` attributes only. No output
  is unconditionally read-only any more.
- A filtration never seen running since Home Assistant started, and with no restored
  state, still turns on at speed 1. There is nowhere else to learn a speed from: a stopped
  pump reports `status: 0` and the payload keeps no history.

### Shape of the `GetIndex.php` payload

Same `{"status": "ok", "response": [...]}` envelope, one entry per system the account can
see, carrying `idSystem` and `poolNickname` plus a summary of the system (`probes`,
`outsmodes`, `pin`, `compta`, `proID`, `suspended`, `access` — the level the writes
section above turns into a permission). `list_pools()` keeps only
the id and the name. `suspended` is deliberately *not* filtered on — the codeowner's call:
a suspended system stays in the picker and fails later at `GetPoolDetails` with a clear
message, rather than vanishing with no explanation.

## README TODOs worth knowing

The integration's **logo** lives in `custom_components/klereo/brand/`. Since Home
Assistant 2026.3 a custom integration ships its own brand images there and they take
priority over the CDN; `home-assistant/brands` no longer accepts custom integrations, so
`ignore: brands` in the workflow is permanent rather than pending a submission. Supported
names are `icon.png`, `logo.png`, their `@2x` variants and a `dark_` prefix for each;
`icon.png` (256x256) and `icon@2x.png` (512x512) are present, the first downscaled from
the second so the two frame the artwork identically — Home Assistant picks one by display
density, and a separately exported pair made the logo change size between them. Releases
before 2026.3 ignore the directory and show a placeholder. Entity icons are a separate
mechanism entirely, see `PROBE_ICONS`/`OUT_ICONS`.

The README carries a disclaimer that the integration is
community-driven and **not officially endorsed or supported by Klereo** — keep that framing
in any user-facing docs.
