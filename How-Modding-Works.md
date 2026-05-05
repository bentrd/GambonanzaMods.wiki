# How Modding Works

Gambonanza is a Unity game whose runtime is plain managed code (.NET
Standard 2.1). The modding framework is a thin layer on top of two things:

1. A handful of **IL injections** into the game's main DLL.
2. A **mod loader** (`Gambonanza.ModHost.dll`) that the game now calls
   during boot.

Everything else is your code as a normal .NET DLL.

---

## The patch

The patcher injects exactly **three calls** into vanilla Gambonanza's
`Assembly-CSharp.dll`. That is the entire footprint.

| Where                                     | What gets called                                    |
| ----------------------------------------- | --------------------------------------------------- |
| `Blukulele.Core.GameManager.Start`        | `ModHost.LoadAll()`                                 |
| `Blukulele.CHE.CanvasMenu.OnEnable`       | `ModHost.OnHomeMenuOpenedInvoke(this)`              |
| `Blukulele.CHE.SettingsCanvas.OnEnable`   | `ModHost.OnSettingsOpenedInvoke(this)`              |

Implications:

- Only those three call sites are altered. The rest of the game runs as
  vanilla. Save files, online features, anti-cheat (none in Gambonanza), and
  network protocol are completely untouched.
- The patcher is **idempotent** — it always reads from a backup
  (`Assembly-CSharp.dll.orig`), so re-running never compounds.
- A marker class `__GambonanzaModHostPatched` is injected so the patcher can
  detect a previous run.

If Steam ever re-verifies the install and replaces `Assembly-CSharp.dll`,
just re-run `./build.sh` from the repo. The original is preserved as
`.orig`; the script handles everything.

---

## Boot sequence

```
GameManager.Start
    │
    ├── ModHost.LoadAll()
    │       │
    │       ├── Locate Mods/ folder (one of: $GAMBONANZA_MODS_DIR override,
    │       │   <game install>/Mods, or platform-specific fallback)
    │       │
    │       ├── For each subfolder:
    │       │       ├── Read mod.json
    │       │       ├── Skip if "enabled": false
    │       │       ├── Find DLL named in "entry"
    │       │       ├── Assembly.LoadFrom(dll)
    │       │       ├── Activator.CreateInstance(entryType)
    │       │       └── instance.OnLoad(modContext)
    │       │
    │       └── Logs "loaded N mod(s)."
    │
    └── …vanilla Start() body (FPS setup, save load, scene transition)
```

`OnLoad` runs **once per session, on the main Unity thread**, before any
gameplay scenes have loaded. Use it to:

- Save the `IModContext` for later use.
- Subscribe to context events (`OnSettingsOpened`).
- Spawn `MonoBehaviour`s with `DontDestroyOnLoad`.
- Register custom gambits via `GambitApi` (the registration is queued
  internally; it actually fires once `GambitLibrary` finishes initialising).

Things you should **not** do in `OnLoad`:

- Touch most `SingletonMonoBehaviour<T>.Instance` fields. They aren't up
  yet. Defer with a coroutine on a `MonoBehaviour` you spawn yourself.
- Assume any UI prefabs are loaded.
- Read save data or run state.

---

## Lifecycle events

`Gambonanza.ModSdk.IMod` has one method:

```csharp
public interface IMod
{
    void OnLoad(IModContext context);
}
```

If your mod can be enabled and disabled at runtime from the in-game mod
manager, also implement `IModLifecycle`:

```csharp
public interface IModLifecycle
{
    void OnEnable();
    void OnDisable();
}
```

`OnEnable` is called immediately after `OnLoad` if the mod is enabled, and
again if the player toggles it back on at runtime. `OnDisable` is called when
the player toggles it off. Use these to spawn / kill the runner
`MonoBehaviour`, subscribe / unsubscribe from events, etc.

---

## The two hook events

`IModContext.OnSettingsOpened` fires every time the player opens the
settings panel. It hands you the `MonoBehaviour` for the settings canvas.
Use it to inject custom rows — see [Your First Mod](Your-First-Mod) and the
`Pixel.AddSettingsArrowRow` helper.

There is a sibling event for the home menu (used internally by the framework
to add the **MODS** button) but it is not exposed to mods at the moment —
ask if you need it.

---

## Where everything lives at runtime

```
Gambonanza/
├── Gambonanza.app/Contents/Resources/Data/Managed/   ← macOS layout
│   ├── Assembly-CSharp.dll          ← patched, calls ModHost.LoadAll
│   ├── Assembly-CSharp.dll.orig     ← backup of vanilla
│   ├── Gambonanza.ModSdk.dll        ← the public API
│   ├── Gambonanza.ModHost.dll       ← the mod loader
│   ├── Gambonanza.GameUI.dll        ← Pixel.* helpers
│   └── …vanilla Unity DLLs
└── Mods/
    ├── SpeedMod/
    │   ├── mod.json
    │   └── Gambonanza.SpeedMod.dll
    ├── GambitApi/
    │   ├── mod.json
    │   └── Gambonanza.GambitApi.dll
    └── …
```

On Windows / Linux the path to `Managed/` is
`Gambonanza_Data/Managed/` instead.

---

## The mod manifest (`mod.json`)

```json
{
    "id":          "MyMod",
    "name":        "My Mod",
    "version":     "1.0.0",
    "author":      "your name",
    "entry":       "MyNamespace.MyModEntry",
    "enabled":     true,
    "gameVersion": ">=1.0",
    "description": "What this mod does, one short line."
}
```

| Field         | Notes                                                                                                    |
| ------------- | -------------------------------------------------------------------------------------------------------- |
| `id`          | Unique identifier. Used by the in-game mod manager and as the dictionary key in `ModRegistry`.           |
| `entry`       | Fully qualified type that implements `IMod`. The loader scans every DLL in your mod folder for it.        |
| `enabled`     | Initial state. Toggleable from the in-game **MODS** button — the mod manager persists toggle state.       |
| `gameVersion` | Currently informational. Use `>=1.0`.                                                                    |

---

## Why no Harmony?

Harmony / MonoMod runtime detours work, but ship a lot of code per mod and
fail in exciting ways when several mods patch the same method. The author of
this framework intentionally chose to keep the patch surface tiny (three
calls) and have everything else go through plain reflection.

If you genuinely need to alter a method's behaviour, you have two clean
options:

1. **Reflection**: read or write the field that drives the behaviour, rather
   than rewriting the method that reads it.
2. **MonoBehaviour-as-patch**: attach a fresh `MonoBehaviour` to the live
   target, watch the relevant field in `LateUpdate`, and react. See
   `sample_mods/GambitApi/src/CollectionPaginationPatch.cs` for the canonical
   reference of this pattern.

The [Reflection Cookbook](Reflection-Cookbook) has worked-out examples.
