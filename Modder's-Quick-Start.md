# Modder’s Quick Start — Entity Emote Library (EEL)

Add an **emote wheel** to any entity using **only JSON**. This shows **where it goes**, **what each field means**, and **how to localize labels**. For troubleshooting, see the **Debugging** wiki page.

---

## Where does the JSON go?

EEL is an **entity behavior**. In Vintage Story **1.20+**, you should:

- **Register the behavior** in **both** `client.behaviors[]` and `server.behaviors[]` (unless you’re purposely making it client- or server‑only).  
- Put the **shared settings** in **`behaviorConfigs`** so you don’t duplicate them on both sides (recommended).

### Recommended layout (1.20+)

```jsonc
{
  "behaviorConfigs": {
    "rideableemotes": {
      "langDomain": "mymod",
      "langPrefix": "emote",
      "emoteList": [
        { "label": "Rear",      "anim": "rear",            "type": "toggle" },
        { "label": "Head Nod",  "anim": "nod",             "type": "once"   },
        { "label": "Graze",     "anim": "graze",           "type": "loop", "loops": 2 },
        { "label": "Fin Flare", "anim": "emote_finflare",  "type": "once"   }  // custom emote
      ]
    }
  },
  "client": {
    "behaviors": [
      { "code": "rideableemotes" }
    ]
  },
  "server": {
    "behaviors": [
      { "code": "rideableemotes" }
    ]
  }
}
```

### Alternative (inline on each side)

```jsonc
"client": {
  "behaviors": [
    { "code": "rideableemotes", "langDomain": "mymod", "langPrefix": "emote",
      "emoteList": [ { "label": "Rear", "anim": "rear", "type": "toggle" } ] }
  ]
},
"server": {
  "behaviors": [
    { "code": "rideableemotes", "langDomain": "mymod", "langPrefix": "emote",
      "emoteList": [ { "label": "Rear", "anim": "rear", "type": "toggle" } ] }
  ]
}
```

> **Notes**  
> • Client plays the animation on the model; server can gate who may trigger.  
> • Root-level `behaviors[]` is not used for entities; use `client.behaviors[]` / `server.behaviors[]`.  
> • `behaviorConfigs` is 1.20+ and applies to **both** sides automatically.

---

## Emote entry — what each piece does

Each wedge on the wheel is one object in `emoteList`:

```jsonc
{ "label": "Rear", "anim": "rear", "type": "toggle", "loops": 1 }
```

- **`label`** — Shown to the player. Plain text or a localization key (see below).  
- **`anim`** — Animation code on the entity’s client model.  
- **`type`** — How it plays:  
  - `"once"` → play once and stop.  
  - `"loop"` → loop until it meets `loops` (or is cancelled).  
  - `"toggle"` → start on first select, stop on next select.  
- **`loops`** *(int, optional)* — Minimum repeats for `"loop"`. Ignored by `"once"`/`"toggle"`.

> **Custom animations for emotes**: You can have animations that are **only** used by the emote wheel (e.g., `emote_finflare`) and reference them via `anim`. As long as you saved them as an animation on the shape in VSMC, you can use them as an emote! You can also patch other people's existing mods with your custom emotes. (See patching page, WIP explaining.)

---

## Localization (labels the right way)

You can show a human string **or** route through your lang files.

### A) Direct label
```json
{ "label": "Rear", "anim": "rear", "type": "toggle" }
```

### B) Explicit key in `label`
Use an **at‑prefixed** key and define it in your lang file.

```jsonc
{ "label": "@mymod:emote.rear", "anim": "rear", "type": "toggle" }
```
`assets/mymod/lang/en.json`
```json
{
  "emote.rear": "Rear",
  "emote.graze": "Graze"
}
```

### C) Auto-key from label with `langDomain` + `langPrefix`
Set these once and write human labels; EEL **slugifies** the label to build `<domain>:<prefix>.<slug>`.

```jsonc
"langDomain": "mymod",
"langPrefix": "emote",
"emoteList": [
  { "label": "Rear",      "anim": "rear", "type": "toggle" },
  { "label": "Head Nod",  "anim": "nod",  "type": "once"   }
]
```
Expected keys in `assets/mymod/lang/en.json`:
```json
{
  "emote.rear": "Rear",
  "emote.head-nod": "Head Nod"
}
```

> If a key is missing, EEL falls back to the raw `label` text.

---

## Icons (optional)

Reference an icon with a domain path (SVG or PNG).

```jsonc
{ "label": "@mymod:emote.rear", "anim": "rear", "type": "toggle",
  "icon": "mymod:textures/gui/emotes/rear.svg" }
```

---

## Where to read next

See **Debugging** (separate wiki page) for log flags, common pitfalls, and server-side rules.