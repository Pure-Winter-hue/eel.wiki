# Backend (for Modders): Syncing, Validation, and Quirks

**Entity Emote Library (EEL)** is server-authoritative. The client only opens the wheel and *asks* to play an emote; the server validates, starts/stops the animation, and the engine replicates that state to everyone.

---

## Syncing

1. **Player picks an emote** in the wheel (client-side UI).
2. The client sends a **small RPC** → server with `{ entityId, emoteKey, flags }`.
3. The **server validates** (see *Validation rules* below).
4. If valid, the **server starts/stops the animation** on the entity.
5. Because the animation changed **server-side**, the **engine syncs** it to **all nearby clients**.  
   - Late joiners also see **looping/toggled** emotes already running.

> TL;DR: *Client requests → Server decides → Engine replicates.*

---

## Server Validation

- **Distance check:** target must be **nearby** (short-range / “interaction” distance).  
  *(Library uses a squared-distance check; no streaming positions are needed.)*
- **Mounted restrictions:**  
  - `restrictToMountedOnly` — if `true`, only the **rider** can trigger emotes on the entity they ride.  
  - **Third-party rider protection:** cannot send emotes to an entity **already ridden by someone else** (default).
- **Mountable vs pet distinction:**  
  - `respectEntityIsMountable` — if `true`, “free-aim” emotes can go to **non-mountable** pets/companions, but **not** to mounts.
- **Entity & anim sanity:** target exists, emote key known, animation code present on both sides.

If any check fails, the request is ignored (no client desync possible).

---

## Performance & reliability

- **Bandwidth:** extremely low — only **start/stop events** are sent; **no continuous streaming**.
- **Edge cases handled:**
  - Wheel **closes on player death** (no lingering toggles).
  - **Anti-spam on ridden entities** (others can’t spam your mount).
  - **Chunk unload / despawn** stops the emote server-side (no “stuck” loops).
  - **Movement cancel**: if an emote entry has `"cancelOnMove": true`, server stops it as soon as the entity moves.

---

## Timing & Debounce

- **Click debounce** – about 250 ms, to avoid accidental double-fires while selecting in the wheel.  
- **Toggle handling**:
  - `"type": "once"` → plays once and ends  
  - `"type": "toggle"` → first call starts, second call stops  
- The toggle state is tracked **server-side**, so all clients stay consistent.

---

## Labels & Icons

- **Labels**
  - Long labels automatically scale down to fit in the wedge.  
  - Outlines are drawn so text stays readable against the world.  
  - `label: "@key"` pulls translations from `lang/*.json`  
  - If plain text is given, EEL also tries slug keys so you can localize later without changing JSON.  

- **Icons**
  - You can supply either `.svg` or `.png`  
  - The loader tries several fallback paths: `textures/...`, `hud/...`, `gui/...`, `textures/gui/...`  
  - Domains are checked in order: explicit → your mod → `game`  
  - Icons are centered and scaled to fit neatly in the wedge.  
  - If the icon fails to load, the wheel shows a `?` and logs the reason. [If using the debugger version of the mod.]  
  - If both `label` and `icon` are given, the icon takes priority.  

---

## Timing & debouncing

- **Click debounce:** wheel clicks are **debounced (≈250 ms)** to prevent accidental double-fires while dragging/aiming.
- **Toggle semantics:**  
  - `"type": "once"` → play once and end.  
  - `"type": "toggle"` → first call **starts**, second call **stops**; state lives on the **server**.

---

## Server config (file: `config/rideemotelib.json`)

| Option                      | Type   | Default | What it does                                                                 |
|----------------------------|--------|---------|------------------------------------------------------------------------------|
| `restrictToMountedOnly`    | bool   | `false` | If `true`, only the player **riding** an entity can trigger its emotes.     |
| `respectEntityIsMountable` | bool   | `true`  | If `true`, free-aim emotes affect **pets/companions** but **not** mounts.   |

> These rules are enforced **server-side** and apply to all mods that use EEL.


