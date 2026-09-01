# Your First Gambit

A **gambit** is a card the player buys in the shop and slots into one of five
gambit slots during a run. Vanilla gambits live in `GambitLibrary` as prefabs
the game instantiates on purchase.

Custom gambits go in through the **GambitApi** library mod, which gives you a
fluent `GambitBuilder`. By the end of this page you will have a working gambit
named **Lucky Penny** that pays you a coin every time one of your pieces lands.

Gambits are far and away the most popular kind of Gambonanza mod — most of the
registry is gambits, and once you have this loop working you can turn an idea
into a playable card in an evening.

Prerequisite: [Your First Mod](Your-First-Mod).

---

## 1. Project setup

Create `sample_mods/LuckyPenny/`, same shape as before. The csproj needs a
reference to `GambitApi` and to `Assembly-CSharp` (the game's own code):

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

`mod.json` — note the **dependency**, which makes ModHost load GambitApi
first:

```json
{
    "id":           "LuckyPenny",
    "name":         "Lucky Penny",
    "version":      "1.0.0",
    "author":       "you",
    "entry":        "LuckyPenny.LuckyPennyMod",
    "enabled":      true,
    "gameVersion":  ">=1.0",
    "dependencies": ["GambitApi"],
    "description":  "Earn 1 coin every time your piece lands."
}
```

---

## 2. Write the gambit behaviour

Every gambit needs a `MonoBehaviour` that runs while it is equipped. Extend
`BaseGambit` from the game.

`LuckyPennyGambit.cs`:

```csharp
using Blukulele.CHE;
using UnityEngine;

namespace LuckyPenny
{
    /// <summary>
    /// Runtime behaviour for Lucky Penny. Subscribes to landing events while
    /// the gambit is in a slot; pays 1 coin when a player piece lands.
    /// </summary>
    public class LuckyPennyGambit : BaseGambit
    {
        private void OnEnable()
        {
            // Static event: fires whenever ANY piece lands.
            BasePieceBehaviour.OnPieceLanded += HandlePieceLanded;
        }

        private void OnDisable()
        {
            BasePieceBehaviour.OnPieceLanded -= HandlePieceLanded;
        }

        private void HandlePieceLanded(BasePieceBehaviour piece, TileBehaviour tile)
        {
            if (piece == null || piece.PieceColor != PieceColor.WHITE) return;

            var cash = SingletonMonoBehaviour<CashManager>.IsCreated()
                ? SingletonMonoBehaviour<CashManager>.Instance
                : null;
            if (cash != null) cash.AddCash(1);
        }

        // Called when the gambit's ACTIVE effect fires. Lucky Penny is
        // passive — leave it empty.
        public override void Trigger() { }
    }
}
```

Two patterns to internalise:

- **Subscribe in `OnEnable`, unsubscribe in `OnDisable`.** Unity calls these
  whenever the gambit GameObject activates or is destroyed, so you never leak
  a subscription into a run where the player sold the card.
- **Guard singletons.** `CashManager` doesn't exist on the title screen.
  `IsCreated()` keeps the gambit safe in every context.

---

## 3. Register it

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

            // Optional art from <ModDirectory>/penny.png. Any pixel size works —
            // GambitApi rescales to the vanilla on-board size. Missing file
            // returns null and the builder falls back to a placeholder, which is
            // fine while you're still working on the mechanic.
            Sprite sprite = ModGambitApi.LoadSprite(
                Path.Combine(ctx.ModDirectory, "penny.png"));

            GambitBuilder.Create("LuckyPenny_Penny")
                .WithName("Lucky Penny")
                .WithDescription("<color=©>LANDING</color> earns you 1 coin.")
                .WithRarity(Rarity.COMMON)
                .WithFocus(Gambit_Focus.LANDING, Gambit_Focus.MONEY)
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

`GambitBuilder` is fluent — every call returns `this`. Only `Create(id)`
(first) and `Register()` (last) are required, and the order of the rest doesn't
matter. The builder **stages** the registration; the API inserts it into the
live `GambitLibrary` once that singleton has finished initialising, so mods
that load early are queued automatically. You never coordinate timing.

Loose files next to your `.csproj` (like `penny.png`) are copied into the
staged mod folder by the build script automatically.

### Valid rarities and focuses

**Rarity: `COMMON`, `RARE`, `EPIC`, `LEGENDARY`.** Those are the only four the
vanilla shop handles. `STRAIN` is rejected — GambitApi logs it and falls back
to `COMMON` rather than letting one bad card throw for the whole library.

**Focus** (`Gambit_Focus`): `PAWN`, `ROOK`, `KNIGHT`, `BISHOP`, `QUEEN`,
`KING`, `MONEY`, `UTILITY`, `PROMOTION`, `WAIT`, `GOLDEN`, `BLESS`,
`PROTECTIVE`, `TRAP`, `PHANTOM`, `LANDING`, `SACRIFICE`, `PIECE_SELLER`,
`GAMBIT_SELLER`, `CRUMBLE`. Anything else falls back to `UTILITY`.

> This validation exists because of a real bug: a gambit asking for a category
> the game didn't recognise used to half-add itself to the library — an
> unlockable-but-unobtainable "Locked" card, a collection count off by one,
> **and every gambit mod that loaded after it silently stopped working.**
> GambitApi now corrects the category, and takes the gambit back out cleanly if
> the game still refuses it.

### Writing card text

`WithDescription` takes the game's own TextMeshPro markup verbatim, and using
it is the difference between a card that looks native and one that looks
bolted on. The vocabulary, as used by vanilla cards:

**Piece and tile icons** — `<sprite=N>`:

| N | Icon | N | Icon |
| - | ---- | - | ---- |
| 0 | blessed tile | 7 | knight |
| 1 | golden tile | 8 | bishop |
| 2 | protective tile | 9 | king |
| 3 | trap tile | 10 | queen |
| 5 | pawn | 11 | threatened |
| 6 | rook | 12 | phantom tile |

**Colours** — `<color=X>…</color>`, where X is a single character keyed to a
game concept, not a hex code:

| Key | Concept | Key | Concept |
| --- | ------- | --- | ------- |
| `&` | pawn | `ƒ` | blessed |
| `°` | rook | `æ` | protected |
| `\|` | knight | `∞` | golden |
| `∏` | bishop | `ß` | phantom |
| `£` | king | `◊` | trap |
| `^` | queen | `©` | landing |
| `Ø` | chance / danger | `µ` | waiting |

**Effects**: `<br>` line break, `<i>` italic, `<wave>` for threatened text,
`<shake>` for crumble, `<rainb l=0.5>` for promotion-style rainbow.

```csharp
.WithDescription("<color=©>LANDING</color> a <sprite=5> <color=&>PAWN</color> earns you 1 coin.")
```

The exhaustive tour is
[Junk's Gambit](https://github.com/Agent15/Gambit_PWR_PACK/tree/main/sample_mods/JunksGambit),
whose whole joke is re-rolling its card text through two dozen vanilla-styled
descriptions — copy the phrasing from whichever one is closest to yours.

If you publish your mod, put this same string in the `gambits` array of your
registry entry, markup and all: the manager renders it exactly as the game
does.

### UI explanation flags — the `Show*` calls

The `.ShowLanding()` in the example is why Lucky Penny's card gets vanilla's
little LANDING explainer box ("Placing a piece from stock to board during a
game.") next to its description wherever the card is inspected — shop,
collection, and mid-run. Each keyword mechanic in the game has a box like
that, and the builder has fourteen flags for them, all off by default:

| Flag | Explainer it adds |
| ---- | ----------------- |
| `.ShowGolden()` / `.ShowGoldenTile()` | GOLDEN PIECE / GOLDEN TILE |
| `.ShowBless()` / `.ShowBlessedTile()` | BLESSED PIECE / BLESS TILE |
| `.ShowProtect()` / `.ShowProtectedTile()` | PROTECTED PIECE / PROTECT TILE |
| `.ShowTrap()` / `.ShowTrapTile()` | TRAPPED PIECE / TRAP TILE |
| `.ShowPhantom()` / `.ShowPhantomTile()` | PHANTOM PIECE / PHANTOM TILE |
| `.ShowLanding()` | LANDING |
| `.ShowWait()` | WAIT |
| `.ShowPromotion()` | PROMOTION |
| `.ShowConsideredAs()` | COUNTED AS |

The rule: **turn on the flag for every keyword your description uses**, and
no others. The piece flags explain a piece state; the `*Tile` flags explain
the tile that applies that state. The boxes are display-only and come
pre-translated into the game's eleven languages — one more reason to build on
vanilla vocabulary instead of inventing your own terms.

Vanilla's exact wording for every box, plus which `<color>`/`<sprite>` markup
pairs with which flag, is tabled in the
[API Reference](API-Reference#ui-explanation-flags).

### `WithBaseGambit<T>()` vs `OnTrigger()`

The builder clones a vanilla gambit prefab as a template.
`.WithBaseGambit<T>()` swaps your `BaseGambit` subclass in afterwards, keeping
the cloned visuals and replacing the logic.

If your gambit has no per-frame or per-event logic — it just does something
when triggered — skip it and use `.OnTrigger(behaviour => …)` instead. The
builder wires up a `SimpleGambit` that invokes your delegate.

---

## 4. Build, install, test

```bash
./sample_mods/build.sh --install
```

The script discovers your folder automatically — there is no list to edit.

In game, don't grind to the shop. Open the console (<kbd>`</kbd> /
<kbd>F10</kbd>) and:

```
list gambits penny        confirm it registered, and get its id
give gambit LuckyPenny_Penny
run                       check state after
```

Then land a piece and watch your coins tick up. Also check the collection
screen from the home menu — Lucky Penny should be there as a COMMON at price 4.

If it never shows up, [Troubleshooting](Troubleshooting) has the three usual
causes.

---

## 5. Make the art look right

- **Aspect ratio matters, pixel count doesn't.** GambitApi rescales every
  custom sprite by world height, so any resolution renders at the correct
  on-board size. What it can't fix is a flatter or taller-than-vanilla card,
  which will look squashed or stretched. The KamikazeGambit sample ships
  **21×30** — a known-good reference. Stay within ~10% of that aspect.
- **Use `ModGambitApi.LoadSprite`.** It sets point filtering and the right
  pivot; rolling your own is where blurry cards come from.
- **`.WithVisualScale(0.9f)`** if your art reads slightly large on the board —
  usually because it's cropped more tightly than vanilla. Collection art is
  unaffected.

---

## 6. Publish it

Two extras matter for gambit mods specifically:

- **Fill in the `gambits` array in your registry entry.** The manager then
  renders your gambit as a proper in-game-style card — name, description with
  its markup, rarity colour, price, sprite — on your mod's page. It is the
  difference between a listing people install and one they scroll past. Mirror
  exactly what you passed to `GambitBuilder`.
- **Depend on `gambit-api`** in the entry, so the manager installs it first.

Everything else: [Publishing Your Mod](Publishing-Your-Mod).

---

## Patterns worth stealing

A guided tour of real, published gambits — including a full case study of
En Passant's Gambit — is on [Example Mods](Example-Mods). Read two or three
before writing anything ambitious.

### An active gambit with a one-shot effect

`sample_mods/KamikazeGambit/src/GambitKamikaze.cs` — intercepts a landing,
destroys both pieces, then carefully restores every piece of vanilla state it
had to mutate (tile flags, promotion colour). The interesting moves:

1. Subscribe in `OnEnable`, unsubscribe in `OnDisable`.
2. `StartCoroutine` to defer cleanup by a frame so the engine's animation pass
   finishes first.
3. Restore private vanilla state via reflection so vanilla never notices.

### Sharing hard-won reflection

`'Point A' Manager` in the registry is a library mod that remembers which tile
each piece moved from, because several gambits needed it and none of them
should re-derive it. If your gambit needs a piece of game state that others
will want too, consider shipping it as a library and depending on it.

### Reading private game state

When the public API doesn't expose what you need, reflection is the intended
escape hatch. Tested recipes: [Reflection Cookbook](Reflection-Cookbook).

---

## Common pitfalls

- **`Register()` must be last.** `Build()` only returns the definition;
  `Register()` is what enqueues it for insertion.
- **Ids are forever.** `Create(id)` is what save data and `give gambit` use.
  Changing it after release orphans players' unlocks.
- **The `Name` you pass is also the localization key.** Vanilla looks gambits
  up by it — keep it stable across versions.
- **Game updates.** If a patch renames a vanilla type your gambit references,
  you get a `MissingMethodException` at load. Keep reflection defensive (`?.`
  chains, null checks) so a mismatch becomes a no-op rather than a crash.
- **Don't leave gambits in the save.** GambitApi sweeps orphaned gambit ids out
  of save data on startup, which is why uninstalling a gambit mod no longer
  leaves a "201/200" collection behind. You get this for free — just don't
  write your own save entries.
