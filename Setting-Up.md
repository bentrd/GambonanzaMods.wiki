# Setting Up

Everything you need before writing a line of mod code. Twenty minutes, once.

---

## What you need

| | |
| --- | --- |
| **Gambonanza on Steam** | The framework reads the game's own DLLs to build against. |
| **.NET SDK 8.0 or newer** | [dotnet.microsoft.com/download](https://dotnet.microsoft.com/download). `dotnet --version` should print something ≥ 8. |
| **bash** | Built in on macOS/Linux. On Windows: Git Bash or WSL. |
| **An editor** | VS Code + C# Dev Kit, Rider, or Visual Studio. All fine. |

What you **don't** need: Unity Editor, Harmony, MonoMod, or any knowledge of
IL. Mods are ordinary .NET class libraries.

---

## Step 1 — patch the game

Two ways, and they coexist fine.

### The manager (recommended, even for developers)

Download the [Gambonanza Mod Manager](https://bentrd.github.io/GambonanzaMods/),
press **Patch my game**, done. It backs up `Assembly-CSharp.dll` first, and
Settings → **Restore original game files** puts it back byte for byte.

You want it anyway: it is how your future players will install your mod, it
gives you modpacks to isolate your test builds, and it is the fastest way to
check that a release you cut actually installs.

### The script

```bash
git clone https://github.com/bentrd/GambonanzaMods.git
cd GambonanzaMods
./build.sh
```

This auto-detects the install, patches it, builds the framework, and installs
every sample mod. If auto-detection fails:

```bash
./build.sh "/path/to/Gambonanza"
```

Framework only, no samples:

```bash
./build.sh --skip-samples
```

The patcher is **idempotent** — it always re-derives the patched DLL from the
`.orig` backup, so re-running it never compounds. Run it as often as you like.

---

## Step 2 — clone the repo (even if the manager patched for you)

You need the repo to compile against: it holds the SDK sources and the
`refs/` folder.

```bash
git clone https://github.com/bentrd/GambonanzaMods.git
cd GambonanzaMods
./build.sh --skip-samples
```

That run does three things that matter to you:

1. **Hydrates `refs/`** with Unity's and the game's own DLLs, copied out of
   *your* install. They are copyrighted, so they are never committed — this is
   why the first build must happen on a machine with the game on it.
2. **Builds the framework** (`ModSdk`, `ModHost`, `GameUI`, `Patcher`).
3. **Patches and installs**, harmlessly re-doing what the manager already did.

> If the manager later offers to reinstall or repair the framework, accepting
> replaces your locally built DLLs with the released ones. Re-run `./build.sh`
> to get back to your build. Nothing breaks either way.

---

## Step 3 — make a Dev modpack

Skip this and your half-finished mods sit in the same folder as the mods you
actually play with, and every `--install` reshuffles your real setup.

In the manager: **My modpacks → new modpack → "Dev" → switch to it.**

Because the active modpack's mods *are* the game's `Mods/` folder,
`sample_mods/build.sh --install` now writes into Dev and nothing else. Switch
back to your normal modpack when you want to play, and your test builds are
parked out of the way — still there, not loaded.

Hand-installed mods appear in the manager as *installed by hand*, not from the
registry. That's expected, and it's how you sanity-check that your mod's
`mod.json` reads the way you meant it to.

---

## Step 4 — know where the log is

You will read this file more than any other.

| OS | Player log |
| --- | --- |
| macOS | `~/Library/Logs/Blukulele/Gambonanza/Player.log` |
| Linux | `~/.config/unity3d/Blukulele/Gambonanza/Player.log` |
| Windows | `%USERPROFILE%\AppData\LocalLow\Blukulele\Gambonanza\Player.log` |

Keep it tailing in a second terminal while you work:

```bash
tail -f ~/Library/Logs/Blukulele/Gambonanza/Player.log | grep -E "ModHost|MyMod"
```

Search for `[ModHost]` for the loader, `[YourModId]` for your own lines.

---

## The dev loop

```bash
./sample_mods/build.sh --install   # build + copy into the active modpack
# restart the game, check the log / the console
```

Roughly ten seconds per iteration. `--install` wipes the target mod folder
first, so stale DLLs never linger.

In-game, press <kbd>`</kbd> or <kbd>F10</kbd> for the console:

```
mods            list what loaded, and what didn't
mods rescan     pick up a mod you just dropped in, without restarting
mods folder     open the Mods folder
```

`mods rescan` will not reload a DLL that is already loaded — .NET can't unload
assemblies — so a code change still needs a restart. It is for picking up a
*new* mod folder.

---

## Where everything lives

```
Gambonanza/
├── Gambonanza.app/Contents/Resources/Data/Managed/   ← macOS
│   (Gambonanza_Data/Managed/ on Windows and Linux)
│   ├── Assembly-CSharp.dll          patched: calls into ModHost
│   ├── Assembly-CSharp.dll.orig     untouched vanilla backup
│   ├── Gambonanza.ModSdk.dll        the public API you compile against
│   ├── Gambonanza.ModHost.dll       the loader + console
│   └── Gambonanza.GameUI.dll        Pixel.* UI helpers
└── Mods/                            ← the ACTIVE modpack's mods
    ├── GambitApi/
    │   ├── mod.json
    │   └── Gambonanza.GambitApi.dll
    └── YourMod/
        ├── mod.json
        └── YourMod.dll
```

And in your checkout:

```
GambonanzaMods/
├── src/ModSdk/      IMod, IModContext, IModLifecycle, IConsoleApi
├── src/ModHost/     the loader, the console, texture pack application
├── src/GameUI/      Pixel.* — buttons, checkboxes, modals, settings rows
├── src/Patcher/     the Cecil patcher (four call sites)
├── sample_mods/     working mods that double as documentation
├── refs/            hydrated from YOUR install — never committed
├── Mods/            staged drop-in folders built from sample_mods/
├── registry/        the mod registry (JSON pointers, not binaries)
└── docs/            UI_API.md, MOD_PUBLISHING.md, TEXTURE_PACKS.md, …
```

---

## Verify it worked

Launch the game and search the log for:

```
[ModHost] online. mods directory = …/Mods
[ModHost] loaded N mod(s).
```

If you see those two lines, you are ready for
**[Your First Mod](Your-First-Mod)**.

If you don't, [Troubleshooting](Troubleshooting) starts with exactly that
symptom.
