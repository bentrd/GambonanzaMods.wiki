# API Reference

The framework's public surface is intentionally small — three interfaces in
`Gambonanza.ModSdk`, a fluent builder in `Gambonanza.GambitApi`, and a
helper class in `Gambonanza.GameUI`. Everything else is your code reaching
into the game via reflection.

---

## `Gambonanza.ModSdk.IMod`

```csharp
public interface IMod
{
    void OnLoad(IModContext context);
}
```

Required. Implement on the class named in `mod.json` `"entry"`. The loader
instantiates this with `Activator.CreateInstance` (so it must have a
parameterless constructor — usually the implicit one is fine) and then
calls `OnLoad` exactly once per session.

---

## `Gambonanza.ModSdk.IModLifecycle`

```csharp
public interface IModLifecycle
{
    void OnEnable();
    void OnDisable();
}
```

Optional. Implement on the same class as `IMod` if your mod can be toggled
from the in-game **MODS** button without restarting the game.

`OnEnable` fires immediately after `OnLoad` if the mod starts enabled, and
again every time the player flips the toggle on. `OnDisable` fires when the
toggle is flipped off, and once at game shutdown if the mod was enabled.

---

## `Gambonanza.ModSdk.IModContext`

```csharp
public interface IModContext
{
    string ModId          { get; }
    string ModDirectory   { get; }
    void   LogLine(string message);

    event Action<UnityEngine.MonoBehaviour> OnSettingsOpened;
}
```

Passed to your `OnLoad`. Save it as a private field — almost everything
beyond `OnLoad` will need it.

| Member             | Notes                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------------- |
| `ModId`            | The `"id"` from `mod.json`.                                                                 |
| `ModDirectory`     | Absolute path to your mod folder. Use `Path.Combine(ctx.ModDirectory, "asset.png")` for files you ship. |
| `LogLine(message)` | Writes `[ModHost] [<ModId>] <message>` to the Unity log.                                    |
| `OnSettingsOpened` | Fires every time the player opens the settings panel. The argument is the SettingsCanvas `MonoBehaviour`. Subscribe in `OnLoad` to inject custom rows. |

---

## `Gambonanza.GambitApi.GambitBuilder`

A fluent builder for registering custom gambits. Returned by every method
so you can chain.

### Static entry

```csharp
public static GambitBuilder Create(string id);
```

`id` must be unique across all mods. Convention: `<ModId>_<GambitInternalName>`.

### Required-ish

```csharp
.WithName(string)         // Display name and localization key.
.WithDescription(string)  // Tooltip text. <color=©> tags are supported.
```

### Recommended

```csharp
.WithRarity(Rarity)                      // COMMON / UNCOMMON / RARE / EPIC / LEGENDARY
.WithFocus(params Gambit_Focus[])         // SACRIFICE / LANDING / SPAWN / etc.
.WithPrice(int)                           // Shop price.
.WithVisual(Sprite)                       // Any pixel size; API rescales to vanilla on-board size. Match vanilla aspect ratio.
```

### Behaviour

```csharp
.WithBaseGambit<T>()      // T : BaseGambit. Use your own subclass.
.OnTrigger(Action<GambitBehaviour>)        // Quick-fire alternative — uses SimpleGambit internally.
.CloneFrom(string vanillaId)               // Use a specific vanilla gambit as the prefab template.
```

If you call neither `WithBaseGambit<T>` nor `OnTrigger`, the builder will
clone the first available vanilla prefab and run vanilla's logic — only
useful if you specifically want a re-skin.

### Visual flags

`Show*` methods toggle which in-game effects this gambit highlights.
Vanilla gambits use these to dim/hide effects that don't apply to them.

```csharp
.ShowPromotion()      .ShowBless()         .ShowGolden()       .ShowProtect()
.ShowTrap()           .ShowPhantom()       .ShowWait()         .ShowGoldenTile()
.ShowBlessedTile()    .ShowProtectedTile() .ShowTrapTile()     .ShowPhantomTile()
.ShowLanding()        .ShowConsideredAs()
```

Set the ones whose effects your gambit responds to.

### Unlocks

```csharp
.WithUnlockInfo(Unlock_Infos)              // Standard challenge-based unlock.
.WithHintUnlockRequirement(int gambitId)   // Hint that points the player at this gambit.
.AutoUnlock(bool)                          // true = unlock immediately; false = lock until criteria met.
```

For samples, `.AutoUnlock(true)` keeps testing fast.

### Finalizers

```csharp
.Build()      // Returns the GambitDefinition without enqueuing — useful for tests.
.Register()   // Returns the def AND enqueues it for insertion into GambitLibrary.
```

`.Register()` is what you actually want in 99% of cases. Call it last.

### Example

```csharp
GambitBuilder.Create("MyMod_Coolio")
    .WithName("Coolio's Gambit")
    .WithDescription("<color=©>LANDING</color> on a piece does something cool.")
    .WithRarity(Rarity.EPIC)
    .WithFocus(Gambit_Focus.LANDING)
    .WithPrice(8)
    .WithVisual(MyMod.LoadSprite("coolio.png"))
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

Lightweight `BaseGambit` subclass for gambits that just need to invoke a
delegate when triggered. Wired up automatically when you use
`GambitBuilder.OnTrigger(...)`.

Use this when your gambit is purely active (only does something when the
player triggers it) and the effect is small. For passive gambits or
anything that needs per-event hooks, write your own `BaseGambit`.

---

## `Gambonanza.GambitApi.ModGambitApi`

```csharp
public static Sprite LoadSprite(string path);
```

Loads a PNG from disk into a `Sprite` with the right pixel-art settings:

- `FilterMode.Point` (no blur).
- Pivot `(0.5f, 0.5f)`.
- Pixels-per-unit `100f` initially — `GambitBuilder.Register()` later rebuilds
  the in-game sprite at a PPU derived from the cloned template's world height,
  so your card lands at the same on-board size as vanilla regardless of pixel
  resolution.

Returns `null` if the file is missing — pair with a fallback for nicer
behaviour during development.

---

## `Gambonanza.GameUI.Pixel`

Static factory of in-game-styled UI components. Clones live game prefabs
where possible so the visuals match exactly.

### Buttons

```csharp
public static UnityEngine.UI.Button CreateButton(Transform parent, string label, Action onClick);
```

### Settings rows

```csharp
public static GameObject AddSettingsArrowRow(
    MonoBehaviour settingsCanvas,
    string injectedName,
    string title,
    string initialValue,
    Action onLeft,
    Action onRight);
```

Inserts a left-arrow / value / right-arrow row into the settings panel.
`injectedName` should be unique across mods so you can find your row again
in `OnSettingsOpened` if you need to update its value.

### Toggles & checkboxes

`Pixel.CreateToggle`, `Pixel.CreateCheckbox` — see
[`docs/UI_API.md`](https://github.com/bentrd/GambonanzaMods/blob/main/docs/UI_API.md)
for the full reference (it covers a few more helpers and includes worked
examples).

---

## What's not in the API

There is no public API for:

- Hooking into individual game methods. Use reflection or
  `MonoBehaviour`-as-patch — see [Reflection Cookbook](Reflection-Cookbook).
- Saving mod state to the player's save file. Roll your own JSON file under
  `IModContext.ModDirectory` (or `Application.persistentDataPath` if you
  prefer not to live next to the DLL).
- Networking, Steam Workshop integration, achievement injection. Out of
  scope for the framework — write your mod against vanilla APIs directly.
