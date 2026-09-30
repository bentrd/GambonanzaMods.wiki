# API Reference

New to the APIs? Start with [Using the Official APIs](Using-the-Official-APIs)
for API selection, dependency setup and lifecycle examples.

The framework's public surface is intentionally small — four interfaces in
`Gambonanza.ModSdk` and a helper class in `Gambonanza.GameUI`, plus three
library mods for the usual kinds of content: fluent builders for gambits
(`Gambonanza.GambitApi`) and strains (`Gambonanza.StrainApi`), and control of
the crumble (`Gambonanza.CrumbleApi`). Everything else is your code reaching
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

`WithName` and `WithDescription` are injected into the game's localization
tables under `<id>_name` / `<id>_description` keys, and re-injected
automatically whenever the player switches language (the game rebuilds its
text cache on a language change, which used to blank modded card text). One
string serves all eleven languages — per-language gambit text isn't
supported.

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

### UI explanation flags

Vanilla cards that use a keyword mechanic show small **explainer boxes**
alongside the description wherever the card's full tooltip appears — the
shop, the collection, and hovering the card mid-run. Each box is a title
plus vanilla's one-line definition of the mechanic, already translated into
the game's eleven languages.

Each `Show*` method turns exactly one box on for your card. All fourteen are
off by default, and they are display-only — no gameplay effect.

**Enable the flag for every keyword your description uses, and no others.**
That is what vanilla cards do: the player who has never seen the mechanic
gets vanilla's own definition of it in their language, and unrelated boxes
just crowd the tooltip.

Piece states:

| Method | Explainer box | Vanilla's text | Description markup |
| ------ | ------------- | -------------- | ------------------ |
| `.ShowGolden()` | GOLDEN PIECE | "Give +$2 at the end of the game and reset to DEFAULT piece." | `<color=∞>` |
| `.ShowBless()` | BLESSED PIECE | "Once captured, return to your stock." | `<color=ƒ>` |
| `.ShowProtect()` | PROTECTED PIECE | "Can't be captured." | `<color=æ>` |
| `.ShowTrap()` | TRAPPED PIECE | "Can't move." | `<color=◊>` |
| `.ShowPhantom()` | PHANTOM PIECE | "Sell for $0 and disappear at the end of a game." | `<color=ß>` |

Tiles — each explains the tile that applies the matching piece state:

| Method | Explainer box | Vanilla's text | Description markup |
| ------ | ------------- | -------------- | ------------------ |
| `.ShowGoldenTile()` | GOLDEN TILE | "Moving a piece on this tile turns it into a GOLDEN PIECE." | `<sprite=1>` `<color=∞>` |
| `.ShowBlessedTile()` | BLESS TILE | "Moving a piece on this tile BLESSES it." | `<sprite=0>` `<color=ƒ>` |
| `.ShowProtectedTile()` | PROTECT TILE | "Moving a piece on this tile PROTECTS it." | `<sprite=2>` `<color=æ>` |
| `.ShowTrapTile()` | TRAP TILE | "When an enemy piece steps on this tile, TRAPS it." | `<sprite=3>` `<color=◊>` |
| `.ShowPhantomTile()` | PHANTOM TILE | "Moving a piece on this tile grants a PHANTOM copy of it." | `<sprite=12>` `<color=ß>` |

Actions and concepts:

| Method | Explainer box | Vanilla's text | Description markup |
| ------ | ------------- | -------------- | ------------------ |
| `.ShowLanding()` | LANDING | "Placing a piece from stock to board during a game." | `<color=©>` |
| `.ShowWait()` | WAIT | "Skip your turn without playing." | `<color=µ>` |
| `.ShowPromotion()` | PROMOTION | "Transform a PAWN into another piece when it reaches the end of the board." | `<rainb l=0.5>` |
| `.ShowConsideredAs()` | COUNTED AS | "For Gambit effects only, this piece is treated as the specified piece. (This piece keeps its normal movement)." | — |

The **Description markup** column is the matching vocabulary from
[Writing card text](Your-First-Gambit#writing-card-text): a description that
says `<color=◊>TRAP</color>` tiles is a card that sets `.ShowTrapTile()`.
That is exactly what the SpikesGambit sample does — "Enemy pieces that step
on TRAP tiles are captured instead of trapped" sets `.ShowTrapTile()` and
nothing else. A card that referenced both trap tiles and landing would set
both flags.

One vanilla explainer has no flag: ADJACENT PIECE ("Refers to every piece
next to another one vertically or horizontally."). GambitApi doesn't expose
it — if your card cares about adjacency, spell the rule out in your
description instead.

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

Static convenience surface. The builder is the usual way in; everything else
here is for the cases the builder doesn't cover.

```csharp
public static GambitBuilder CreateGambit(string id);
public static void   Register(GambitDefinition def);
public static void   RegisterAll(params GambitDefinition[] defs);
public static void   Unlock(string gambitId);
public static Sprite LoadSprite(string filePath, Vector2? pivot = null);
```

| Member | Notes |
| ------ | ----- |
| `CreateGambit(id)` | Alias for `GambitBuilder.Create(id)`. |
| `Register(def)` | Registers a hand-built `GambitDefinition` — the plain-data object the builder fills. Its public fields map 1:1 to the builder methods (plus the `Show*` bools as plain fields). Rarity and focus are re-validated at registration, so a definition assembled without the builder gets the same guards. |
| `RegisterAll(defs)` | `Register` in a loop. |
| `Unlock(id)` | Force-unlock a gambit right now. Pair with `.AutoUnlock(false)` to gate your gambit behind your own condition. Unlike `AutoUnlock` — which queues and retries until the game's unlock manager is up — this is a one-shot: it silently does nothing if called before the unlock manager exists. |
| `LoadSprite(path, pivot?)` | PNG loader with the right pixel-art settings — details below. |

### `LoadSprite`

Loads a PNG with `FilterMode.Point` and an optional pivot (default centre,
`(0.5, 0.5)`). Any pixel size works: the PPU you get here is provisional, and
`Register()` rebuilds the in-game sprite with a PPU computed from the cloned
template's world height, so your card lands at vanilla's on-board size at any
resolution.

Returns `null` if the file is missing — the builder then falls back to a
magenta "?" placeholder, which is fine during development.

---

## `Gambonanza.CrumbleApi.Crumble`

The Crumble Control API, a library mod like GambitApi. It exposes the crumble
mode the game keeps private in `CrumbleManager`. Reference
`Gambonanza.CrumbleApi.dll`, add `"dependencies": ["CrumbleApi"]` to your
`mod.json`, and call the static `Crumble` class from a gambit, a mod, or the
console.

Everything is safe to call before a run exists (during `OnLoad`, in the menu):
handles are remembered and applied once the game's `CrumbleManager` is found,
reads return zero/false, and actions are no-ops. `Crumble.IsBound` tells you
whether the API has hooked the game yet.

### The one-gambit example

```csharp
using Blukulele.CHE;
using Gambonanza.CrumbleApi;

public sealed class GambitBedrock : BaseGambit
{
    private CrumbleHandle _freeze;

    // Start/OnDestroy is exactly the lifetime of "the player owns this card".
    private void Start()     => _freeze = Crumble.Freeze(this);
    private void OnDestroy() => _freeze?.Dispose();

    public override void Trigger() => VisualEffect();
}
```

Register it with `GambitBuilder.Create("bedrock")....WithBaseGambit<GambitBedrock>().Register()`
as usual. Passing `this` as the owner means the handle is released on its own
when Unity destroys the gambit, so a card that is sold mid-run cannot leave the
board frozen even if `OnDestroy` never ran.

### Modifiers

Each returns a `CrumbleHandle` (`IDisposable`). Dispose it to undo. Handles
from different mods stack; the console's `crumble` command lists who holds what.

| Call | While the handle is alive |
| ---- | ------------------------- |
| `Crumble.Freeze(owner = null, label = null)` | The crumble is paused: the countdown does not tick, tiles that are shaking do not fall, and the crumble picks no new tiles. Everything resumes where it left off. Tiles the Mask boss, a Crumbler enemy or the heavy-landing strain shake outside the per-turn step still queue up and fall together on the first step after release. |
| `Crumble.Block(owner = null, label = null)` | Crumble mode cannot begin. The countdown still ticks but stalls one turn short of the threshold. Does nothing to a crumble already under way - use `Stop()` for that. |
| `Crumble.Delay(turns, owner = null, label = null)` | Adds `turns` to the countdown. The indicator under the board grows the extra lights and the enemy AI's "urgency" reads the longer wait. A saved run resumes against it too: the game decides "resume in crumble mode" before gambits are re-created, so when a Delay lands during a just-loaded stage and the counter is below the new threshold, the API undoes that relaunch. Delays sum, capped at `Crumble.MaxExtraTurns` (500); `Crumble.ExtraTurns` is the number that counts. `handle.Turns` is settable, so a gambit can grow its delay over a run. Use `Block()` for "never". |

`owner` is any `UnityEngine.Object`; when it is destroyed the handle releases
itself. `label` is for diagnostics and defaults to the owner's component type
or the calling assembly.

### Direct actions

| Call | What it does |
| ---- | ------------ |
| `Crumble.Start(fireEvents = true)` | Begin crumble mode now, exactly as the game does when the countdown runs out: the counter is raised to the threshold (so a save resumes in crumble mode), `OnCrumble` fires (Scepter, Chamberlain react), the CRUMBLE build influence grows, particles and banner play. `fireEvents: false` is what the game does when resuming a save. |
| `Crumble.Stop(resetCounter = true)` | End crumble mode: flag off, particles off, every shaking tile settles, and the countdown restarts from zero. With `resetCounter: false` the next turn will start it again (fanfare included) unless a `Block` or `Delay` is in place. |
| `Crumble.TurnCounter = n` | Set the countdown counter; the indicator lights follow. |
| `Crumble.ShakeTile(tile)` | Make a tile shake (the game's `CrumblerEffect`). Shaking tiles fall on the next step only while something drives the crumble - crumble mode, a Crumbler enemy, the Mask boss or the CRUMBLE_STOCK_TO_BOARD strain - otherwise they keep shaking until one of those starts, or until `CalmTile`. |
| `Crumble.CalmTile(tile)` | Stop a tile shaking and forget it, so it will not fall. |
| `Crumble.RestoreTile(tile)` | Bring a fallen tile back, as the game does between stages. |
| `Crumble.ShakeNextBatch()` | Run the game's own "pick the next tiles to shake" once (2 tiles, 3 with the BIG CRUMBLE strain, from the run's seeded random). |
| `Crumble.RefreshIndicator()` | Rebuild the indicator from the current numbers. The API calls it itself after anything it changes. |

### Reads

| Member | Meaning |
| ------ | ------- |
| `IsBound` | The API has found `CrumbleManager` and hooked its per-turn step. |
| `IsActive` | Crumble mode is on. The game's `CrumbleMode` flag, except that a frozen crumble still reads true during the few frames the API masks the flag around the game's step (settable, but prefer `Start`/`Stop`). |
| `TurnCounter` | Turns played this stage as the game counts them: a capture skips the next tick, and so does using Wait while a Clock enemy is on the board. |
| `BaseTurnsToWait` | The wait the game itself uses, read from the scene once (5 in current builds). |
| `ExtraTurns` / `TurnsToWait` | Delay total after the cap / `Base + Extra`, which is what the game reads as `TurnToWait`. |
| `WaveBonusTurns` | The game's per-wave addition: 0 for the first five stages, then +1 per five stages up to 5. With Better AI it is (that + 1) x 1.5 rounded up, so 2 on the first five stages and up to 9. |
| `Threshold` / `TurnsUntilCrumble` | `TurnsToWait + WaveBonusTurns` / turns left before crumble mode begins. |
| `SkipNextIncrement` | The game's one-shot "do not tick this turn" flag (set by the game on a capture, and on Wait while a Clock enemy is on the board). Set it from `OnBeforeStep` to skip a single tick by hand. |
| `IsFrozen` / `IsBlocked` | At least one live `Freeze` / `Block` handle exists. |
| `CrumblerInGame` | The game's flag for a Crumbler enemy being on the board. |
| `ShakingTiles` / `FallenTiles` | Copies of the game's private tile lists. |
| `Handles` | Every live handle, for diagnostics. |
| `Manager` | The live `CrumbleManager`, for anything the API does not wrap. |

### Events

`Crumble.OnBeforeStep` fires at the start of each player turn just before the
game's own crumble step - the private method that ticks the counter, starts
crumble mode, drops shaking tiles and shakes new ones. Handles are applied
after it fires, so anything you set there (e.g. `SkipNextIncrement`) is
honoured. `Crumble.OnAfterStep` fires right after the step.

### How it hooks a private method without Harmony

`CrumbleManager.Start` subscribes its private `PlayerTurnEffects` to
`TurnManager.OnPlayerCheckIfCanPlay`, a plain multicast `Action`. Multicast
delegates invoke in subscription order, and a delegate built with
`Delegate.CreateDelegate` over the same target and method compares equal to the
game's own, so the API finds it in the invocation list and rebuilds the list as
`[before, PlayerTurnEffects, after]`. It re-checks that a few times a second
and repairs it if anything re-subscribes. Freeze masks `CrumbleMode` and
`CrumblerInGame` and hands the step an empty tile list for its duration; Block
clamps the counter one short of the threshold and skips the tick; Delay rewrites
the private `m_TurnToWait` so every reader of `TurnToWait` sees the longer
wait. Source: `sample_mods/CrumbleApi/src/CrumbleCore.cs`.

Things to know:

- Tiles already shaking when a Freeze starts keep shaking and fall on the first
  step after it ends.
- Block does not touch a crumble that is already active, and a run saved with
  the counter past the threshold resumes in crumble mode regardless.
- `Manager.OnCrumble` cannot veto a crumble: the game invokes it before it
  commits the flag. Use `Block()` to prevent one, and `OnAfterStep` (watch
  `IsActive` go false to true) to react once it is on.
- Disabling the CrumbleApi mod from the console restores the game's wait and
  removes the hook; existing handles stay inert until it is re-enabled.
- Like everything in this framework it binds to game internals by name. A game
  update that renames one of the private fields or methods it reflects on logs
  a warning at load and the affected parts go inert; a renamed public type or
  member (`CrumbleManager`, `TurnManager.OnPlayerCheckIfCanPlay`, ...) still
  breaks the API the way it breaks any mod compiled against the game.

---

## `Gambonanza.StrainApi`

The Strain Creation API, a library mod like GambitApi. A **strain** is one of
the game's run modifiers - No Queen, Tile Exhauster, Time is money! - picked
before a run and in force for all of it. StrainApi lets a mod add its own.
Reference `Gambonanza.StrainApi.dll`, add `"dependencies": ["StrainApi"]` to
your `mod.json`, and build strains with `StrainBuilder`. Walkthrough:
[Your First Strain](Your-First-Strain).

Modded strains go on the game's own Custom strain screen: StrainApi adds arrows
either side of the STRAINS title that page over to **MOD STRAINS**, 15 cards a
page, drawn like the game's own. Their heat counts on the gauge like any other
strain (and may take it past 30). They come with Custom runs only; the preset
difficulties are left alone. The console's `strain on <id>` picks too. Picks
lock in when the next run starts, and the run keeps them - through quitting
and continuing - until another run starts.

Three words, used precisely throughout: **registered** (a loaded mod defined
it this session), **selected** (the player picked it for their next run - a
saved preference), **active** (it is on the run being played right now).

### The one-strain example

```csharp
using Gambonanza.StrainApi;

StrainBuilder.Create("taxman")
    .WithName("Taxman")
    .WithDescription("Every game costs <color=*>$1</color> to start.")
    .OnGameStart(strain => PayTheTaxman())
    .Register();
```

Registering needs nothing from the game, so it is immediate and works from
`OnLoad`. Registering in `OnEnable` and calling `Strains.Unregister(id)` in
`OnDisable` makes a strain mod hot-toggleable.

### `StrainBuilder`

Every method returns `this`; only `Create(id)` (first) and `Register()` (last)
are required.

| Call | Notes |
| ---- | ----- |
| `Create(string id)` | Lowercase letters, digits, `-` and `_`, up to 40 characters. **Permanent**: the player's picks and saved runs refer to it. |
| `.WithName(string)` | Display name. Defaults to the id. |
| `.WithDescription(string)` | One sentence, in the game's markup (`<color=*>$1</color>`). The card's tooltip renders it like the game's own; the console shows it as plain text. |
| `.WithHeat(int)` | What the strain adds to the heat gauge, like the game's own (1 to 3). 0 to `Strains.MaxHeat` (9); defaults to 1. |
| `.WithIconFile(string path)` | The card's icon, a PNG in your mod's folder (path relative to it). Point-filtered; the game's own strain icons are 33x27 pixel art. |
| `.WithIcon(Sprite)` / `.WithGameIcon(string spriteName)` | The icon as a sprite you made, or borrowed from one of the game's sprites by name. With none of the three, the card shows a question mark. |
| `.IncompatibleWith(params string[] ids)` | Picking either side unpicks the other. One side is enough; unknown ids are fine. |
| `.WithBehaviour<T>()` | `T : StrainBehaviour`, spawned while the strain is active. |
| `.OnActivate` / `.OnDeactivate` | `Action<StrainBehaviour>` around the strain's stay on a run. |
| `.OnRunStart` / `.OnGameStart` / `.OnPlayerTurn` / `.OnGameEnd` / `.OnShopOpen` | `Action<StrainBehaviour>`, see the hook table below. |
| `.Build()` | The `StrainDefinition` without registering it. |
| `.Register()` | Builds and registers it; returns the definition, or `null` if it was rejected (bad or duplicate id, abstract behaviour type - the log says why). |

### The hooks

A strain uses the builder delegates, a `StrainBehaviour` subclass, or both (the
override runs first). An exception in any hook is logged and contained - it
never reaches the game or another strain.

| Override | Builder | When |
| -------- | ------- | ---- |
| `Awake` / `Start` | `.OnActivate` | The strain came alive on the run: a new run started with it, or a saved run with it was continued. |
| `OnRunStarted()` | `.OnRunStart` | A **new** run started with it. Once per run, never on Continue: the place for one-time changes to the run itself (money, pieces, gambits), which the game saves with the run. |
| `OnGameStarted()` | `.OnGameStart` | A game (one match) began. Once per game. |
| `OnPlayerTurn()` | `.OnPlayerTurn` | The start of each of the player's turns (`TurnManager.OnPlayerTurn`). |
| `OnGameEnded()` | `.OnGameEnd` | The game is over: won, lost, or left mid-way. |
| `OnShopOpened()` | `.OnShopOpen` | The shop opened after a game. |
| `OnDestroy` | `.OnDeactivate` | Put away: the player left the run, the strain was taken off it, it was unregistered, or StrainApi was disabled. |

"Started" hooks fire only when something actually starts. Continuing a saved
run gives no `OnRunStarted`, and continuing into the middle of a game or the
shop gives no `OnGameStarted` / `OnShopOpened` (that game still gets its
`OnGameEnded`). `Awake`/`Start` run either way; `Strains.IsGameInProgress`
tells you whether you came back mid-game.

### `StrainBehaviour`

```csharp
public abstract class StrainBehaviour : MonoBehaviour
{
    public StrainDefinition Definition { get; }   // set before Awake runs
    public string Id { get; }
    protected virtual void OnRunStarted();
    protected virtual void OnGameStarted();
    protected virtual void OnPlayerTurn();
    protected virtual void OnGameEnded();
    protected virtual void OnShopOpened();
    protected void Log(string message);           // [StrainApi] [<id>] message
}
```

One instance per active strain, on its own hidden GameObject that lives
exactly as long as the strain is on the run being played. So `Start` /
`OnDestroy` bracket the strain the way they bracket a gambit's ownership, and
anything that takes an owner can take `this` - a CrumbleApi handle, say
([Extra Strains' `ShortFuseStrain.cs`](https://github.com/ben-gambo/mods/blob/main/ExtraStrains/src/ShortFuseStrain.cs)).

### `Strains`

| Member | Meaning |
| ------ | ------- |
| `All`, `Get(id)`, `IsRegistered(id)` | The registry, in registration order. |
| `Register(def)`, `Unregister(id)` | `Unregister` puts an active strain away first; the player's pick and the saved run keep the id, so registering it again brings everything back. |
| `IsSelected(id)`, `Selected`, `SetSelected(id, bool)`, `ClearSelection()` | The picks for the next run. Picking one unpicks its incompatibles. Never touches the run being played. |
| `IsRunInProgress`, `IsGameInProgress` | From a run starting or being continued until the player leaves it for the main menu; a game being played within it. |
| `IsActive(id)`, `Active` | Strains on the run being played. |
| `GetBehaviour(id)`, `GetBehaviour<T>()` | The live behaviour of an active strain. |
| `Apply(id, out error)`, `Remove(id, out error)` | Put a strain on (or take it off) the run being played, now. `Apply` gives it what a run started with it would have seen by now: activation, `OnRunStarted`, and `OnGameStarted` if a game is on. The saved run remembers. For testing and cheats. |
| `IsVanillaActive(Strain)`, `VanillaActive` | The game's own strains, read from the flag the game checks (`StrainManager.ActivatedStrain`): `Strains.IsVanillaActive(Strain.TILE_EXHAUST)`. Between runs it still holds the last run's. |
| `IsBound` | StrainApi has found the game's `GameManager` and is following it. |
| `OnRunStarted`, `OnRunResumed`, `OnRunLeft`, `OnSelectionChanged` | Events. `OnRunLeft` fires on the way back to the main menu, whether the player quit, lost or won - the game does not say which, and a run left mid-way can still be continued. |

### How it follows the run

The game raises no "run started" event. StrainApi watches
`GameManager.onStateChanged` (and polls `CurrentState`) and reads each state as
a phase: `MENU` leaves the run (every way out of a run ends there), `LOAD_RUN`
means Continue, `PIECE_SELECTION`/`BOARD_PLACEMENT`/`INGAME`/`WIN`/`RESULT`/
`LOSE`/`SHOP` and the between-games screens only happen inside a run, and
everything else - `PAUSE`, `SETTINGS`, `RUN_INFO`, `PROMOTION` - changes
nothing (the game re-enters `INGAME` when they close; same game). A run state
while not in a run starts a new run, unless the game just passed through
`LOAD_RUN`. As a fallback, `ChessDataManager.CurrentWave` going backwards also
means a new run. That logic lives in `RunTracker`, which is plain C# with unit
tests: `dotnet test sample_mods/StrainApi/Tests`.

Things to know:

- The player's picks and the strains each run started with are saved to
  `<Application.persistentDataPath>/GambonanzaMods/StrainApi.json` - outside
  the mod folder, which the manager replaces on every update.
- A strain whose mod is missing when a run is continued is skipped (and
  logged); reinstalling the mod brings it back on the next Continue.
- `wave set` to an earlier wave in the console looks like a new run to the
  fallback above.
- Like everything in this framework it binds to game members by name; a game
  update that renames `StrainManager.ActivatedStrain`, `TurnManager.OnPlayerTurn`
  or a `State` member breaks the build the way it breaks any mod compiled
  against the game.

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
- **Saving mod state into the player's save file.** Store your own JSON under
  `Application.persistentDataPath` for durable state. The manager replaces
  `ctx.ModDirectory` when updating a mod, so files there may be lost.
- **Networking, Steam Workshop, achievement injection.** Out of scope. Note
  that the framework deliberately *pauses* achievements while mods are enabled.
