# Modder’s Quick Start — Entity Emote Library (EEL)

Add an **emote wheel** to any entity using **only JSON**. This page shows **where to put the JSON**, **what each field means**, and **how to localize labels**. For troubleshooting, see the **Debugging** wiki page.

---

## Where does the JSON go?

Use **entity behaviors**. On 1.20+, register on **both sides** and keep shared settings in `behaviorConfigs`.

```jsonc
{
  "behaviorConfigs": {
    "rideableemotes": {
      "ismountable": true,
      "langDomain": "mymod", // If using labels instead of icons, you can localize them.
      "langPrefix": "emote",
      "emoteList": [
        { "label": "Rear",   "anim": "rear",   "type": "once" },
        { "label": "Buck",   "anim": "buck",   "type": "once" },
        { "label": "Bite",   "anim": "attack", "type": "once" },
        { "label": "Lay",    "anim": "sit",    "type": "toggle", "cancelOnMove": true,
          "icon": "mymod:textures/gui/emotes/sit-icon.png" }, //Icons are optional, otherwise it just uses label. :) Use only pngs right now.
        { "label": "Piaffe", "anim": "piaffe", "type": "toggle", "cancelOnMove": false }
      ]
    }
  },
  "client": { "behaviors": [ { "code": "rideableemotes" } ] },
  "server": { "behaviors": [ { "code": "rideableemotes" } ] }
}
```
# The rest is pretty much optional or just good to know, or for the advanced.
```

```
### Alternative (inline on each side)
(Under both client AND server, but NOT in entity behaviors, because you're using inline keys.)
![alt](https://i.ibb.co/9kHL2j0X/Screenshot-2025-09-11-232604.png)

> **Notes**  
> • Client plays the animation on the model; server can gate who may trigger.  
> • Root-level `behaviors[]` is not used for entities; use `client.behaviors[]` / `server.behaviors[]`.  
> • `behaviorConfigs` is 1.20+ and applies to **both** sides automatically.

---

## Emote entry — what each piece does

Each wedge on the wheel is one object in `emoteList`:

```jsonc
{ "label": "Rear", "anim": "rear", "type": "toggle", "loops": 1, "cancelOnMove": true }
```

- **`label`** — Shown to the player. Plain text or a localization key (see below).  
- **`anim`** — Animation code on the entity’s client model. (Custom emote-only anims are fine.)  
- **`type`** — Playback:
  - `"once"` → play once and stop.
  - `"loop"` → loop until `loops` is reached (or cancelled).
  - `"toggle"` → start on first select, stop on next select.
- **`loops`** *(int, optional)* — Minimum repeats for `"loop"`.
- **`cancelOnMove`** *(bool, optional)* — **Stop the emote when movement input occurs.**
  - `true` → cancel as soon as the entity starts to move (good for **Lay/Sit**).
  - `false` → allow the emote to continue while moving (good for **Piaffe**, idle gaits).

> Tip: set `cancelOnMove` explicitly per emote to avoid surprises.

---

## Localization (labels)

### A) Direct label
```json
{ "label": "Rear", "anim": "rear", "type": "toggle" }
```

### B) Explicit key in `label`
```jsonc
{ "label": "@mymod:emote.rear", "anim": "rear", "type": "toggle" }
```
`assets/mymod/lang/en.json`
```json
{ "emote.rear": "Rear" }
```

### C) Auto-key from label with `langDomain` + `langPrefix`
```jsonc
"langDomain": "mymod",
"langPrefix": "emote",
"emoteList": [
  { "label": "Rear",      "anim": "rear", "type": "toggle" },
  { "label": "Head Nod",  "anim": "nod",  "type": "once"   }
]
```
`assets/mymod/lang/en.json`
```json
{
  "emote.rear": "Rear",
  "emote.head-nod": "Head Nod"
}
```
**Working Example**
![alt](https://i.ibb.co/qLhPh1Gh/Screenshot-2025-09-11-233819.png)

---

## Icons (optional)
64x64 square pngs are recommended and are case sensitive. You can mix text labels and pngs if you want.
```jsonc
{ "label": "@mymod:emote.rear", "anim": "rear", "type": "toggle",
  "icon": "mymod:textures/gui/emotes/rear.png" }
```

---

## Where to read next
See **Debugging** (separate wiki page) for log flags, common pitfalls, and server-side rules.