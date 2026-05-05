# GambonanzaMods Wiki

Welcome. This wiki teaches you how to mod **Gambonanza**.

If you have not yet patched the game, do that first — see the
[main repo README](https://github.com/bentrd/GambonanzaMods#readme) for the
one-line `./build.sh` install. The rest of this wiki assumes the framework is
already running on your copy of the game.

## Start here

- **[How Modding Works](How-Modding-Works)** — the architecture in one
  sitting. Read this once and the rest of the wiki will make sense.
- **[Your First Mod](Your-First-Mod)** — a step-by-step "Hello World" mod
  with a settings toggle. End to end, ~15 minutes.
- **[Your First Gambit](Your-First-Gambit)** — register a custom gambit
  using the `GambitApi` library mod. ~30 minutes.

## Reference

- **[API Reference](API-Reference)** — every public type in the framework.
- **[Reflection Cookbook](Reflection-Cookbook)** — the patterns you will
  reach for whenever you need to touch private game state. The framework
  has no Harmony or MonoMod, so this page is the toolbox.
- **[Troubleshooting](Troubleshooting)** — symptoms, causes, fixes.

## What you will need

- A patched copy of Gambonanza (run the repo's `build.sh` once).
- The .NET SDK (8.0 or newer).
- A text editor or C# IDE. Visual Studio Code with the C# Dev Kit, JetBrains
  Rider, and Visual Studio all work fine.

## What you will not need

- Harmony.
- MonoMod.
- Unity Editor.
- A separate launcher.

The framework deliberately stays small. Mods are plain .NET DLLs that
implement one interface (`IMod`) and live in a folder with a `mod.json`.
Once you grasp the architecture page, you can write mods in any C#-aware
editor without ever installing Unity.
