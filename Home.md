# GambonanzaMods Wiki

Everything about modding **Gambonanza** — from installing your first mod with
a button, to shipping your own gambit to every player's mod manager.

Pick the track that matches what you want to do.

---

## 🎮 I just want to play with mods

You need one download and no terminal.

**[Download the Gambonanza Mod Manager](https://bentrd.github.io/GambonanzaMods/)**
(macOS, Windows, Linux). It finds your game, backs it up, patches it, and
installs mods, modpacks and texture packs from the community registry with one
click — then tells you when anything needs updating.

- **[Using the Mod Manager](Using-the-Mod-Manager)** — the seven-minute tour:
  patching, modpacks, texture packs, updates, and how to get back to vanilla.
- **[Console Commands](Console-Commands)** — press <kbd>`</kbd> or
  <kbd>F10</kbd> in-game for the developer console: cheats, run state, mod
  toggles.

Nothing here requires knowing any code.

---

## 🎨 I want to change how the game looks

No code either. The manager's **Texture packs** tab has every sprite the game
ships (all ~200 gambit icons, both piece sets, every boss, the tiles, the title
art) and all 1229 lines of its text in 11 languages. Repaint one, drop it back
in, wear it.

- **[Your First Texture Pack](Your-First-Texture-Pack)** — repaint a gambit
  icon and reword a line, start to finish. ~20 minutes.

---

## 🔧 I want to write a mod

A mod is a plain .NET DLL plus a `mod.json`. No Unity Editor, no Harmony, no
MonoMod.

Read these in order:

1. **[Setting Up](Setting-Up)** — get a patched game, a `refs/` folder and a
   working build loop. ~20 minutes, once.
2. **[How Modding Works](How-Modding-Works)** — the architecture in one
   sitting. Read it once and the rest of the wiki clicks.
3. **[Your First Mod](Your-First-Mod)** — "Hello World" with a settings row, a
   console command and a keybind. ~30 minutes.
4. **[Your First Gambit](Your-First-Gambit)** — a real custom card in the shop,
   via the `GambitApi` library mod. ~45 minutes.
5. **[Your First Strain](Your-First-Strain)** — a run modifier players pick
   before a run, via the `StrainApi` library mod. ~30 minutes.
6. **[Publishing Your Mod](Publishing-Your-Mod)** — get it into everyone's mod
   manager, and keep it updated with nothing but GitHub releases.

## Choose a framework API

[Using the Official APIs](Using-the-Official-APIs) helps you choose an API,
set up compile-time and runtime dependencies, and manage cleanup and Continue.

## 📚 Reference

- **[API Reference](API-Reference)** — every public type in the framework.
- **[Console Commands](Console-Commands)** — the built-in commands, and how to
  register your own.
- **[Reflection Cookbook](Reflection-Cookbook)** — the framework ships no
  Harmony, so this is the toolbox for touching private game state.
- **[Troubleshooting](Troubleshooting)** — symptoms, causes, fixes.

## Where things live

| Thing | Where |
| ----- | ----- |
| Framework + samples source | [bentrd/GambonanzaMods](https://github.com/bentrd/GambonanzaMods) |
| Mod manager download | [bentrd.github.io/GambonanzaMods](https://bentrd.github.io/GambonanzaMods/) |
| The mod registry | [`registry/`](https://github.com/bentrd/GambonanzaMods/tree/main/registry) |
| Browsable game art | [bentrd.github.io/GambonanzaAssets](https://bentrd.github.io/GambonanzaAssets/) |
| Framework changelog | [`CHANGELOG.md`](https://github.com/bentrd/GambonanzaMods/blob/main/CHANGELOG.md) |
| Bugs / questions | [Issues](https://github.com/bentrd/GambonanzaMods/issues) |

## The one-paragraph version

The patcher injects four call sites into vanilla `Assembly-CSharp.dll` and
drops a loader (`Gambonanza.ModHost.dll`) into the game's `Managed/` folder.
On boot the loader walks `Gambonanza/Mods/`, reads each `mod.json`, and calls
`OnLoad` on the class it names. From there your mod is an ordinary .NET object
inside Unity. Everything else — the console, texture packs, modpacks, the
registry, the manager — is built on top of that, not into the game.
