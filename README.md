# klight

*The k in klight is silent.*

A tiny, dependency-free CLI to control Elgato Key Lights (including the older
**Key Light Mk2**) over your local network. It speaks each light's built-in REST
API and uses macOS's Bonjour (`dns-sd`) to find lights — no `pip install`, no
Elgato Control Center needed.

## Install

```bash
chmod +x klight
# optional: put it on your PATH
ln -s "$PWD/klight" /usr/local/bin/klight
```

### Requirements

- **macOS 10.15 Catalina or later.** klight uses macOS's built-in `dns-sd`
  (Bonjour) to find lights.
- **Python 3.7 or later.** macOS doesn't include Python itself: the first time
  you run `python3`, macOS offers to install Apple's Command Line Tools, which
  include it. On older Macs, install Python 3.7+ from
  [python.org](https://www.python.org/downloads/) or Homebrew instead.

## First run

Power the light on (it only appears on the network when it has power), then:

```bash
klight detect
```

This scans for lights, saves the first one as `keylight` (and as the default
device), and stores everything in `~/.config/klight/config.json`. Running
`klight on` before any device is known will auto-detect and save one for you.
If you used klight back when it was called `keylight`, your old
`~/.config/keylight` folder is moved there automatically.

## Light commands

Act on the selected / default device(s).

| Command | What it does |
|---|---|
| `klight on` | Turn on to the last settings the CLI saw. **No-op if already on.** |
| `klight off` | Turn off (remembers the current look first, so `on` restores it). |
| `klight brightness 0.4` | Set brightness, `0.0`–`1.0`. Alias: `klight bri 0.4`. |
| `klight cct 4500` | Set color temperature in Kelvin; out-of-range clips to the nearest supported (2900K–7000K). |
| `klight 0.15 3500` | Set brightness and/or color temperature with bare numbers, in any order: numbers up to 1 are brightness, numbers from 1500 up are Kelvin. `klight 0.15`, `klight 3500` and `klight 3500 0.15` all work. Numbers between 1 and 1500 are rejected as likely typos and change nothing. |
| `klight preset studio` | Apply a stored preset. Alias: `klight p studio`. |
| `klight preset -store studio` | Save the light's **current actual state** as a preset. Alias: `klight p --s studio`. |
| `klight preset -delete studio` | Delete one or more presets. Alias: `klight p --d studio`. |
| `klight preset -rename studio desk` | Rename a preset. Alias: `klight p --r studio desk`. |
| `klight preset` | List presets. Alias: `klight p`. |
| `klight scene interview` | Apply a scene: each light gets its own stored setting. |
| `klight scene -store interview` | Store every light's **current actual state** as a scene. Alias: `--s`. |
| `klight scene -delete interview` | Delete one or more scenes. Alias: `--d`. |
| `klight scene -rename interview talk` | Rename a scene. Alias: `--r`. |
| `klight scene` | List scenes. |
| `klight copy key fill` | Give one or more lights the current look of another (names or list numbers). |
| `klight status` | Show on/brightness/cct. |
| `klight info` | Model, firmware, serial, IP, and supported CCT range. |
| `klight identify` | Flash the light so you can spot it. |
| `klight name "Studio Key"` | Rename the light (its displayName). Single device only. |
| `klight poweron` | Show the light's power-on behavior. |
| `klight poweron restore` | On power-up, restore the last used state. |
| `klight poweron fixed 0.2 4500` | On power-up, use a fixed brightness/CCT. |

## Device management

| Command | What it does |
|---|---|
| `klight detect` | Scan the LAN and remember lights (see default-selection rules below). `--name NAME` to name a single found light. |
| `klight devices` | List known devices, numbered; `*` marks a default. |
| `klight remove <name\|#>...` | Forget device(s). |
| `klight rename <name\|#> <new>` | Rename a device in klight's list. Scenes and defaults follow the new name. (`klight name` renames the light itself.) |
| `klight default <name\|#>...` | Set the default device(s). |

**`detect` picks the default automatically:**

- No default yet → the detected device(s) become the default.
- A prior default is still reachable (quick TCP probe) → it's kept.
- The prior default is unreachable → the newly detected device(s) are promoted.

Whenever the detected set becomes the default, **all** detected devices become
defaults together.

**Multiple defaults** are supported: set several and `on`/`off`/`brightness`/etc.
fan out to all of them.

```bash
klight default studio desk      # or: klight default 1,2
klight off                      # turns off both
```

## Short aliases

| Alias | Command |
|---|---|
| `b` (or `bri`) | `brightness` |
| `c` | `cct` |
| `p` | `preset` |
| `s` | `status` |
| `i` | `info` |
| `f` | `identify` (flash) |
| `n` | `name` |
| `l` or `ls` | `devices` (list) |
| `cp` | `copy` |
| `rm` | `remove` |
| `mv` | `rename` |

For example `klight b 0.3`, `klight c 4000`, `klight l`.

## Device selection (`-d`)

Any light command takes `-d` / `--device` to target specific devices, by **name**
or by **list number** (as shown in `klight devices`). It can appear anywhere on
the line, be comma-separated, and/or repeated:

```bash
klight on -d 1,3
klight brightness 0.5 -d studio -d desk
klight cct 5000 -d=2
```

If `-d` is omitted, the default device(s) are used.

## Presets vs. scenes

A **preset** is one look (on/off, brightness, CCT) that gets applied to every
selected light. A **scene** stores a separate look for each light.

Scenes cover all known lights (or just the `-d` ones). When you apply a scene,
the lights you have now rarely match the lights it was stored from exactly, so
it maps them in this order:

1. **Same light:** each light gets its own stored setting. Lights are matched by
   name, or by network name if you renamed one in the CLI.
2. **Stand-ins:** a light the scene doesn't know takes the setting of a stored
   light that's missing. Unplugged lights count as missing. Pairs are made in
   list order.
3. **Missing, no stand-in:** that stored setting is skipped, and the CLI says so.
4. **Extra lights:** once every stored setting is used, extra lights copy them
   in scene order, wrapping around (1st extra gets the 1st light's setting, 2nd
   gets the 2nd, …).

## Behaviour notes

- **`on`** reads the light first. If it's already on, it does nothing. If off, it
  turns on using the last brightness/CCT the CLI recorded — which may differ from
  what the light last showed, by design.
- **Last settings** are remembered automatically whenever the CLI sees the light
  on (status, brightness, cct, preset) and just before `off`.
- **`brightness` / `cct`** change that one setting and leave power state alone.
- **`preset -store`** captures whatever the light is doing right now, so you can
  dial in a look in any app and snapshot it.
- **`name`** changes the light's advertised name; if its network name shifts,
  run `klight detect` again.

## Color temperature & power-on mapping

The API uses a "mired" value (≈ `1,000,000 / Kelvin`), range 143 (7000K, coolest)
to 344 (2900K, warmest); the CLI converts to/from Kelvin and clips automatically.
Power-on behavior values follow Elgato Control Center: `1` = use the fixed
power-on brightness/temperature, `2` = restore the last used state.

## Scope

No remote-button pairing and no firmware updates — this tool is just for
controlling the light and its settings.

## License & support

klight is free: it's released into the public domain (see [LICENSE](LICENSE)),
so you can use, copy and change it however you like.

If it's useful to you, you can
[buy me a coffee or a beer](https://buymeacoffee.com/dirkstoop) ☕🍺
