# API Reference

The framework's public surface is intentionally small — four interfaces in
`Gambonanza.ModSdk`, a fluent builder in `Gambonanza.GambitApi`, and a helper
class in `Gambonanza.GameUI`. Everything else is your code reaching into the
game via reflection.

---

## `Gambonanza.ModSdk.IMod`

```csharp
public interface IMod
{
    void OnLoad(IModContext context);
}
```

Required. Implement on the class named in `mod.json` `"entry"`. The loader
instantiates it with `Activator.CreateInstance` (so it needs a parameterless
constructor — the implicit one is fine) and calls `OnLoad` exactly once per
session, on the main Unity thread, before any gameplay scene loads.

---

## `Gambonanza.ModSdk.IModLifecycle`

```csharp
public interface IModLifecycle
{
    void OnEnable();
    void OnDisable();
}
```

Optional. Implement on the same class as `IMod` if your mod can be toggled at
runtime (`mods enable/disable <id>` in the console).

`OnEnable` fires immediately after `OnLoad` if the mod starts enabled, and
again on every toggle-on. `OnDisable` fires on toggle-off, and once at shutdown
if the mod was enabled.

A mod whose `mod.json` says `"enabled": false` is never loaded at all — its DLL
isn't touched.

---

## `Gambonanza.ModSdk.IModContext`

```csharp
public interface IModContext
{
    string      ModId        { get; }
    string      ModDirectory { get; }
    IConsoleApi Console      { get; }

    void   LogLine(string message);

    bool   IsKeybindHeld(string name);
    bool   WasKeybindPressed(string name);
    string GetKeybind(string name);

    event Action<UnityEngine.MonoBehaviour> OnSettingsOpened;
}
```

Passed to your `OnLoad`. Save it as a private field — almost everything beyond
`OnLoad` needs it.

| Member | Notes |
| ------ | ----- |
| `ModId` | The `"id"` from `mod.json`. |
| `ModDirectory` | Absolute path to your mod folder. `Path.Combine(ctx.ModDirectory, "art.png")` for files you ship. Follows the active modpack automatically. |
| `Console` | The in-game console. **Always non-null** — created before any mod loads. |
| `LogLine(msg)` | Writes `[ModHost] [<ModId>] <msg>` to the Unity log. |
| `IsKeybindHeld(name)` | True while the bind declared in `mod.json` is held. Poll from `Update`. |
| `WasKeybindPressed(name)` | True on the frame it goes down. |
| `GetKeybind(name)` | The configured bind as text, or `"unset"`. Useful in your own UI copy. |
| `OnSettingsOpened` | Fires every time the settings panel opens. Argument is the `SettingsCanvas`. **Make your handler idempotent** — it fires on every open. |

---

## `Gambonanza.ModSdk.IConsoleApi`

```csharp
public interface IConsoleApi
{
    void Print(string message, ConsoleLineColor color = ConsoleLineColor.Default);
    void PrintInfo(string message);
    void PrintWarn(string message);
    void PrintError(string message);

    void RegisterCommand(string name, string help, Action<string[]> handler,
                         ConsoleArgumentCompleter completer = null);
    void UnregisterCommand(string name);

    bool IsOpen { get; }
    void Open();
    void Close();
    void Toggle();
}

public delegate IEnumerable<string> ConsoleArgumentCompleter(string[] args, int argIndex);

public enum ConsoleLineColor { Default, Info, Warn, Error, Echo }
```

The in-game developer console — <kbd>`</kbd> or <kbd>F10</kbd>, or the
**CONSOLE** button on the home screen.

- **Lifetime:** created during `ModHost.LoadAll()`, *before* any mod's
  `OnLoad`. `ctx.Console` is never null.
- **Multi-word names** (`"gambit give"`) are supported and matched
  longest-first. The handler receives the args *after* the command name.
- **Re-registering a name overwrites** the previous handler. Unregister in
  `OnDisable`.
- **Completers return everything.** Don't prefix-filter — the console filters
  and ranks. Return null/empty when there's nothing to suggest.
- **Main thread only.** Don't `Print` from `logMessageReceived` or another
  thread.

Registering a command is the cheapest UI a mod can have. Full guide:
[Console Commands](Console-Commands).

---

## `mod.json`

Parsed by Unity's `JsonUtility`, which is why it is flat.

```json
{
    "id":           "MyMod",
    "name":         "My Mod",
    "version":      "1.0.0",
    "author":       "you",
    "entry":        "MyNamespace.MyModEntry",
    "enabled":      true,
    "gameVersion":  ">=1.0",
    "description":  "One line.",
    "dependencies": ["GambitApi"],
    "keybinds": [
        { "name": "toggle", "description": "toggle the overlay", "key": "F7" }
    ]
}
```

`id` and `entry` are the only required fields. `dependencies` drives the
topological load order. `keybinds` gives you rebinding, persistence and the
console UI for free; omit it and you get a default `toggle` bind, unset.

---

## `Gambonanza.GambitApi.GambitBuilder`

Fluent builder for custom gambits. Every method returns `this`. Only
`Create(id)` (first) and `Register()` (last) are required; order of the rest
doesn't matter.

### Entry

```csharp
public static GambitBuilder Create(string id);
```

`id` must be unique across all mods and is **permanent** — save data and
`give gambit <id>` both use it.

### Metadata

```csharp
.WithName(string)          // Display name AND localization key. Keep it stable.
.WithDescription(string)   // Card text, in the game's TMP markup, verbatim.
.WithRarity(Rarity)        // COMMON | RARE | EPIC | LEGENDARY
.WithFocus(params Gambit_Focus[])
.WithPrice(int)
```

**Valid rarities: `COMMON`, `RARE`, `EPIC`, `LEGENDARY`.** Those are the only
four vanilla's shop handles. `STRAIN` is rejected, logged, and replaced with
`COMMON`.

**Valid focuses:** `PAWN`, `ROOK`, `KNIGHT`, `BISHOP`, `QUEEN`, `KING`,
`MONEY`, `UTILITY`, `PROMOTION`, `WAIT`, `GOLDEN`, `BLESS`, `PROTECTIVE`,
`TRAP`, `PHANTOM`, `LANDING`, `SACRIFICE`, `PIECE_SELLER`, `GAMBIT_SELLER`,
`CRUMBLE`. Anything else falls back to `UTILITY`.

> The validation is not pedantry. An unrecognised category used to leave a
> gambit half-added to the library — an unobtainable "Locked" card, a wrong
> collection count, **and every gambit mod loaded after it silently broken.**

### Art

```csharp
.WithVisual(Sprite)        // Any pixel size; rescaled by world height.
.WithVisualScale(float)    // Multiplier on the on-board height. 1.0 = match
                           // vanilla exactly. Collection art is unaffected.
```

Aspect ratio matters, pixel count doesn't. Match a vanilla card's proportions
(the Kamikaze sample's 21×30 is a known-good reference). Drop `VisualScale`
below 1 if your art reads large because it's cropped tighter than vanilla.

### Behaviour

```csharp
.WithBaseGambit<T>()                 // T : BaseGambit — your own subclass.
.OnTrigger(Action<GambitBehaviour>)  // Quick path; uses SimpleGambit internally.
.CloneFrom(string vanillaId)         // Pick a specific vanilla prefab as template.
```

Neither one set means you cloned a vanilla prefab and kept vanilla's logic —
only useful for a deliberate re-skin.

### Visual flags

`Show*` toggles which in-game effects the card highlights. Vanilla uses these
to dim effects that don't apply.

```csharp
.ShowPromotion()   .ShowBless()          .ShowGolden()        .ShowProtect()
.ShowTrap()        .ShowPhantom()        .ShowWait()          .ShowGoldenTile()
.ShowBlessedTile() .ShowProtectedTile()  .ShowTrapTile()      .ShowPhantomTile()
.ShowLanding()     .ShowConsideredAs()
```

### Unlocks

```csharp
.WithUnlockInfo(Unlock_Infos)             // Standard challenge-based unlock.
.WithHintUnlockRequirement(int gambitId)  // Hint pointing at this gambit.
.AutoUnlock(bool)                         // true = available immediately.
```

`.AutoUnlock(true)` keeps testing fast and is what most published gambits ship
with.

### Finalizers

```csharp
.Build()      // Returns the GambitDefinition without enqueuing. For tests.
.Register()   // Returns it AND enqueues insertion into GambitLibrary.
```

`Register()` stages the gambit; GambitApi inserts it once `GambitLibrary` has
finished initialising, so early-loading mods are queued automatically.

### Example

```csharp
GambitBuilder.Create("MyMod_Coolio")
    .WithName("Coolio's Gambit")
    .WithDescription("<color=©>LANDING</color> on a piece does something cool.")
    .WithRarity(Rarity.EPIC)
    .WithFocus(Gambit_Focus.LANDING)
    .WithPrice(8)
    .WithVisual(ModGambitApi.LoadSprite(Path.Combine(ctx.ModDirectory, "coolio.png")))
    .WithVisualScale(0.9f)
    .WithBaseGambit<CoolioBehaviour>()
    .ShowLanding()
    .AutoUnlock(true)
    .Register();
```

---

## `Gambonanza.GambitApi.SimpleGambit`

```csharp
public class SimpleGambit : BaseGambit
{
    public Action<GambitBehaviour> OnTriggerAction { get; set; }
    public override void Trigger();
}
```

Lightweight `BaseGambit` for gambits that only need to invoke a delegate when
triggered. Wired automatically by `GambitBuilder.OnTrigger(...)`. For passives
or anything with per-event hooks, write your own `BaseGambit`.

---

## `Gambonanza.GambitApi.ModGambitApi`

```csharp
public static Sprite LoadSprite(string path);
```

Loads a PNG with the right pixel-art settings: `FilterMode.Point`, pivot
`(0.5, 0.5)`, and a PPU that `Register()` later rebuilds from the cloned
template's world height, so your card lands at vanilla's on-board size at any
resolution.

Returns `null` if the file is missing — the builder then falls back to a
placeholder, which is fine during development.

---

## `Gambonanza.GameUI.Pixel`

Static factory for in-game-styled UI. Clones live game prefabs where possible,
so visuals match exactly rather than approximately.

| Helper | What you get |
| ------ | ------------ |
| `Pixel.CreateButton(parent, label, onClick)` | A game-styled button. |
| `Pixel.CreateToggle(...)` | Button-style ON / OFF. |
| `Pixel.CreateCheckbox(...)` | Settings-style checkbox row. |
| `Pixel.CreateLabel(...)` | Styled text. |
| `Pixel.CreateModal(...)` | A full modal window — `Root`, `Content`, `Title`, `Toolbar`, `Status`, `Show()`/`Hide()`, `AddToolbarButton()`, `Hidden` event. |
| `Pixel.AddSettingsArrowRow(canvas, injectedName, title, initialValue, onLeft, onRight)` | Injects a ◄ value ► row into the live settings panel. |
| `Hierarchy.*` | Primitives for your own clone-and-patch code. |

`injectedName` should be unique across mods so you can find your own row again
and avoid adding a duplicate on every settings open.

**Full reference with worked examples, the clone-and-strip recipe, template
lifecycle and the colour-preservation rule:**
[`docs/UI_API.md`](https://github.com/bentrd/GambonanzaMods/blob/main/docs/UI_API.md).

---

## What's not in the API

- **Hooking individual game methods.** Use reflection or
  MonoBehaviour-as-patch — [Reflection Cookbook](Reflection-Cookbook).
- **Saving mod state into the player's save file.** Roll your own JSON under
  `ctx.ModDirectory` (which follows the active modpack) or
  `Application.persistentDataPath`.
- **Networking, Steam Workshop, achievement injection.** Out of scope. Note
  that the framework deliberately *pauses* achievements while mods are enabled.
