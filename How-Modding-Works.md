# How Modding Works

Read this once and the rest of the wiki will make sense.

Gambonanza is a Unity game whose runtime is plain managed code (.NET Standard
2.1). The modding framework is a thin layer on top of two things:

1. A handful of **IL injections** into the game's main DLL.
2. A **mod loader** (`Gambonanza.ModHost.dll`) that the game now calls during
   boot.

Everything else — your mods, the console, texture packs, modpacks, the
registry, the manager — is built *on top of* that, not into the game.

---

## The patch

The patcher injects exactly **four call sites** into vanilla Gambonanza's
`Assembly-CSharp.dll`. That is the entire footprint.

| Where | What gets called | Why |
| ----- | ---------------- | --- |
| `Blukulele.Core.GameManager.Start` | `ModHost.LoadAll()` | Boot: console, mod loading, texture packs. |
| `Blukulele.CHE.CanvasMenu.OnEnable` | `ModHost.OnHomeMenuOpenedInvoke(this)` | Adds the **CONSOLE** button to the home screen. |
| `Blukulele.CHE.SettingsCanvas.OnEnable` | `ModHost.OnSettingsOpenedInvoke(this)` | Fans out to mods that subscribed via `IModContext.OnSettingsOpened`. |
| `AchievementManager.UnlockAchievement` / `.IncreaseAchievement` | `ModHost.ShouldBlockAchievement(name)` | Pauses Steam achievements while any mod is enabled. |

Implications:

- **The rest of the game runs as vanilla.** Save files, online features and
  network protocol are untouched.
- **The patcher is idempotent.** It always reads from a backup
  (`Assembly-CSharp.dll.orig`), so re-running never compounds.
- A marker class `__GambonanzaModHostPatched` is injected so the patcher (and
  the manager) can detect a previous run.
- If Steam re-verifies and replaces `Assembly-CSharp.dll`, re-patch — from the
  manager, or with `./build.sh`. The original is preserved as `.orig`.

### Why achievements pause

Some mods make rare achievements trivial to earn. With at least one mod
enabled, the game stops unlocking achievements and stops counting progress
toward them; disable everything and it behaves exactly as vanilla.
`achievements on` in the console lifts the pause for the current session.
Worth remembering when a tester says "my stats stopped moving".

---

## Boot sequence

```
GameManager.Start
    │
    ├── ModHost.LoadAll()
    │       │
    │       ├── Create the console (before any mod loads — so ctx.Console
    │       │   is always valid in OnLoad)
    │       │
    │       ├── Locate Mods/ ($GAMBONANZA_MODS_DIR override, or
    │       │   <game install>/Mods, or a platform fallback)
    │       │
    │       ├── Topologically sort mod folders by mod.json "dependencies"
    │       │
    │       ├── For each folder, in that order:
    │       │       ├── Read mod.json
    │       │       ├── Skip entirely if "enabled": false  ← the DLL is not
    │       │       │   even loaded; a disabled mod is completely inert
    │       │       ├── Find the DLL containing the type named in "entry"
    │       │       ├── Assembly.LoadFrom(dll)
    │       │       ├── Activator.CreateInstance(entryType)
    │       │       └── instance.OnLoad(modContext)
    │       │
    │       ├── Logs "loaded N mod(s)."
    │       │
    │       └── Apply texture packs — AFTER mods, deliberately, so a mod
    │           that ships its own art always wins over a re-skin
    │
    └── …vanilla Start() body (FPS setup, save load, scene transition)
```

`OnLoad` runs **once per session, on the main Unity thread**, before any
gameplay scene has loaded. Use it to:

- Save the `IModContext` for later use.
- Subscribe to `OnSettingsOpened`.
- Register console commands via `ctx.Console`.
- Spawn `MonoBehaviour`s with `DontDestroyOnLoad`.
- Register custom gambits via `GambitApi` (registration is queued internally
  and fires once `GambitLibrary` has finished initialising).
- Register custom strains via `StrainApi` (immediate: a strain needs nothing
  from the game until a run starts).

Things you should **not** do in `OnLoad`:

- Touch most `SingletonMonoBehaviour<T>.Instance` fields — they aren't up yet.
  Defer with a coroutine on a `MonoBehaviour` you spawn yourself.
- Assume any UI prefabs are loaded.
- Read save data or run state.

---

## Lifecycle

`Gambonanza.ModSdk.IMod` has one method:

```csharp
public interface IMod
{
    void OnLoad(IModContext context);
}
```

If your mod can be turned on and off at runtime, also implement
`IModLifecycle`:

```csharp
public interface IModLifecycle
{
    void OnEnable();
    void OnDisable();
}
```

`OnEnable` fires immediately after `OnLoad` if the mod starts enabled, and
again whenever it is toggled back on (`mods enable <id>` in the console).
`OnDisable` fires on toggle-off, and once at shutdown if the mod was enabled.
Use them to spawn / kill your runner `MonoBehaviour`, subscribe / unsubscribe
from events, and register / unregister your console commands.

A mod that starts `"enabled": false` never gets loaded at all — this is
deliberate. Mods that do their work at load time (custom gambits, for one)
used to ignore the toggle entirely.

---

## Load order and dependencies

`mod.json` may declare `"dependencies": ["GambitApi"]`. ModHost topologically
sorts the discovered folders so a dependency's `OnLoad` runs first. A missing
dependency logs a warning and pushes your mod to the end of the queue rather
than blocking the load — so a library mod that isn't installed degrades to "my
mod ran but the API wasn't there", which you should handle defensively.

Library mods (`GambitApi`, `'Point A' Manager`) exist precisely so several mods
can share one hard-won piece of reflection instead of each re-deriving it.

---

## The two hook events

- **`IModContext.OnSettingsOpened`** fires every time the player opens the
  settings panel and hands you the `SettingsCanvas` `MonoBehaviour`. Use it to
  inject custom rows — see [Your First Mod](Your-First-Mod) and
  `Pixel.AddSettingsArrowRow`.
- The home-menu hook is used internally to add the **CONSOLE** button and is
  not currently exposed to mods. Ask if you need it.

Subscribers to `OnSettingsOpened` must be **idempotent** — the panel can be
opened many times in one session, and you'll get an event each time.

---

## The console

Press <kbd>`</kbd> or <kbd>F10</kbd> in game, or the **CONSOLE** button on the
home screen. It is created before any mod loads, so `ctx.Console` is always
valid, never null.

It is not just for players: registering a command is the cheapest possible UI
for a mod's settings, and it costs three lines.

```csharp
ctx.Console.RegisterCommand("mymod", "mymod [on|off] - toggle the thing",
    args => { /* … */ });
```

Full list of built-ins and the registration API:
[Console Commands](Console-Commands).

---

## Keybinds

Declare them in `mod.json` and the framework handles rebinding, persistence and
the console UI for you:

```json
"keybinds": [
  { "name": "threatDisplay", "description": "hold to show enemy threats", "key": "Space" }
]
```

Read them from your runner:

```csharp
if (ctx.IsKeybindHeld("threatDisplay")) { /* … */ }
if (ctx.WasKeybindPressed("threatDisplay")) { /* … */ }
```

Players rebind with `keybind <mod> <name>` in the console and then press the
key. You never write a rebinding UI.

---

## Where everything lives at runtime

```
Gambonanza/
├── …/Managed/                       (Gambonanza_Data/Managed on Win/Linux)
│   ├── Assembly-CSharp.dll          patched — calls ModHost
│   ├── Assembly-CSharp.dll.orig     vanilla backup
│   ├── Gambonanza.ModSdk.dll        the public API
│   ├── Gambonanza.ModHost.dll       loader + console + texture packs
│   └── Gambonanza.GameUI.dll        Pixel.* helpers
└── Mods/                            ← the ACTIVE modpack's mods
    ├── GambitApi/{mod.json, *.dll}
    └── YourMod/{mod.json, *.dll}
```

**Modpacks matter to you as an author.** The manager gives players named
setups, exactly one active, and the active one's mods *are* this `Mods/`
folder — inactive ones are parked in the manager's data directory. So:

- Your mod is installed into whichever modpack is active. That's why a tester
  saying "I installed it and nothing happened" is sometimes "you installed it
  into a modpack you aren't playing".
- Nothing about your mod needs to know modpacks exist. Write to
  `ctx.ModDirectory` and you follow the modpack around automatically.

---

## The mod manifest (`mod.json`)

```json
{
    "id":           "MyMod",
    "name":         "My Mod",
    "version":      "1.0.0",
    "author":       "your name",
    "entry":        "MyNamespace.MyModEntry",
    "enabled":      true,
    "gameVersion":  ">=1.0",
    "description":  "What this mod does, one short line.",
    "dependencies": ["GambitApi"],
    "keybinds":     [{ "name": "toggle", "description": "toggle it", "key": "F7" }]
}
```

| Field | Notes |
| ----- | ----- |
| `id` | **Required.** Unique. Used by the console and as the registry key. |
| `entry` | **Required.** Fully qualified type implementing `IMod`. The loader scans every DLL in your folder for it. |
| `enabled` | Initial state. `false` means the DLL is never loaded. Toggle at runtime with `mods enable/disable <id>`. |
| `gameVersion` | Informational today. Use `>=1.0`. |
| `dependencies` | Ids of mods whose `OnLoad` must run first. |
| `keybinds` | Optional. `name`, `description`, `key`. Omit and you get a default `toggle` bind, unset. |

The manifest is parsed by Unity's `JsonUtility`, which is why it is flat.
Nested objects and arrays-of-arrays will not survive.

---

## Why no Harmony?

Harmony / MonoMod runtime detours work, but they ship a lot of code per mod and
fail in exciting ways when several mods patch the same method. This framework
keeps the patch surface tiny — four calls — and routes everything else through
plain reflection.

If you genuinely need to alter a method's behaviour, you have two clean
options:

1. **Reflection.** Read or write the field that *drives* the behaviour, rather
   than rewriting the method that reads it.
2. **MonoBehaviour-as-patch.** Attach a fresh `MonoBehaviour` to the live
   target, watch the relevant field in `LateUpdate`, and react. The canonical
   reference is `sample_mods/GambitApi/src/CollectionPaginationPatch.cs`.

Worked examples: [Reflection Cookbook](Reflection-Cookbook).

---

## Texture packs are not mods

A texture pack is **art and wording, never code** — replacement sprites and
replacement strings, applied at runtime after mods load. Players build them in
the manager, no programming involved, and they can be published to the registry
like mods.

Two things to know as a mod author:

- **Mods win.** A mod that ships its own art loads first, so a re-skin can
  never break your UI.
- **Sprites live on shared sheets**, not individual files — 210 gambit icons on
  one 512×512 texture. The manager does the compositing so the game only ever
  loads a whole finished sheet.

See [Your First Texture Pack](Your-First-Texture-Pack).

---

Next: **[Your First Mod](Your-First-Mod)**.
