# Script Emotes — Triggering Emotes from C#

Sometimes you don’t want the player to open the wheel. You want the creature to emote **automatically** — e.g., the horse *piaffes* when fed a sugar cube, a mount *lays down* on “rest,” or an NPC *waves* during a cutscene. This page shows how to **fire emotes from code** and how to shape their behavior.

> For troubleshooting, see the separate **Debugging** page. This guide focuses on usage, not diagnostics.

---

## When to use script‑driven emotes

- **Item interactions** — feed a treat; play a celebratory emote.  
- **AI/behavior cues** — animal sits when tired, nods after taming, threatens on aggro.  
- **Cutscenes / quests** — coordinated gestures across multiple entities.  
- **Server automation** — admin commands, events, or plugins that nudge RP.

Script requests do **not** need to appear on the emote wheel. You can play **custom, emote‑only animations** that you exported just for these moments (e.g., `emote_piaffe`).

---

## The model (server ↔ client)

- The **entity must have the emote behavior** registered (`client.behaviors[]` and `server.behaviors[]`).  
- You can keep shared settings under `behaviorConfigs.rideableemotes` (1.20+).  
- A script **requests** an emote on the server; the library validates/gates and has the client **play** the animation.

---

## Getting the behavior

Obtain the behavior instance from the entity you want to emote:

```csharp
using Vintagestory.API.Common;
// ...

var beh = entity.GetBehavior<EntityBehaviorRideableEmotes>();
if (beh == null) return; // entity doesn't support emotes
```

> If you’re calling from an item or block, you usually want the **mounted** entity or the **target** entity:
> ```csharp
> var rider = byEntity as EntityPlayer;
> var mount = byEntity.MountedOn?.Entity;  // if you want the player's mount
> var beh = mount?.GetBehavior<EntityBehaviorRideableEmotes>();
> ```

---

## Requesting an emote

Call into the behavior with an **emote spec**. The exact method names may differ depending on your version; this is the intended usage pattern.

```csharp
// Example API shape
public enum EmotePlayType { Once, Loop, Toggle }

public class EmoteSpec {
    public string Anim;          // e.g., "piaffe" or "emote_piaffe"
    public EmotePlayType Type;   // Once | Loop | Toggle
    public int Loops = 1;        // For Type=Loop
    public bool CancelOnMove;    // Stop when movement input occurs
    public string Label;         // Optional display label (not required for script)
    public string IconPath;      // Optional, if you also surface it on the wheel
}

bool accepted = beh.RequestEmote(
    new EmoteSpec {
        Anim = "piaffe",
        Type = EmotePlayType.Toggle,
        Loops = 1,
        CancelOnMove = false,
        Label = null
    },
    (byEntity as EntityPlayer)?.Player  // who caused it (optional)
);
```

- **`Anim`**: any valid animation code on the entity’s client model — it does **not** have to be listed in the wheel’s `emoteList`.  
- **`Type`**: `Once`, `Loop`, or `Toggle`.  
- **`Loops`**: only used for `Loop`.  
- **`CancelOnMove`**: if `true`, movement cancels the emote (great for sit/lay).  
- **Return value**: `true` if accepted; `false` if gated/denied (e.g., wrong entity, rule).

> If your API surface looks slightly different (e.g., `PlayEmote`, `TryRequestEmote`, or a struct with other names), the **concepts and fields are the same** — use your IDE to inspect `EntityBehaviorRideableEmotes` for the exact signature.

---

## Stopping / swapping a toggle

- For **toggle** emotes, call the same request again to stop, **or** call an explicit stop if exposed:
  ```csharp
  beh.StopEmote("piaffe"); // optional convenience if available
  ```
- Starting a **new** emote typically preempts the current one (library dependent). If you need a hard stop first, call `StopEmote(...)` before the next request.

---

## Example 1 — “Treat” item triggers a mount emote

When the player finishes using your treat item, the mount starts a fancy step for 4 seconds.

```csharp
public override void OnHeldInteractStop(float secondsUsed, ItemSlot slot, EntityAgent byEntity, BlockSelection blockSel, EntitySelection entitySel)
{
    if (byEntity.Api is not ICoreServerAPI sapi) return;    // only on server

    var mount = byEntity.MountedOn?.Entity;
    var beh = mount?.GetBehavior<EntityBehaviorRideableEmotes>();
    if (beh == null) return;

    // Start the piaffe (toggle that doesn't cancel on move)
    beh.RequestEmote(new EmoteSpec {
        Anim = "emote_piaffe",
        Type = EmotePlayType.Toggle,
        CancelOnMove = false
    }, (byEntity as EntityPlayer)?.Player);

    // Stop after 4 seconds
    sapi.Event.RegisterCallback((_) => {
        beh.StopEmote("emote_piaffe");
    }, 4000);
}
```

---

## Example 2 — Auto‑sit when “resting” flag is set

Your creature’s AI toggles a “resting” state; when it flips on, run a sit animation that cancels on movement.

```csharp
void OnAiStateChanged(EntityAgent entity, bool resting)
{
    var beh = entity.GetBehavior<EntityBehaviorRideableEmotes>();
    if (beh == null) return;

    if (resting)
    {
        beh.RequestEmote(new EmoteSpec {
            Anim = "sit",
            Type = EmotePlayType.Toggle,
            CancelOnMove = true
        });
    }
    else
    {
        beh.StopEmote("sit");
    }
}
```

---

## Example 3 — Cutscene sequence (nod twice, then bow)

Chain emotes with simple timers.

```csharp
ICoreServerAPI sapi = api as ICoreServerAPI;
var beh = entity.GetBehavior<EntityBehaviorRideableEmotes>();

// 1) Nod twice
beh.RequestEmote(new EmoteSpec { Anim = "nod", Type = EmotePlayType.Loop, Loops = 2 });

// 2) After 1.6s, do a bow
sapi.Event.RegisterCallback(_ => {
    beh.RequestEmote(new EmoteSpec { Anim = "bow", Type = EmotePlayType.Once });
}, 1600);
```

---

## Notes & best practices

- **Side**: request from the **server** so rules/ownership apply uniformly; the library will handle client playback.  
- **Entity availability**: always `null`‑check the behavior and make sure the entity actually has the emote behavior registered.  
- **Script‑only animations**: export your `emote_*` animations on the model and reference them by code; they do not have to be listed in the wheel.  
- **Cancel on move**: set per emote so motion either breaks (sit/lay) or continues (gaits like piaffe).  
- **Localization**: not required for script calls, but you can still use labels/keys if you also surface the same emote on the wheel.

---

## See also

- **Modder’s Quick Start** — JSON wheel setup.  
- **Patching Other Mods** — add emotes to third‑party entities via JSON Patch.  
- **Debugging** — how to inspect decisions and rule gating (separate page).