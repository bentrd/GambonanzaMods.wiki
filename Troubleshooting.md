# Troubleshooting

Two places to look, in this order:

**1. The in-game console** — <kbd>`</kbd> or <kbd>F10</kbd>. `mods` lists what
loaded. It is created before any mod loads, so it works even when everything
else failed.

**2. The Player log:**

| OS | Path |
| --- | --- |
| macOS | `~/Library/Logs/Blukulele/Gambonanza/Player.log` |
| Linux | `~/.config/unity3d/Blukulele/Gambonanza/Player.log` |
| Windows | `%USERPROFILE%\AppData\LocalLow\Blukulele\Gambonanza\Player.log` |

Search `[ModHost]` for the loader, `[<YourModId>]` for your own lines.

If you use the mod manager, its own log is at **Settings → Open log file**, and
the **Set up** tab has an activity feed.

---

## Nothing mod-related happens at all

Check the patch is in place:

```bash
ls -la "<game>/…/Managed/Assembly-CSharp.dll" "<game>/…/Managed/Assembly-CSharp.dll.orig"
```

Both should exist, with the `.dll` slightly *smaller* than the `.orig` (Cecil
compacts a little on re-emit).

- **`.orig` missing** → the patcher never ran. Patch from the manager, or run
  `./build.sh`.
- **`.dll` and `.orig` byte-identical** → Steam re-verified and replaced the
  patched one. Re-patch. This happens after game updates and after you ask
  Steam to verify integrity; the manager notices and offers to fix it.

## "I installed the mod and nothing happened"

The most common cause since modpacks landed: **you installed it into a modpack
you aren't playing.** The active modpack's mods *are* the game's `Mods/`
folder; inactive ones are parked elsewhere.

Check **My modpacks** for which one is active, or type `mods folder` in the
console to open the directory the game is actually reading.

## The mod is in `Mods/` but not in `mods`

In order of likelihood:

1. **`"enabled": false`** in `mod.json` — a disabled mod's DLL is never loaded.
   `mods enable <id>` loads it on the spot.
2. **`entry` doesn't match your class.** See the next section.
3. **A dependency is missing.** The log warns and loads your mod last; if your
   `OnLoad` then throws on the missing API, it never registers.
4. **`mod.json` didn't parse.** It's read by Unity's `JsonUtility`, which is
   flat-only — no nested objects, no arrays of arrays. A trailing comma is
   enough to kill it. The log says which mod and why.

## "TypeLoadException: Entry type 'X.Y.Z' not found"

`entry` in `mod.json` doesn't match the fully qualified class name in your DLL.
Namespace changed, typo, or the DLL wasn't rebuilt after a rename.

Fix `mod.json` to match the source exactly, then re-install with
`./sample_mods/build.sh --install` so the fresh DLL replaces the stale one.

## "FileNotFoundException: Could not load file or assembly 'Gambonanza.GameUI'"

…or `Object of type 'X' cannot be cast to type 'X'`, or any other error that
reads like nonsense.

Your csproj is copying the framework DLLs into your output, and the runtime is
loading two copies with different type identities. Add `<Private>false</Private>`
to **every** reference to `Gambonanza.*`, the Unity DLLs, and
`Assembly-CSharp` / `Assembly-CSharp-firstpass`:

```xml
<ProjectReference Include="..\..\src\ModSdk\ModSdk.csproj">
    <Private>false</Private>
</ProjectReference>
<Reference Include="UnityEngine.CoreModule">
    <HintPath>..\..\refs\UnityEngine.CoreModule.dll</HintPath>
    <Private>false</Private>
</Reference>
```

Every `sample_mods/*/*.csproj` does this — copy the pattern.

## Build fails: "Could not locate the assembly 'UnityEngine.X'"

`refs/` is missing a Unity module. Re-run `./build.sh` from the repo top — it
re-syncs `refs/` from your live game on every run. If the DLL genuinely isn't
in the game's `Managed/`, you're referencing something Gambonanza doesn't ship.

## My gambit never appears

Three usual causes:

1. **You called `Build()` instead of `Register()`.** `Build` only returns the
   definition; `Register` enqueues it.
2. **Bad rarity or focus.** Only `COMMON`/`RARE`/`EPIC`/`LEGENDARY` and the
   twenty supported focuses work. GambitApi corrects them and logs it — check
   the log for that line, because a corrected card may not be the card you
   designed.
3. **Your `OnLoad` threw before reaching `Register()`.** Search the log for the
   exception.

Confirm with `list gambits <something>` in the console, then
`give gambit <id>` to test without shopping.

If the log says GambitApi timed out waiting for `GambitLibrary`, a game patch
likely renamed the type or `m_FocusMap`; the wait condition lives in
`sample_mods/GambitApi/src/GambitApiMod.cs`.

## My gambit fires when it shouldn't (or stops firing)

Almost always subscription lifetime. Subscribe in `Start`/`OnEnable`,
unsubscribe in `OnDestroy`/`OnDisable`, exactly mirrored. A gambit the player
**sold** must stop firing, and one bought **mid-run** must start correctly.

If you depend on a library mod that also reacts to the same event, add a small
coroutine delay (0.1 s) so it has updated before you read it. See
[Example Mods](Example-Mods#the-gambit-idiom).

## My strain does nothing

Work down `strain` in the console - it shows what is picked and what is on the
run in progress:

1. **Not in `strain list`?** It never registered: an id with capitals or
   spaces is rejected (lowercase letters, digits, `-` and `_` only), and so is
   a second strain with an id another mod already took. The log says which.
2. **`[picked]` but not `[on this run]`?** Working as intended: picks apply
   from your *next* run, and the run in progress keeps the strains it started
   with. `strain apply <id>` puts it on the current run to test.
3. **On the run, but a hook never fires?** The "started" hooks fire only when
   something actually starts - a continued run gets no `OnRunStarted`, and a
   run continued mid-game gets no `OnGameStarted` for that game. Do live setup
   in `Awake`/`Start`, which run either way.
4. **`this run: not following the game yet`** for more than a moment after
   boot means StrainApi could not find the game's `GameManager`; a game update
   is the usual suspect.

## `NullReferenceException` from `OnLoad`

You touched a singleton before it existed. `OnLoad` runs before any gameplay
scene loads.

```csharp
if (!SingletonMonoBehaviour<BoardManager>.IsCreated()) return;
var bm = SingletonMonoBehaviour<BoardManager>.Instance;
```

…or wait for it:

```csharp
while (!SingletonMonoBehaviour<BoardManager>.IsCreated()) yield return null;
```

Rule of thumb: anything beyond `Application.dataPath`, `Debug.Log` and
`ctx.Console` is too early to use from `OnLoad`. Defer.

Note that `IsCreated()` can return true *before* `Initialize()` has run —
`GambitApi/src/GambitApiMod.cs` polls a private field for exactly this reason.

## My settings row appears twice (three times, four times…)

`OnSettingsOpened` fires on **every** open. Make the handler idempotent — check
for your `injectedName` before adding the row.

## Custom sprite is blurry, squashed, or the wrong size

- **Aspect ratio.** The API rescales by world height, so any pixel count is
  fine, but a flatter or taller-than-vanilla card looks stretched. Aim within
  ~10% of the Kamikaze sample's 21×30.
- **Too big on the board?** `.WithVisualScale(0.9f)`.
- **Blurry?** You created the `Sprite` with `FilterMode.Bilinear`, or the pivot
  isn't `(0.5, 0.5)`. Use `ModGambitApi.LoadSprite`, which sets both.

## My texture pack override didn't apply

Check `texturepack list` in the console. Then:

- Another worn pack sits **higher** and overrides the same sprite — the higher
  one wins.
- The replacement PNG isn't the original's exact pixel size.
- Alpha was flattened on export (white box).
- You edited a language the game isn't currently running in.

`texturepack reapply` re-applies without restarting.

## My achievements / stats stopped moving

Working as designed: achievements pause whenever at least one mod is enabled.
`achievements on` lifts it for the session, `achievements` shows the state.
See [Console Commands](Console-Commands#achievements).

## Steam keeps reverting my patched DLL

Steam re-verifies after updates, or when you ask it to. Re-patch — from the
manager, or:

```bash
cd /path/to/GambonanzaMods && ./build.sh
```

The patcher always re-derives from the `.orig` backup, so this is safe and
idempotent. To go back to vanilla for good: Settings → **Restore original game
files**.

## Patcher fails: "Could not find Blukulele.Core.GameManager.Start"

A game patch renamed a vanilla type or method. The four call sites are in
`src/Patcher/Program.cs`; adjust the names there. Usually only one of them
moved.

[`GAME_BUILD`](https://github.com/bentrd/GambonanzaMods/blob/main/GAME_BUILD)
records the build the checkout was verified against, and `./build.sh` hashes
your installed assembly on every run and warns when yours differs.

## Something else

Open an [issue](https://github.com/bentrd/GambonanzaMods/issues). Include the
relevant slice of `Player.log` (search `[ModHost]` and your mod id), the
`mod.json` of the mod misbehaving, and your OS.
