# keylight

A tiny, dependency-free CLI to control Elgato Key Lights (including the older
**Key Light Mk2**) over your local network. It speaks each light's built-in REST
API and uses macOS's Bonjour (`dns-sd`) to find lights — no `pip install`, no
Elgato Control Center needed.

## Install

```bash
chmod +x keylight
# optional: put it on your PATH
ln -s "$PWD/keylight" /usr/local/bin/keylight
```

### Requirements

- **macOS 10.15 Catalina or later.** keylight uses macOS's built-in `dns-sd`
  (Bonjour) to find lights.
- **Python 3.7 or later.** macOS doesn't include Python itself: the first time
  you run `python3`, macOS offers to install Apple's Command Line Tools, which
  include it. On older Macs, install Python 3.7+ from
  [python.org](https://www.python.org/downloads/) or Homebrew instead.

## First run

Power the light on (it only appears on the network when it has power), then:

```bash
keylight detect
```

This scans for lights, saves the first one as `keylight` (and as the default
device), and stores everything in `~/.config/keylight/config.json`. Running
`keylight on` before any device is known will auto-detect and save one for you.

## Light commands

Act on the selected / default device(s).

| Command | What it does |
|---|---|
| `keylight on` | Turn on to the last settings the CLI saw. **No-op if already on.** |
| `keylight off` | Turn off (remembers the current look first, so `on` restores it). |
| `keylight brightness 0.4` | Set brightness, `0.0`–`1.0`. Alias: `keylight bri 0.4`. |
| `keylight cct 4500` | Set color temperature in Kelvin; out-of-range clips to the nearest supported (2900K–7000K). |
| `keylight 0.15 3500` | Set brightness and color temperature together, in one call. |
| `keylight preset studio` | Apply a stored preset. Alias: `keylight p studio`. |
| `keylight preset -store studio` | Save the light's **current actual state** as a preset. Alias: `keylight p --s studio`. |
| `keylight preset -delete studio` | Delete one or more presets. Alias: `keylight p --d studio`. |
| `keylight preset` | List presets. Alias: `keylight p`. |
| `keylight scene interview` | Apply a scene: each light gets its own stored setting. |
| `keylight scene -store interview` | Store every light's **current actual state** as a scene. Alias: `--s`. |
| `keylight scene -delete interview` | Delete one or more scenes. Alias: `--d`. |
| `keylight scene` | List scenes. |
| `keylight copy key fill` | Give one or more lights the current look of another (names or list numbers). |
| `keylight status` | Show on/brightness/cct. |
| `keylight info` | Model, firmware, serial, IP, and supported CCT range. |
| `keylight identify` | Flash the light so you can spot it. |
| `keylight name "Studio Key"` | Rename the light (its displayName). Single device only. |
| `keylight poweron` | Show the light's power-on behavior. |
| `keylight poweron restore` | On power-up, restore the last used state. |
| `keylight poweron fixed 0.2 4500` | On power-up, use a fixed brightness/CCT. |

## Device management

| Command | What it does |
|---|---|
| `keylight detect` | Scan the LAN and remember lights (see default-selection rules below). `--name NAME` to name a single found light. |
| `keylight devices` | List known devices, numbered; `*` marks a default. |
| `keylight remove <name\|#>...` | Forget device(s). |
| `keylight default <name\|#>...` | Set the default device(s). |

**`detect` picks the default automatically:**

- No default yet → the detected device(s) become the default.
- A prior default is still reachable (quick TCP probe) → it's kept.
- The prior default is unreachable → the newly detected device(s) are promoted.

Whenever the detected set becomes the default, **all** detected devices become
defaults together.

**Multiple defaults** are supported: set several and `on`/`off`/`brightness`/etc.
fan out to all of them.

```bash
keylight default studio desk      # or: keylight default 1,2
keylight off                      # turns off both
```

## Device selection (`-d`)

Any light command takes `-d` / `--device` to target specific devices, by **name**
or by **list number** (as shown in `keylight devices`). It can appear anywhere on
the line, be comma-separated, and/or repeated:

```bash
keylight on -d 1,3
keylight brightness 0.5 -d studio -d desk
keylight cct 5000 -d=2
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
  run `keylight detect` again.

## Color temperature & power-on mapping

The API uses a "mired" value (≈ `1,000,000 / Kelvin`), range 143 (7000K, coolest)
to 344 (2900K, warmest); the CLI converts to/from Kelvin and clips automatically.
Power-on behavior values follow Elgato Control Center: `1` = use the fixed
power-on brightness/temperature, `2` = restore the last used state.

## Scope

No remote-button pairing and no firmware updates — this tool is just for
controlling the light and its settings.

## License & support

keylight is free: it's released into the public domain (see [LICENSE](LICENSE)),
so you can use, copy and change it however you like.

If it's useful to you, you can
[buy me a coffee or a beer](https://buymeacoffee.com/dirkstoop) ☕🍺
