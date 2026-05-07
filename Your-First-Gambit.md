# Your First Gambit

A **gambit** is a passive or active card the player buys in the shop and
slots into one of five gambit slots during a run. Vanilla gambits are
defined in `GambitLibrary` and live as prefabs the game instantiates when
purchased.

Custom gambits are added via the `GambitApi` library mod, which provides a
fluent `GambitBuilder`. By the end of this page you will have a working
gambit named **Lucky Penny** that gives the player a coin every time their
piece lands on a tile.

This tutorial assumes you have already finished [Your First Mod](Your-First-Mod).

---

## 1. Project setup

Create a new mod folder following the same pattern as [Your First Mod](Your-First-Mod),
named `LuckyPenny/`.

The csproj needs an extra project reference to `GambitApi`, plus a couple
more Unity refs. Use this `LuckyPenny.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>netstandard2.1</TargetFramework>
    <AssemblyName>LuckyPenny</AssemblyName>
    <RootNamespace>LuckyPenny</RootNamespace>
    <LangVersion>latest</LangVersion>
    <Nullable>disable</Nullable>
    <AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
    <CopyLocalLockFileAssemblies>false</CopyLocalLockFileAssemblies>
  </PropertyGroup>

  <ItemGroup>
    <ProjectReference Include="..\..\src\ModSdk\ModSdk.csproj">
      <Private>false</Private>
    </ProjectReference>
    <ProjectReference Include="..\GambitApi\GambitApi.csproj">
      <Private>false</Private>
    </ProjectReference>
  </ItemGroup>

  <ItemGroup>
    <Reference Include="Assembly-CSharp">
      <HintPath>..\..\refs\Assembly-CSharp.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="UnityEngine.CoreModule">
      <HintPath>..\..\refs\UnityEngine.CoreModule.dll</HintPath>
      <Private>false</Private>
    </Reference>
  </ItemGroup>

</Project>
```

`mod.json`:

```json
{
    "id":          "LuckyPenny",
    "name":        "Lucky Penny",
    "version":     "1.0.0",
    "author":      "you",
    "entry":       "LuckyPenny.LuckyPennyMod",
    "enabled":     true,
    "gameVersion": ">=1.0",
    "description": "Earn 1 coin every time your piece lands."
}
```

---

## 2. Write the gambit behaviour

Every gambit needs a `MonoBehaviour` that runs while it is equipped. The
simplest path is to extend `BaseGambit` from the game.

`LuckyPennyGambit.cs`:

```csharp
using Blukulele.CHE;
using UnityEngine;

namespace LuckyPenny
{
    /// <summary>
    /// Runtime behaviour for the Lucky Penny gambit. Subscribes to landing
    /// events while the gambit is in a slot. When a player piece lands, give
    /// the player one coin.
    /// </summary>
    public class LuckyPennyGambit : BaseGambit
    {
        private void OnEnable()
        {
            // BasePieceBehaviour.OnPieceLanded fires whenever any piece lands.
            BasePieceBehaviour.OnPieceLanded += HandlePieceLanded;
        }

        private void OnDisable()
        {
            BasePieceBehaviour.OnPieceLanded -= HandlePieceLanded;
        }

        private void HandlePieceLanded(BasePieceBehaviour piece, TileBehaviour tile)
        {
            // Only react to player pieces.
            if (piece == null || piece.PieceColor != PieceColor.WHITE) return;

            // Add 1 coin via the game's CashManager singleton.
            var cash = SingletonMonoBehaviour<CashManager>.IsCreated()
                ? SingletonMonoBehaviour<CashManager>.Instance
                : null;
            if (cash != null) cash.AddCash(1);
        }

        // Trigger() is called by the engine when the gambit's "active" effect
        // runs. Lucky Penny is a passive — leave it empty.
        public override void Trigger() { }
    }
}
```

Two patterns to notice:

- **Static event subscription.** `OnPieceLanded` is a static event on
  `BasePieceBehaviour`. Subscribing in `OnEnable` and unsubscribing in
  `OnDisable` is the safe pattern — Unity calls these whenever the gambit
  GameObject is activated / destroyed, so we never leak subscriptions.
- **Singleton timing.** `CashManager` doesn't exist on the title screen.
  `IsCreated()` keeps the gambit safe in any context.

---

## 3. Register the gambit

`LuckyPennyMod.cs`:

```csharp
using System.IO;
using Blukulele.CHE;
using Gambonanza.GambitApi;
using Gambonanza.ModSdk;
using UnityEngine;

namespace LuckyPenny
{
    public sealed class LuckyPennyMod : IMod
    {
        public void OnLoad(IModContext ctx)
        {
            ctx.LogLine("registering Lucky Penny.");

            // Optional: load a custom sprite from <ModDirectory>/penny.png. Any pixel size
            // works — GambitApi rescales it to the vanilla on-board size automatically. The
            // KamikazeGambit sample ships at 21×30, which is a known-good reference shape.
            // If the file is missing, ModGambitApi.LoadSprite returns null and the builder
            // falls back to a placeholder — fine for early dev.
            var spritePath = Path.Combine(ctx.ModDirectory, "penny.png");
            Sprite sprite  = ModGambitApi.LoadSprite(spritePath);

            GambitBuilder.Create("LuckyPenny_Penny")
                .WithName("Lucky Penny")
                .WithDescription("<color=©>LANDING</color> earns you 1 coin.")
                .WithRarity(Rarity.COMMON)
                .WithFocus(Gambit_Focus.LANDING)
                .WithPrice(4)
                .WithVisual(sprite)
                .WithBaseGambit<LuckyPennyGambit>()
                .ShowLanding()
                .AutoUnlock(true)
                .Register();
        }
    }
}
```

`GambitBuilder` is a fluent API. Every call returns `this`. The order
generally does not matter — only `Create(id)` (first) and `Register()`
(last) are required. The builder stages a registration and the API actually
inserts the gambit into the live `GambitLibrary` once that singleton has
finished initialising. Mods that load before the library is ready get
queued automatically — you do not have to coordinate.

The full set of builder methods is on the [API Reference](API-Reference)
page.

### What `WithBaseGambit<T>()` does

The builder needs a "vanilla template" gambit prefab to clone. By default
it picks the first available one. `.WithBaseGambit<T>()` tells the builder
to swap in your own `BaseGambit` subclass after cloning, replacing the
vanilla logic component while keeping the cloned visuals.

If you don't need any per-frame or per-event logic, omit
`.WithBaseGambit<T>()` and use `.OnTrigger(behaviour => …)` instead — the
builder will use a `SimpleGambit` that invokes your delegate when the
gambit triggers.

---

## 4. Build, install, test

Add `LuckyPenny:LuckyPenny:` to the `SAMPLES=` array in `sample_mods/build.sh`,
then:

```bash
./sample_mods/build.sh --install
```

In-game, open the gambit collection from the home menu — Lucky Penny should
be there as a COMMON gambit at price 4. Buy one, land on a tile, watch your
coin count tick up.

---

## Two patterns worth knowing

### Active gambit with a one-shot effect

Look at `sample_mods/KamikazeGambit/src/GambitKamikaze.cs`. It is a more
involved version of what you just wrote — a gambit that intercepts a
landing event, destroys both pieces, and then carefully restores any state
it had to mutate to make the destruction work cleanly (tile flags, promotion
color, etc.).

The interesting moves there are:

1. Subscribing in `OnEnable`, unsubscribing in `OnDisable` (same as above).
2. Using `StartCoroutine` to defer cleanup work by a frame so the engine's
   own animation pass completes first.
3. Restoring private vanilla state via reflection so vanilla never
   notices we touched it.

### Reading private game state

When the public API of a vanilla class doesn't expose what you need, fall
back to reflection — that is the framework's intended escape hatch. See
[Reflection Cookbook](Reflection-Cookbook) for tested recipes.

---

## Common pitfalls

- **Sprite proportions matter, not the pixel count.** GambitApi rescales every
  custom sprite to vanilla's on-board size (PPU is derived from the cloned
  template's world height), so any resolution renders correctly. What it does
  *not* fix is aspect ratio — a flatter or taller-than-vanilla card will look
  squashed/stretched. Match the aspect of an existing vanilla gambit (the
  KamikazeGambit sample at 21×30 is a working reference). `ModGambitApi.LoadSprite`
  applies point filtering automatically.
- **`Register()` must be last.** It returns the registered `GambitDefinition`
  but its main job is to enqueue the staged def for insertion into the
  library. Calling other builder methods after it has no effect.
- **Localization keys.** The `Name` you pass becomes the gambit's display
  name *and* its localization key. The vanilla loader looks up gambits by
  this key — keep it stable across versions.
- **Game version mismatches.** If a game patch renames or restructures
  vanilla types your gambit references, you will get `MissingMethodException`
  at load time. Keep your reflection access defensive (`?.` chains, null
  checks) so a mismatch becomes a no-op rather than a crash.
