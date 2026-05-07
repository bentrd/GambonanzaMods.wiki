# Troubleshooting

When something goes wrong, the **Player log** is your first stop:

| OS      | Path                                                                  |
| ------- | --------------------------------------------------------------------- |
| macOS   | `~/Library/Logs/Blukulele/Gambonanza/Player.log`                      |
| Linux   | `~/.config/unity3d/Blukulele/Gambonanza/Player.log`                   |
| Windows | `%USERPROFILE%\AppData\LocalLow\Blukulele\Gambonanza\Player.log`      |

Search for `[ModHost]` to see the loader's output, or `[<YourModId>]` to
find your mod's logs.

---

## The game launches but the loader doesn't print anything

Check that the framework patch is in place:

```bash
ls -la "<game>/Managed/Assembly-CSharp.dll" "<game>/Managed/Assembly-CSharp.dll.orig"
```

Both should exist, with `.dll` *smaller* than `.dll.orig` (a few hundred
bytes smaller — Cecil tends to compact slightly when re-emitting).

If `.orig` is missing, the patcher hasn't run. Run `./build.sh` from the
repo. If `.dll` and `.orig` are byte-identical, Steam likely re-verified
and replaced the patched one — re-run `./build.sh`.

---

## "TypeLoadException: Entry type 'X.Y.Z' not found"

The `entry` field in your `mod.json` doesn't match the actual fully
qualified class name in your DLL. Causes:

- Namespace and class name differ.
- A typo in `mod.json`.
- The DLL hasn't been rebuilt after a rename.

Fix: open the DLL in `ilspycmd` (or trust your source) and confirm the
exact namespace+class. Update `mod.json` to match. Re-install with
`sample_mods/build.sh --install` so the freshly-built DLL replaces the
stale one.

---

## "GambitLibrary not initialized yet" / your gambit never appears

`GambitApi` waits for the vanilla `GambitLibrary` singleton to fully
initialise before flushing its queue. If the wait times out (10 s), the
log will say so. Causes:

- The game shipped a major patch that renamed `GambitLibrary` or
  `m_FocusMap`. Update the wait condition in
  `sample_mods/GambitApi/src/GambitApiMod.cs`.
- You called `GambitBuilder.Build()` instead of `.Register()`. Build only
  returns the def; Register is what enqueues it.
- Your gambit threw during `OnLoad`, so it never reached `.Register()`.
  Search the log for the exception.

---

## Mod shows up in the in-game MODS panel but does nothing

Likely your `OnLoad` returned without spawning anything. Add a
`ctx.LogLine("OnLoad fired.");` at the very top, rebuild, and confirm it
shows in the log. From there, walk the function looking for the line that
silently fails.

If you implement `IModLifecycle`, also confirm `OnEnable` fires —
`IModLifecycle.OnEnable` runs *after* `OnLoad`, and only if the mod's
toggle is on.

---

## "FileNotFoundException: Could not load file or assembly 'Gambonanza.GameUI'" etc.

Your mod's csproj is set to copy the framework DLLs into your build
output, and the runtime is then trying to load both copies. Symptom:
type-identity errors, `Could not load file`, or `Object of type 'X' cannot
be cast to type 'X'` (same name, different identities).

Fix: in your csproj, add `<Private>false</Private>` to every reference to
`Gambonanza.ModSdk`, `Gambonanza.ModHost`, `Gambonanza.GameUI`, the Unity
DLLs, and `Assembly-CSharp` / `Assembly-CSharp-firstpass`:

```xml
<ProjectReference Include="..\..\src\ModSdk\ModSdk.csproj">
    <Private>false</Private>
</ProjectReference>
<Reference Include="UnityEngine.CoreModule">
    <HintPath>..\..\refs\UnityEngine.CoreModule.dll</HintPath>
    <Private>false</Private>
</Reference>
```

The `sample_mods/*/<*>.csproj` files all do this — copy that pattern.

---

## Build fails: "Could not locate the assembly 'UnityEngine.X'"

`refs/` is missing a Unity module DLL your mod needs. Re-run
`./build.sh` from the repo top — it auto-syncs `refs/` from the live game
on every run. If the failing DLL really doesn't exist in the game's
`Managed/`, you're referencing something Gambonanza doesn't ship; pick a
different API.

---

## Patcher fails with "Could not find Blukulele.Core.GameManager.Start"

The vanilla type or method was renamed in a game patch. The patcher needs
updating to match. The three call sites are listed in
`src/Patcher/Program.cs`; adjust the type/method names there. Often a game
patch only renames one of them — start there.

---

## My mod crashes with `NullReferenceException` from `OnLoad`

Most common cause: touching a singleton before it exists. Replace direct
access:

```csharp
var bm = SingletonMonoBehaviour<BoardManager>.Instance;  // NRE if not up
```

…with a guarded version:

```csharp
if (!SingletonMonoBehaviour<BoardManager>.IsCreated()) return;
var bm = SingletonMonoBehaviour<BoardManager>.Instance;
```

…or wait for it in a coroutine:

```csharp
while (!SingletonMonoBehaviour<BoardManager>.IsCreated()) yield return null;
var bm = SingletonMonoBehaviour<BoardManager>.Instance;
```

Rule of thumb: anything beyond `Application.dataPath` and `Debug.Log` is
likely too early to use from `OnLoad`. Defer.

---

## Custom sprite is blurry / rotated / offset

Either:

- The PNG aspect ratio is far from a vanilla card's. The API rescales by world
  height (so any pixel size renders at the right on-board size), but a wildly
  different aspect ratio will look squashed or stretched. The kamikaze sample
  (`21×30`) is a known-good reference; aim within ~10% of that aspect.
- You created the `Sprite` with `FilterMode.Bilinear` instead of `Point`.
- The pivot isn't `(0.5, 0.5)`.

Use `Gambonanza.GambitApi.ModGambitApi.LoadSprite(path)` — it sets all of
this correctly. If you need to roll your own, mirror what `LoadSprite`
does:

```csharp
var tex = new Texture2D(2, 2, TextureFormat.RGBA32, false);
tex.LoadImage(File.ReadAllBytes(path));
tex.filterMode = FilterMode.Point;
var sprite = Sprite.Create(
    tex,
    new Rect(0, 0, tex.width, tex.height),
    new Vector2(0.5f, 0.5f),
    100f);
```

---

## Steam keeps reverting my patched `Assembly-CSharp.dll`

Steam may "verify integrity" automatically after a game update or if you
right-clicked the game and asked it to. The fix is just re-running the
patcher:

```bash
cd /path/to/GambonanzaMods
./build.sh
```

The patcher always re-derives the patched DLL from the `.orig` backup, so
this is safe and idempotent.

---

## Anything I missed?

Open an issue on the
[GitHub repo](https://github.com/bentrd/GambonanzaMods/issues) — include
the relevant slice of `Player.log` (search for `[ModHost]` and your mod
ID), and the `mod.json` of the mod that's misbehaving.
