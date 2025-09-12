# EntityModelLib — **Debugger Branch Guide**

> A beginner-friendly guide to the developer build, its debug tools, and how to use them when wiring rideable emotes & icons.

---

## Contents
- [What is the Debugger Branch?](#what-is-the-debugger-branch)
- [Quick Start](#quick-start)
- [Config File](#config-file)
  - [Gameplay Guardrails](#gameplay-guardrails)
  - [Debug Master Switch](#debug-master-switch)
  - [Debug Detail Flags](#debug-detail-flags)
  - [All Options (Table)](#all-options-table)
- [Using the Emote Wheel](#using-the-emote-wheel)
- [What the Logs Show](#what-the-logs-show)
- [Adding Emotes & Icons (JSON)](#adding-emotes--icons-json)
  - [How Icon Loading Works](#how-icon-loading-works)
  - [Localization Keys](#localization-keys)
- [Common Pitfalls & Fixes](#common-pitfalls--fixes)
- [About the Commented Developer Branch](#about-the-commented-developer-branch)
- [Troubleshooting Checklist](#troubleshooting-checklist)

---

## What is the Debugger Branch?

[This branch](https://github.com/Pure-Winter-hue/eel/tree/development-and-debugging) of **EntityModelLib** is for developers and modders. It contains:

- Clear, human-readable comments explaining how each part works.
- Toggleable debug logging to **client-main** and **server-main** logs.
- Tools to quickly verify:  
  *“Does my entity have the behavior?”* • *“Which emotes were detected/ignored?”* • *“Why did my icon not load?”* • *“Why did the server accept/deny the request?”*

---

## Quick Start

1. Install [this branch's](https://github.com/Pure-Winter-hue/eel/tree/development-and-debugging) build as a normal mod and **launch the game once** to generate the config:
   ```
   VintagestoryData/ModConfig/entitymodellib.json
   ```
2. Enable debugging by editing the file:
   ```json
   {
     "debugEnabled": true,
     "debugLogNearbyScan": true,
     "debugLogWheelOpen": true,
     "debugLogEmoteRequests": true,
     "debugDumpKnownAnims": true,
     "debugIconLoadTrace": true,
     "debugScanRadius": 20.0
   }
   ```
3. In-game, open the **Emote Wheel** while mounted or near a rideable entity.  
   - Default hotkey: **`;`** (semicolon) — rebind in Options → Controls → *EntityModelLib — Ride Emote Wheel (toggle)*
4. Read diagnostics:  
   - Client messages → `client-main.txt`  
   - Server validations → `server-main.txt`

---

## Config File

**Location:** `VintagestoryData/ModConfig/entitymodellib.json`  
The file is auto-created/updated with defaults.

### Gameplay Guardrails

```json
{
  "restrictToMountedOnly": false,
  "respectEntityIsMountable": true
}
```

- **restrictToMountedOnly** — If `true`, players can only run emotes on the entity they are *currently* mounted on.
- **respectEntityIsMountable** — If `true` and the entity’s behavior marks `IsMountable`, emotes also require being mounted.

### Debug Master Switch

```json
{ "debugEnabled": false }
```

- **debugEnabled** — Global on/off. If `false`, no debug logs are printed.

### Debug Detail Flags

```json
{
  "debugLogNearbyScan": false,
  "debugLogWheelOpen": false,
  "debugLogEmoteRequests": false,
  "debugDumpKnownAnims": false,
  "debugIconLoadTrace": false,
  "debugScanRadius": 16.0
}
```

- **debugLogNearbyScan** *(client)* — On wheel open, list nearby entities that have the behavior (limited sample with code, distance, id).  
- **debugLogWheelOpen** *(client)* — Log target entity, wheel slices (label & icon path), and your selection.  
- **debugLogEmoteRequests** *(server)* — Show the entire validation path (who, which entity, why allowed/denied) and `TryPlayEmote()` result.  
- **debugDumpKnownAnims** *(client)* — On entity init, print discovered emotes and any ignored ones (animation code missing on the model).  
- **debugIconLoadTrace** *(client)* — Trace the icon loader’s attempts (SVG → PNG → bitmap fallback) and which asset succeeded.  
- **debugScanRadius** *(client)* — Radius (meters) for the nearby scan.

### All Options (Table)

| Key                         | Type   | Default | Side     | Description |
|----------------------------|--------|---------|----------|-------------|
| `restrictToMountedOnly`    | bool   | false   | server   | Only allow emotes on the entity the player is mounted on. |
| `respectEntityIsMountable` | bool   | true    | server   | If the entity is mountable, also require being mounted. |
| `debugEnabled`             | bool   | false   | both     | Master switch for all debug output. |
| `debugLogNearbyScan`       | bool   | false   | client   | List count & samples of nearby entities with the behavior when opening the wheel. |
| `debugLogWheelOpen`        | bool   | false   | client   | Log wheel contents and chosen item. |
| `debugLogEmoteRequests`    | bool   | false   | server   | Log request validation and outcomes. |
| `debugDumpKnownAnims`      | bool   | false   | client   | Log discovered vs. ignored emotes on entity init. |
| `debugIconLoadTrace`       | bool   | false   | client   | Trace icon asset loading attempts and final success. |
| `debugScanRadius`          | number | 16.0    | client   | Scan radius in meters for `debugLogNearbyScan`. |

---

## Using the Emote Wheel

- **Open/Close:** press **`;`** (semicolon) by default.  
- **Target selection:**  
  - If mounted, your mount is targeted.  
  - If not mounted, the nearest entity within ~6 m that has the behavior is targeted.  
- **Closing the wheel** sends a special “cancel toggles” command that turns off any toggle-type emote currently active.

---

## What the Logs Show

### Client examples
```text
[EntityModelLib] Nearby scan: entitiesWithBehavior=3 within 20m.
[EntityModelLib]   - mymod:warhorse @ 4.2m (id 1234)
[EntityModelLib] Opening wheel for entityId=1234 code='mymod:warhorse'.
[EntityModelLib]   slice label='Rear' icon='mymod:textures/gui/emotes/rear.svg' enabled=True
[EntityModelLib] Icon try SVG: mymod:textures/gui/emotes/rear.svg
[EntityModelLib]   -> OK (SVG)
[EntityModelLib] Wheel chosen: 'Rear', sending request.
```

### Server examples
```text
[EntityModelLib] Request from 'Winter' uid=ABC123: entityId=1234, emote='Rear'.
[EntityModelLib]   - Target resolved by id: 'mymod:warhorse' within 6m.
[EntityModelLib]   - TryPlayEmote('Rear') => OK
```

### Discovery / Missing Animations
```text
[EntityModelLib] [mymod:warhorse] Emotes discovered: 3. Anim set size: 18.
[EntityModelLib] [mymod:warhorse] Ignored (missing anims): Bow -> 'bow', Graze -> 'graze_idle'.
```

---

## Adding Emotes & Icons (JSON)

Attach the behavior to your entity JSON:

```jsonc
"behaviors": [
  {
    "code": "RideableEmotes",
    "properties": {
      "langDomain": "mymod",
      "langPrefix": "emote",
      "ismountable": true,
      "emoteList": [
        { "label": "Nod",  "anim": "nod",  "type": "once",  "icon": "mymod:textures/gui/emotes/nod.svg" },
        { "label": "Rear", "anim": "rear", "type": "toggle" },
        { "label": "Graze","anim": "graze","type": "loop", "loops": 2 }
      ]
    }
  }
]
```

**Fields**
- `label` — What the wheel shows (also used for localization lookups).  
- `anim` — Animation code present on the entity’s client model. If missing, the emote is ignored (see `debugDumpKnownAnims`).  
- `type` — `"once"`, `"loop"`, or `"toggle"` (toggle freezes AI until toggled off).  
- `loops` — Optional minimum repeats for loop-type.  
- `icon` — Optional SVG/PNG. If absent, the wheel draws localized text.

### How Icon Loading Works

When you specify `"icon": "mymod:textures/gui/emotes/rear.svg"` the loader tries:

**Domains (in order):**
1. Domain in your path (e.g., `mymod`)  
2. The behavior’s `langDomain`  
3. `game`

**Path variants (first success wins):**
```
<your path as-is>
textures/<path>
gui/<path>
textures/gui/<path>
hud/<path>
```

**Formats (in order):**
1. SVG  
2. PNG  
3. Bitmap upload fallback

Enable `debugIconLoadTrace` to see each attempt and the final success.

### Localization Keys

For text-only wedges (no icon) the wheel tries:
```
<langDomain>:<langPrefix>-<slug-of-label>
entitymodellib:<langPrefix>-<slug-of-label>
<langPrefix>-<slug-of-label>
```
You can also pass a direct key by starting the label with `@`, e.g. `"label": "@mymod:emote-rear"`.

---

## Common Pitfalls & Fixes

- **Emote not appearing:**  
  Turn on `debugDumpKnownAnims`. If it shows under *Ignored (missing anims)*, the `anim` name doesn’t exist on the model. Fix the animation name or add it to the model.

- **Server denies request:**  
  Enable `debugLogEmoteRequests`. Look for messages about `restrictToMountedOnly`, `respectEntityIsMountable`, or “another player rides the entity”.

- **Icon not showing:**  
  Enable `debugIconLoadTrace`. Verify the attempted domain/path/format. Adjust your `icon` string accordingly.

- **No logs at all:**  
  Ensure `debugEnabled` is `true`. Detail flags are ignored if the master switch is off.

---

## About the Commented Developer Branch

- **Readable code:** Files are heavily commented with plain-English explanations and punctuation — aimed at beginners learning Vintage Story modding.  
- **Stable names:**  
  - Namespace: `EntityModelLib`  
  - Behavior code: `"RideableEmotes"`  
  - Network channel: `entitymodellib:net`  
  - Hotkey id: `entitymodellib-emote-wheel`  
  - Config file: `entitymodellib.json`  
- **Production tip:** For release builds, set `debugEnabled: false` (and/or remove debug calls) to silence all diagnostics.

---

## Troubleshooting Checklist

- [ ] `debugEnabled: true` in `entitymodellib.json`.  
- [ ] Only the flags you need are on (start with `debugDumpKnownAnims` or `debugLogEmoteRequests`).  
- [ ] Your entity JSON includes `"code": "RideableEmotes"`.  
- [ ] `anim` names exactly match the client model’s animations.  
- [ ] For icons, follow the loader’s trace and fix domain/path/format.  
- [ ] If requests are denied, confirm mount-related flags and who’s riding the entity.

---

*Questions or improvements? Open an issue or PR with logs + your JSON snippet so we can help fast.*
