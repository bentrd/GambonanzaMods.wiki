# Example Mods

The fastest way to learn this framework is to read mods that already work. This
page is a guided tour: what each one demonstrates, and what to steal from it.

Two sources:

- **[`sample_mods/`](https://github.com/bentrd/GambonanzaMods/tree/main/sample_mods)**
  in the framework repo — built and installed by `./build.sh`.
- **The registry** — every published mod links to its own public source. A mod
  without public source doesn't get in, which makes the whole registry a
  reading list.

---

## Start with these

| Mod | Read it for |
| --- | --- |
| **Enemy Threat Overlay** (`nikaakaa`) | The smallest complete mod. Keybind from `mod.json`, a runner `MonoBehaviour`, clean enable/disable. |
| **Kamikaze Gambit** (`Ben`) | A full feature gambit: intercept a landing, destroy both pieces, restore every scrap of vanilla state you had to mutate. |
| **Better Collection** (`Ben`) | Pure performance work, plus a console command (`collection outlines <0-4>`) driving a persisted setting. |
| **GambitApi** (`Ben`) | A library mod. Also `CollectionPaginationPatch.cs`, the canonical MonoBehaviour-as-patch reference. |
| **CrumbleApi** (`Ben`) | A second library mod. `CrumbleCore.cs` shows how to hook *before and after* a private game method by re-ordering a multicast delegate, and handles that release themselves when their owner is destroyed. |
| **StrainApi** (`Ben`) | A library mod for strains. `RunTracker.cs` follows the player in and out of runs from nothing but state changes, and is plain C# with real unit tests - the pattern for testing mod logic without the game. |
| **Extra Strains** (`Ben`) | Two strains, one of each style: Taxman is three builder calls and a delegate, Short Fuse a `StrainBehaviour` with per-game state built on CrumbleApi. Registers in `OnEnable`, unregisters in `OnDisable` - hot-toggling for free. |
| **En Passant's Gambit** (`Agent15`) | The best worked example of a non-trivial gambit in the wild. Detailed below. |
| **'Point A' Manager** (`Agent15`) | Shipping reusable game knowledge as a library other mods depend on. |

**[Gambit_PWR_PACK](https://github.com/Agent15/Gambit_PWR_PACK)** by Agent15
(FRO_PWR) is worth cloning on its own — fourteen gambits and a library, all
written to a consistent, readable house style with real comments. If you are
building a gambit, read three of them before you write yours.

---

## The gambit idiom

Every gambit in that pack follows the same shape, and it is the shape you
should copy:

```csharp
public sealed class GambitMyThing : BaseGambit
{
    private void Start()
    {
        // Subscribe to the game's own manager events.
        SelectionManager.Instance.OnMove   += CO_Behave;
        GameManager.Instance.onStateChanged += CO_Cleanup;
    }

    private void OnDestroy()
    {
        // Always the exact mirror image. A gambit the player sold must
        // stop firing.
        SelectionManager.Instance.OnMove   -= CO_Behave;
        GameManager.Instance.onStateChanged -= CO_Cleanup;
    }

    // A tiny wrapper, because the event's signature can't be a coroutine.
    private void CO_Behave(BasePieceBehaviour piece, TileBehaviour tile)
        => StartCoroutine(Behave(piece, tile, 0.1f));

    private IEnumerator Behave(BasePieceBehaviour piece, TileBehaviour tile, float delay)
    {
        yield return new WaitForSeconds(delay);   // let other systems settle
        // …the actual effect
    }

    // Fires when the gambit's ACTIVE effect runs. Usually just the visual.
    public override void Trigger() { VisualEffect(); }
}
```

Four things this buys you:

1. **`Start` / `OnDestroy` symmetry.** Unity calls these when the gambit object
   is created and destroyed, which is exactly the lifetime of "the player owns
   this card". Subscribe in one, unsubscribe in the other, and you can never
   leak a handler into a run where the card was sold.
2. **The `CO_` wrapper.** Game events hand you `(piece, tile)` and expect a
   plain `void`. Wrapping into `StartCoroutine` is how you get to `yield`.
3. **A small delay.** A tenth of a second lets the game's own animation pass
   and any library mod you depend on finish updating before you read state.
   `'Point A' Manager` explicitly documents this: *"If your dependent class
   also triggers on every move, add a slight delay to let this class update
   first. 0.1 secs should be fine."*
4. **Splitting registration from behaviour.** `XGambitBuild.cs` holds the
   `GambitBuilder` call and nothing else; `GambitX.cs` holds the gameplay.
   Every mod in the pack does this, and it makes them all skimmable.

---

## Game events worth knowing

These are the hooks the published gambits actually use. Cross-reference with
whatever you find by dumping a type at runtime (see
[Reflection Cookbook](Reflection-Cookbook#9-diagnosing-whats-actually-there)).

| Event | Fires when |
| ----- | ---------- |
| `SelectionManager.Instance.OnMove` | The player moves a piece. |
| `SelectionManager.Instance.OnCapture` | The player captures. Also **invokable** — see below. |
| `SelectionManager.Instance.OnPawnPromotionAsMoved` | A promotion counts as the player's move. Subscribe alongside `OnMove` or promotions silently skip your effect. |
| `EnemyManager.Instance.OnMove` | The enemy moves a piece. |
| `EnemyManager.Instance.OnCapture` | The enemy captures. |
| `BasePieceBehaviour.OnPieceLanded` | *Any* piece lands (static event). |
| `PieceManager.Instance.OnTrap` | A piece gets trapped. |
| `TileManager.Instance.OnHunterTileUsed` | A hunter tile fires. |
| `TurnManager.Instance.OnPlayerTurn` | The player's turn begins. |
| `GameManager.Instance.onStateChanged` | State transition — `INGAME`, `WIN`, `PAUSE`, `BOARD_PLACEMENT`… Your end-of-game cleanup hook. |
| `ChessDataManager.Instance.OnCoinDecreased` | The player spends money (Bougie's Gambit). |
| `ChessDataManager.Instance.OnBoughtSomething` | A shop purchase. |
| `BuildBalanceManager.Instance.OnUseWeightedRandom` | The game rolls a weighted random (Jumper Cables). |

---

## Case study: En Passant's Gambit

[Source.](https://github.com/Agent15/Gambit_PWR_PACK/tree/main/sample_mods/EnPassantsGambit)
The card: *after every enemy move, a phantom after-image of the piece appears
on the tile it left; move onto that tile and the real piece is captured.*

It is worth reading end to end, because it solves four problems every ambitious
gambit eventually hits.

### 1. State the game doesn't keep

Gambonanza's `BasePieceBehaviour` knows where a piece **is**, not where it came
from. En Passant needs the origin tile, so it doesn't re-derive it — it depends
on `'Point A' Manager`, a library mod whose entire job is tracking that:

```json
"dependencies": ["GambitApi", "PointAMngr"]
```

ModHost topologically sorts by that array, so the library's code is up before
the gambit's. Then it's just `PointAManager.Instance.EnemyPointA`.

The lesson generalises: **if you had to work something out about the game that
others will need, ship it as a library.** Sniper's and Recursion's gambits both
use the same one, via its `GetDelta(pointA, pointB)` helper.

### 2. Spawning real game pieces

The after-image isn't custom art — it's an actual game piece prefab, fetched
from the game's own `Library` singleton and turned into a phantom with the
game's own effects:

```csharp
var afterImage = Instantiate(
    SingletonMonoBehaviour<Library>.Instance.GetPiece(movedPiece.GetPieceType(true), PieceColor.BLACK),
    pointA.PlaceToPutPieces.position, Quaternion.identity, pointA.PlaceToPutPieces);

afterImage.GetComponent<PieceApparitionEffect>().LaunchAnimationAtStart = false;
afterImage.Modifier.TurnToPhantom();
afterImage.GetComponent<PieceVisualEffect>().TurnToPhantom();
```

Borrowing vanilla prefabs and vanilla effects is why it looks like it shipped
with the game. Whenever you want a visual, look for the game's version first.

### 3. Removing a piece cleanly

This is the recipe worth memorising. Destroying a `GameObject` is *not* enough
— several managers keep their own lists, and leaving them stale corrupts the
run in ways that surface three turns later.

```csharp
private void PerformEnPassantKill(BasePieceBehaviour enemy, TileBehaviour tile)
{
    enemy.IsDead = true;

    SingletonMonoBehaviour<PieceManager>.Instance?.UnregisterPiece(enemy);
    SingletonMonoBehaviour<EnemyManager>.Instance?.EnemyPieces.Remove(enemy);

    enemy.VisualEffect?.Disappear(0.25f);
    enemy.enabled = false;
    Object.Destroy(enemy.gameObject, 0.6f);

    SingletonMonoBehaviour<ChessDataManager>.Instance.PiecesCaptured++;
    try { enemy.CaptureEffect(); } catch { }
}
```

Then it **tells the rest of the game it happened**, so effects that key off
captures still fire:

```csharp
SelectionManager.Instance.OnCapture.Invoke(piece, enPassantVoodoo.Piece, tile);
```

Invoking a vanilla event yourself is how a custom effect composes with vanilla
gambits instead of quietly bypassing them.

(That groundwork came from Kamikaze Gambit, and En Passant credits it in a
comment. Reading each other's mods is the norm here.)

### 4. The edge cases

Most of the file, honestly, and that's the honest lesson:

- If the player's turn is skipped, an old after-image must be cleared before a
  new one is made.
- Elite and stasis enemies are exempt (`IsBoss`, `IsClock`).
- If the target piece was already destroyed by something else, check the tile
  still holds a piece before capturing.
- If the game **ends** on the enemy's turn — a crumble-tile win — an
  after-image is left on the board, so `onStateChanged == WIN` triggers a
  cleanup pass.
- If the gambit is acquired **mid-game**, the library's tracker is stale, so it
  calls `PointAManager.Instance.InstantFill()` on `Start`.

Assume your gambit will be bought mid-run, sold mid-run, and be on the board
when the game ends. Those three are where the bugs are.

---

## More patterns from the pack

| Mod | Technique |
| --- | --- |
| **Junk's Gambit** | Card text is picked at random from a list of vanilla-styled descriptions — a tour of the game's card-text markup in one file. |
| **Recursion's / Sniper's** | Both use `PointAManager.GetDelta` to reason about direction and distance of the last move. |
| **Domino Effect's / Fishing Net's** | React to trap events (`PieceManager.OnTrap`) rather than moves, and cascade to adjacent tiles. |
| **Lobbyist's** | Hooks a *sell*, then does an unconditional capture — the same clean-removal recipe as above. |
| **Jumper Cables** | Reads and re-fires *other* gambits, including checking whether the player even owns another one. |
| **Matryoshka's / Crybaby's** | React to your own pieces being captured or threatened. |
| **Grandma's Cookies / Bougie's** | Economy hooks: `OnBoughtSomething`, `OnCoinDecreased`. |
| **Schrödinger's** | Mutates a piece's modifier state (phantom → default) in response to threat. |

---

## How to read a mod you've installed

Every registry listing links to its source repo, and the manager's mod page has
the link too. There is no obfuscated mod in the registry — public source is a
condition of being listed.

```bash
git clone --depth 1 https://github.com/Agent15/Gambit_PWR_PACK.git
```

Then drop the folder you care about into your own `sample_mods/` and
`./sample_mods/build.sh --install`. It builds like any other sample.

---

Next: [Your First Gambit](Your-First-Gambit) if you haven't written one yet, or
[Publishing Your Mod](Publishing-Your-Mod) when yours is ready.
