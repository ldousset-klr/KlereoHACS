# Klereo for Home Assistant

Unofficial Home Assistant integration for Klereo swimming pool controllers. It polls the
Klereo Connect cloud and exposes a pool's probes, outputs, filtration speed and output
modes as entities.

Requires **Home Assistant 2024.11 or later**.

## What you get

One device per pool, named after its Klereo nickname, carrying:

- **A sensor per probe** — water and air temperature, pH, redox, pressure, flow, canister
  levels, cover position, salinity, alkalinity, chlorine. Each is published with the unit
  its type actually calls for, taken from the controller's own sensor table.
- **A switch per output** — lighting, filtration, pH corrector, disinfectant, heating and
  the auxiliaries.
- **The water temperature setpoint**, on pools that have one, readable and settable in
  °C between 0 and 40, to a tenth of a degree — the resolution the controller keeps. The controller queues
  the change rather than applying it on the spot, so the integration follows it up and
  only refreshes once the pool has really taken it. An account with view-only rights on
  the pool is told so when it tries, instead of getting an untranslated refusal from the
  server.
- **The filtration speed**, on pools whose pump has more than one. Settable while the
  filtration is in *Manuel*; in the other modes the schedule or the regulator owns the
  pump and the control says so rather than sending a value the controller would read as
  something else.
- **The controls for the outputs that dose the water — the pH corrector, the disinfectant,
  the flocculant and hybrid chlorine — ship disabled**, under *Disabled entities* on the
  device page, one click from being enabled. A stray tap on a dashboard toggle there puts
  chemicals in the pool. Lighting, the auxiliaries, the heating and the filtration are
  enabled as usual. Upgrading changes nothing: the setting only applies to entities Home
  Assistant registers for the first time.
- **A mode selector** on each output you can drive, offering what that particular output
  accepts: *Manuel*, *Plages horaires*, *Minuterie*, *Synchronisé*, *Maintenance* and
  *Impulsion* on lighting and the auxiliaries; *Manuel*, *Plages horaires*, *Régulé* and
  *Maintenance* on the filtration; *Manuel*, *Volume fixe* and *Régulé* on the pH corrector
  and *Manuel* and *Volume fixe* on the flocculant; *Manuel* and *Régulé* on a heater, or
  *Manuel*, *Auto*, *Refroidit* and *Réchauffe* when the heating output drives a Klereo
  heat pump; and on the disinfectant, whatever the pool is treated with — chlorine, bromine,
  oxygen or an electrolyser each offer their own list. Hybrid chlorine accepts one mode
  only, *Volume fixe*, so its selector shows a single option. Changing the mode leaves the
  output doing whatever it was doing — including the filtration, which keeps its speed — except
  *Manuel* on the dosing pumps, the disinfectant and the heating, which stop them, the
  controller allowing nothing else there.
- **The volume each dosing pump has put in the water**, in millilitres — the pH
  corrector, the disinfectant, the flocculant and hybrid chlorine. The controller counts
  each pump's running seconds and declares its flow rate separately; multiplying the two
  answers the question hours of pump time cannot, since two pools with the same hours and
  different pumps have dosed different amounts. The running times stay alongside.
  **The disinfectant keeps to hours on a bromine or electrolysis pool**: its output feeds
  a brominator or runs a cell rather than driving a pump, so there is no volume to state.
  A pool whose controller declares no flow for a pump gets no such sensor either.
- **Diagnostic sensors** for the registration PIN, the device slot on the pod, the pool's
  water volume in m³, and the cumulative running time of the filtration, the pH corrector,
  the disinfectant and the heating. All are read-only. The controller counts those runtimes
  in seconds; they are published **in hours**, so a pump running since spring reads
  `912 h` rather than `3283200`. A counter the controller does not report — the heating on
  a pool with none — simply has no sensor. The water volume ships **disabled**, being a
  fixed property of the pool rather than something to record at every refresh — enable it
  on the device page if you want it.

Entities are named after the names you set in Klereo. Anything you never renamed falls
back to the controller's own name for that slot — *Température eau*, *Capteur pH*,
*Filtration* — rather than an opaque index. Every name is prefixed with the pool's, so
*Spots* on the pool *Maison* shows as *Maison Spots*, as `switch.maison_spots`; two pools
no longer end up with `sensor.pin` and `sensor.pin_2`. Entities added before 1.5.0 keep
their entity IDs — and so their history and automations — and only gain the prefix on
screen.

The names the integration gives itself — the setpoint, the speed and mode controls, the
diagnostic sensors — follow Home Assistant's language, French or English: *Consigne eau*,
*Mode Spots*, *Durée de filtration*. On a new install in French, Home Assistant also
builds their entity IDs in French (`number.maison_consigne_eau`); an existing install
keeps the IDs it already has.

Data refreshes every 5 minutes by default; see *Configuration* to change it.

## Installation

You need:

- **Home Assistant 2024.11 or later**, in any installation type (OS, Container,
  Supervised, Core).
- **A Klereo Connect account** that can see the pool — the email and password you use on
  [connect.klereo.fr](https://connect.klereo.fr) or in the Klereo app.
- The pool's controller **online**: the integration reads it through the Klereo cloud, not
  over your local network.

### With HACS (recommended)

HACS installs the integration and tells you when a new release is out. It must itself
already be installed — see [hacs.xyz](https://hacs.xyz/docs/use/).

1. Open **HACS** from the Home Assistant sidebar.
2. Open the **⋮** menu, top right, and choose **Custom repositories**.
3. Under **Repository**, enter `https://github.com/ldousset-klr/KlereoHACS`; under
   **Type**, choose **Integration**. Click **Add**, then close the dialog.
4. Search HACS for **Klereo** and open it.
5. Click **Download**, bottom right, keep the latest version offered, and confirm.
6. **Restart Home Assistant**: *Settings > System*, the power icon top right, then
   **Restart Home Assistant**. HACS also shows a repair asking for the restart.

Then go on to [Configuration](#configuration).

### Manually

1. Open the [latest release](https://github.com/ldousset-klr/KlereoHACS/releases/latest)
   and download **Source code (zip)**.
2. Unzip it. Inside, take the `custom_components/klereo/` folder — only that one.
3. Copy it into the `custom_components/` folder of your Home Assistant configuration
   directory, the one holding `configuration.yaml`, creating `custom_components/` if it
   does not exist. On Home Assistant OS, reach it with the *Samba share* or *Studio Code
   Server* add-on, where it is `/config`.

   The result must read exactly:

   ```text
   config/
   ├── configuration.yaml
   └── custom_components/
       └── klereo/
           ├── __init__.py
           ├── manifest.json
           └── …
   ```

   A folder one level too deep — `custom_components/KlereoHACS-1.7.3/…` or
   `custom_components/klereo/klereo/…` — is not found, and the integration does not
   appear in the list.
4. **Restart Home Assistant**, as in step 6 above.

Then go on to [Configuration](#configuration).

### Checking it is installed

In *Settings > Devices & Services*, click **Add Integration** and search for **Klereo**.
If it is not listed:

- make sure Home Assistant was **restarted**, not just reloaded;
- for a manual install, check the folder layout above;
- refresh the browser page, which may still hold the old integration list;
- look in *Settings > System > Logs* for a line naming `klereo`.

### Updating

- **HACS** shows an update for Klereo under *Settings > Updates* when a release is out.
  Install it, then restart Home Assistant.
- **Manually**, replace the `custom_components/klereo/` folder with the new release's,
  then restart.

Your pools, entities and their history are kept either way.

### Removing

1. In *Settings > Devices & Services > Klereo*, **delete** each pool entry.
2. Remove the code: in HACS, open Klereo, **⋮ > Remove**; or delete the
   `custom_components/klereo/` folder by hand.
3. Restart Home Assistant.

### Debug logs

To report a problem, raise the integration's log level in `configuration.yaml`, restart,
reproduce the problem, and attach the log from *Settings > System > Logs* together with
the *Download diagnostics* file described below:

```yaml
logger:
  logs:
    custom_components.klereo: debug
```

Your email address and password never appear in these logs.

## Configuration

Add the integration from *Settings > Devices & Services > Add Integration > Klereo*,
enter your Klereo credentials, and pick your pool from the list. Nothing else is needed:
the pool ID is read from your account.

Add the integration again to set up a second pool.

If the pool list cannot be retrieved, setup falls back to asking for the **poolID**, which
you can read from https://connect.klereo.fr/php/GetIndex.php

The *Server* field on the first screen exists for testing against another Klereo instance.
Leave it alone unless you know why you are changing it — **your credentials are sent to
whatever address it holds**.

**Your password is not stored.** Home Assistant keeps only its SHA-1 hash, which is what
Klereo checks — so a password you use elsewhere is not kept in clear. The hash still
opens your Klereo account: treat a Home Assistant backup as you would the password.
Pools added before 1.6.0 are converted automatically on the first start; going back to an
earlier release afterwards means adding the pool again.

Once the pool is added, two menus on its entry change it without removing it — and so
without losing its entities or their history:

- **Configure** sets the **poll interval**, from 5 minutes — the default, and the floor —
  up to one hour. Every refresh is a request to the Klereo server, so the interval can be
  lengthened to ease that load, but not shortened.
- **Reconfigure** changes the **server** and the **credentials**. The password is asked for
  again every time, since it will be sent to the server entered there; the new settings
  are checked against the same pool before they are saved.

**Download diagnostics**, in the same ⋮ menu, saves what Home Assistant received from
Klereo to a JSON file, ready to attach to a GitHub issue. It holds only what the
integration reads — probes, outputs, settings — with your username, password hash, pod serial,
PIN and pool name masked; anything else the controller sends, such as an address, is
listed by name only.

Writing anything — a switch, a mode, a speed, the setpoint — is **queued rather than
applied**: Klereo hands the command to the pool controller, which picks it up a moment
later. The integration follows each one to its conclusion in the background, so a control
holds the value you asked for until the pool confirms it, and reverts with the reason in
the log if the controller refuses — it is not connected, it needs a firmware update, the
account lacks the rights. Nothing waits on screen while that happens.

That refusal also fires a **`klereo_command_failed`** event, so an automation can tell you
about it:

```yaml
triggers:
  - trigger: event
    event_type: klereo_command_failed
actions:
  - action: notify.notify
    data:
      message: "{{ trigger.event.data.command }} : {{ trigger.event.data.reason }}"
```

Its data carries `entity_id`, `pool_id`, `command` (what was asked, e.g. `Spots on`),
`cmd_id`, `status` and `reason` (the controller's answer) and `detail` (its extra text,
when it gives one). It fires only when the controller says the command failed — not when
it simply has not answered within the 26 s the integration waits, the command possibly
landing later.

**Equipment added after setup appears on its own**: a probe or an output the controller
starts reporting, or a heating whose kind it starts naming, gets its entities at the next
poll — no reload needed. One the controller stops reporting keeps its entity, shown as *unavailable*,
with its history, should it come back; delete it from the device page if it is gone for
good.

## Current limitations

- **Klereo reserves four outputs to a privileged account.** The pH corrector, the
  disinfectant, the flocculant and hybrid chlorine need access level 16 on the pool; every
  other output works from level 10. Below that the integration says so when you try,
  instead of passing on an untranslated refusal from the server.
- **The heating and the disinfectant cannot be driven when the controller does not say
  what the pool is equipped with** — no heating or no treatment, or a `HeaterMode` or
  `TraitMode` the integration does not recognise. They report their state and refuse to be
  written. Every other output can be driven.
- **Turning the filtration on from the switch resumes its last known speed** — the one it
  was last seen running at, visible as the switch's `LastSpeed` attribute and remembered
  across restarts. It falls back to speed 1 if the pump has not been seen running since
  the integration was set up, a stopped pump reporting no speed at all.
- **The mode selector only covers the outputs you can switch.** On the others the mode is
  still visible as an entity attribute (*Manuel*, *Plages horaires*, *Régulé*…) but
  nothing can change it.
- **Some modes refuse a plain on/off, and say so.** The schedule owns the output in
  *Plages horaires* and *Synchronisé*, the regulator owns it in *Régulé*, *Auto*,
  *Refroidit* and *Réchauffe*, and the dosing pumps and the heating in *Manuel* can only be
  stopped — in each case the controller defines no such command and the switch reports an
  error instead of sending one. Change the mode first, with the mode selector.
- **Water readings freeze while the filtration is off.** The controller does this on
  purpose — a measurement without circulation means nothing — so a sensor can sit hours
  behind. Compare the `Time` and `DirectTime` attributes to tell a settled reading from a
  stale one.
- **The logo needs Home Assistant 2026.3 or later.** It ships in
  `custom_components/klereo/brand/`, which older releases ignore; they fall back to a
  placeholder.

## The Klereo Connect API

Undocumented and unofficial — everything below was established from live captures and from
the firmware's own enums. **Klereo may change it without notice.**

Base URL `https://connect.klereo.fr/php`. Every call is a `POST` with form-encoded
parameters, and every response is JSON.

### Authenticating

`GetJWT.php` takes the credentials and returns a bearer token:

| parameter | value |
|---|---|
| `login` | account name |
| `password` | **SHA-1 of the password, lowercase hex** — never the password itself |
| `version` | client version: the integration's, digits only, then `-HA` — `170-HA` for 1.7.0 |
| `app` | `api` |

```bash
JWT=$(curl -s -X POST https://connect.klereo.fr/php/GetJWT.php \
  -d "login=$USER" \
  -d "password=$(printf '%s' "$PASSWORD" | sha1sum | cut -d' ' -f1)" \
  -d "version=100-HA&app=api" | python3 -c 'import sys,json;print(json.load(sys.stdin)["jwt"])')
```

Every other call carries `Authorization: Bearer <jwt>`. The token's lifetime is not
documented; treat a 401 or 403 as "renew and retry once".

### Endpoints

| endpoint | parameters | returns |
|---|---|---|
| `GetJWT.php` | see above | `{"jwt": "…"}` |
| `GetIndex.php` | none | every system the account can see |
| `GetPoolDetails.php` | `poolID`, `lang` | one system in full |
| `SetOut.php` | `poolID`, `outIdx`, `newMode`, `newState` | acknowledgement |
| `SetParam.php` | `poolID`, `paramID`, `newValue`, optional `label` and `comMode` | one `{cmdID, poolID}` per system |
| `CommandStatus.php` | optional `cmdID` | that command's row, or the account's 30 most recent commands |

### Response envelope

```json
{"status": "ok", "response": [ … ]}
```

`response` is always a list, even for a single system. **A failure can arrive with HTTP
200** and a `status` other than `ok`, so the status code alone is not enough to tell
success from failure.

`GetIndex.php` returns one entry per system with `idSystem`, `poolNickname`, `suspended`,
`access` and a summary. `GetPoolDetails.php` returns one entry, the whole system, `access`
included — the account's level on that pool, which decides what it may command.

### `probes[]`

| field | meaning |
|---|---|
| `index` | probe slot, 0-31; the slot determines what the probe is for |
| `type` | sensor type, see below |
| `filteredValue` | the smoothed reading — **what you should display** |
| `filteredTime` | age of that reading |
| `directValue` / `directTime` | the raw reading and its age |

`filteredValue` freezes while the filtration is off, by design: a water measurement
without circulation is meaningless. It can then sit hours behind `directValue`. A value of
**`-1000` means the probe is absent or unreadable**, not a measurement.

`type` follows the firmware's `e_TypeCapteurs`:

| | | | | | |
|---|---|---|---|---|---|
| 0 plant room °C | 1 air °C | 2 level % | 3 pH | 4 redox mV | 5 water °C |
| 6 pressure mbar | 7 TAC/TH °f | 8 salinity g/L | 9 turbidity | 10 generic | 11 flow m³/h |
| 12 canister % | 13 cover % | 14 chlorine mg/L | 15 unknown | | |

Types 9, 10 and 15 carry no unit: the controller does not know the quantity. Type 7 covers
both alkalinity and hardness without distinguishing them.

Home Assistant shows temperatures, pH, TAC/TH, salinity, chlorine and flow to a tenth, levels
and redox to the unit, and pressure to ten millibars. Most of these only set the display,
the history keeping the reading as sent; Home Assistant cannot display coarser than a
unit, so the pressure is rounded in the state itself. Turbidity, generic and unknown
probes are shown as they come.

### `outs[]`

| field | meaning |
|---|---|
| `index` | output slot, 0-15; **the slot is the role** |
| `status` | see below — *not* a boolean |
| `realStatus` | the state actually reached |
| `mode` | how the output is driven |

Roles by index: 0 lighting, 1 filtration, 2 pH corrector, 3 disinfectant, 4 heating,
5-7 and 9-14 auxiliaries, 8 flocculant, 15 hybrid chlorine.

`status` means different things depending on the output:

- **on the filtration**, a variable-speed index from 0 (stopped) to 7;
- **on every other output**, `0` off, `1` on, **`2` unknown**.

`mode`: 0 Manuel, 1 Plages horaires, 2 Minuterie, 3 Régulé, 4 Synchronisé, 6 Maintenance,
8 Impulsion. Other values are reserved and must be left alone where an output carries one.
Lighting and auxiliaries accept 0/1/2/4/6/8; the regulated outputs (pH, disinfectant,
flocculant, heating) accept 0 and 3 only.

### Writing

`SetOut.php` takes `newState` in the same encoding as `status`, and `newMode` in the same
encoding as `mode`. **`newMode` is not optional**: whatever you send becomes the output's
mode, so send the output's current mode unless you actually intend to change how it is
driven.

The two are not independent — each mode accepts only certain states, and **the rules
differ from one output to the next**. Lighting and the auxiliaries:

| `newMode` | accepted `newState` |
| --- | --- |
| 0 Manuel | 0 off, 1 on, 2 keep |
| 1 Plages horaires | 2 keep |
| 2 Minuterie | 0 off, 1 on, 2 keep |
| 4 Synchronisé | 2 keep |
| 6 Maintenance | 0 off, 1 on, 2 keep |
| 8 Impulsion | 0 off, 1 on, 2 keep |

The dosing pumps — the pH corrector, and the flocculant without the last row:

| `newMode` | accepted `newState` |
| --- | --- |
| 0 Manuel | 0 off **only** |
| 2 Volume fixe | 0 off, 1 on, 2 keep |
| 3 Régulé | 2 keep — pH corrector only |

Mode 2 is the same mechanism in both tables; the controller just calls it *Minuterie* on
the switched outputs and *Volume fixe* on the dosing pumps.

The disinfectant, where `params.TraitMode` decides which list applies. Note mode 2 is a
dosing mode on chlorine, bromine and oxygen but a **regulation** mode on an electrolyser,
taking nothing but keep:

| `TraitMode` | treatment | `newMode` | accepted `newState` |
| --- | --- | --- | --- |
| 1 | chlorine | 0 Manuel | 0 off **only** |
| | | 2 Volume fixe | 0 off, 1 on, 2 keep |
| | | 3 Régulé | 2 keep |
| 4 | oxygen | 0 Manuel | 0 off **only** |
| | | 2 Volume fixe | 0 off, 1 on, 2 keep |
| | | 3 Régulé température | 2 keep |
| 5 | bromine | 0 Manuel | 0 off **only** |
| | | 2 Temps fixe | 0 off, 1 on, 2 keep |
| | | 3 Régulé | 2 keep |
| | | 4 Synchronisé filtration | 2 keep |
| 2, 3, 6, 8 | electrolyser | 0 Manuel | 0 off **only** |
| | | 2 Régulé température | 2 keep |
| | | 3 Régulé redox | 2 keep |
| | | 4 Synchronisé filtration | 2 keep |
| | | 5 Choc | 2 keep |

`TraitMode` 0 and 7 mean no treatment the integration can drive.

Hybrid chlorine accepts mode 2 (*Volume fixe*) and nothing else, with 0 off, 1 on and
2 keep.

The heating output, where `params.HeaterMode` decides which of the two applies:

| `HeaterMode` | what it drives | `newMode` | accepted `newState` |
| --- | --- | --- | --- |
| 1, 3 | dry-contact heater | 0 Manuel | 0 off **only** |
| | | 3 Régulé | 2 keep |
| 2, 4 | Klereo heat pump (K-LINK, ModBus) | 0 Manuel | 0 off **only** |
| | | 1 Auto | 2 keep |
| | | 2 Refroidit | 2 keep |
| | | 3 Réchauffe | 2 keep |

`HeaterMode: 0` means no heating at all. Note mode 3 is *Régulé* on a heater and
*Réchauffe* on a heat pump: the same number on the same output, named by what it is wired
to.

And the filtration, where `newState` changes meaning from one mode to the next:

| `newMode` | accepted `newState` |
| --- | --- |
| 0 Manuel | 0 stopped, 1..`PumpMaxSpeed` — a **speed index** |
| 1 Plages horaires | 2 keep |
| 3 Régulé | 2 keep |
| 6 Maintenance | 0 off, 1 on |

`newState: 2`, written rather than read, does not mean *unknown* but **"apply the mode and
leave the output's state as it is"** — which is how a mode is changed without also
commanding the output. Most modes take it; the dosing pumps' and the heating's *Manuel* do
not, so selecting that mode necessarily stops them.

**On the filtration the same 2 means three different things**: keep in *Plages horaires*
and *Régulé*, **speed 2** in *Manuel*, and nothing at all in *Maintenance*, which does not
accept it. Only the mode tells them apart, so read the table above rather than assuming.

The disinfectant is listed as accepting modes 0 and 3, but that list predates the
per-output tables above, and the two outputs it also covered — the pH corrector and the
flocculant — turned out to accept 0/2/3 and 0/2. It has been wrong twice, in both
directions, so treat it as unconfirmed.

A write is not reflected in `GetPoolDetails.php` until the controller has polled, so expect
a lag of seconds before a read confirms it.

## Development

The repository carries a pytest suite under [`tests/`](tests/). It runs the component
against a stub Home Assistant, so it needs no Home Assistant install, no network and no
pool — just pytest, the integration's own `requests`, and `voluptuous` for the setup forms:

```bash
pip install -r requirements-test.txt
python -m pytest
```

[`tests/README.md`](tests/README.md) says what each suite covers.

A second suite, under [`tests_ha/`](tests_ha/), runs the integration inside a **real**
Home Assistant, only the Klereo server being faked — entity registration, the setup and
options forms, reloads, polling and the services all run for real:

```bash
pip install -r tests_ha/requirements.txt
python -m pytest -c tests_ha/pytest.ini tests_ha
```

GitHub Actions runs both on every push and pull request, the second against Home
Assistant 2024.11.0 — the oldest release supported — and the latest, alongside hassfest
and the HACS validator. Neither makes a real HTTP call to Klereo; that still wants a real
install.

## Todo

Writing the outputs, a mode selector on them, and changing an entry's poll interval,
server and credentials in place are done — every output now carries its rules, and only
a heating or disinfectant whose controller does not say what it drives stays read-only. What is left:

- **What `outs[].type` encodes.** It is not the output's role, and not the firmware's
  `e_OutTypes` either, so it is published as an attribute and nothing reads it.

## Disclaimer

This integration developed for Home Assistant via HACS (Home Assistant Community Store) is provided **as-is**, without any warranties or guarantees of any kind, expressed or implied. Klereo and its developers cannot be held responsible for any damage, malfunction, or issues arising from the installation or usage of this integration.

Use of this integration is at your own risk. It is recommended to back up your Home Assistant configuration before installation. The integration is community-driven and is **not officially endorsed or supported by Klereo**.
