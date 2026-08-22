# Console Commands

Press <kbd>`</kbd> or <kbd>F10</kbd> in game, or click **CONSOLE** on the home
screen. Type `help` for the live list.

<kbd>Enter</kbd> runs · <kbd>Tab</kbd> autocompletes · <kbd>↑</kbd>/<kbd>↓</kbd>
walks history · <kbd>Esc</kbd> closes.

The console is created before any mod loads, so it is always available — even
if every mod on your machine failed.

---

## Mods

| Command | What it does |
| ------- | ------------ |
| `mods` | List loaded mods. Start here when something didn't load. |
| `mods rescan` | Pick up a mod folder you just dropped in, without restarting. |
| `mods folder` | Open the `Mods` folder in your file browser. |
| `mods enable <id>` | Enable a mod now — loads its DLL on the spot if it was disabled. |
| `mods disable <id>` | Disable a mod now. Calls its `OnDisable`. |

`mods rescan` cannot reload a DLL that is already loaded — .NET can't unload
assemblies. It is for *new* folders.

## Keybinds

| Command | What it does |
| ------- | ------------ |
| `keybinds [mod]` | List every keybind, or just one mod's. |
| `keybind <mod> <name>` | Rebind: run it, then press the key or combo you want. |
| `keybind unset <mod> <name>` | Clear a bind. |

Mods declare their binds in `mod.json`; this is the whole rebinding UI, so no
mod has to write one.

## Achievements

| Command | What it does |
| ------- | ------------ |
| `achievements` | Show whether achievements are currently paused. |
| `achievements on` | Allow achievements for **this session only**. |
| `achievements off` | Pause them again. |

Achievements are paused by default whenever at least one mod is enabled,
because some mods make rare ones trivial. Progress toward them (captures,
promotions, lifetime stats) is paused too. Every launch starts paused again.

One knock-on: the secret **Sky** board scheme unlocks by checking the "land 100
pieces" Steam achievement, so it can't newly unlock while paused. Play a
stretch unmodded, or use `achievements on`. A scheme you already earned is
unaffected.

## Run state and cheats

| Command | What it does |
| ------- | ------------ |
| `run` | Show the current run state. |
| `give money <n>` | Add money. |
| `give piece <id> [n]` | Add stock pieces, e.g. `give piece queen 2`. |
| `give gambit <id>` | Give yourself a gambit, e.g. `give gambit thunder`. Works for modded gambits too. |
| `set money <n>` | Set money outright. |
| `wave set <n>` / `wave add <n>` | Jump the wave index. |
| `list pieces` | Piece ids usable by `give piece`. |
| `list gambits [filter]` | Gambit ids, optionally filtered. |
| `list schemes` | Board colour schemes and their unlock state. |
| `scheme set <name>` | Apply a board colour scheme. |
| `scheme unlock <name\|all>` | Unlock a scheme. |

Most of these tab-complete their arguments. `give gambit` plus
`list gambits <yourmod>` is the fastest way to test a custom gambit without
grinding to the shop.

## Texture packs

| Command | What it does |
| ------- | ------------ |
| `texturepack` | Show the active pack and what it replaced. |
| `texturepack list` | Every override in the active pack. |
| `texturepack reapply` | Re-apply it right now, without restarting. |

`reapply` is the texture-pack dev loop: edit in the manager, `reapply`, look.

## Framework

| Command | What it does |
| ------- | ------------ |
| `help` | List every registered command. |
| `clear` | Clear the output. |
| `update check` | Check whether a newer GambonanzaMods build exists. |
| `update` | Update the framework, re-patch, and restart the game. |

## Mod-provided commands

Mods add their own, and they show up in `help` alongside the built-ins. For
example `collection outlines <0-4>` comes from Better Collection.

---

## Registering your own

This is the cheapest UI a mod can have — no layout code, and you get
tab-completion and a `help` entry for free.

```csharp
public void OnLoad(IModContext ctx)
{
    ctx.Console.RegisterCommand(
        "mymod",                                   // name; multi-word is fine
        "mymod [on|off] - toggle the thing",       // shown by `help`, keep it short
        args => { /* args are everything AFTER the command name */ },
        (args, argIndex) => argIndex == 0          // optional Tab completer
            ? new[] { "on", "off" }
            : null);
}
```

Rules worth knowing:

- **Multi-word names are matched longest-first.** That is how `mods`,
  `mods rescan` and `mods enable` coexist. Register `"gambit give"` and typing
  `gambit give foo` hands your handler `["foo"]`.
- **Re-registering a name overwrites** the previous handler.
- **Unregister in `OnDisable`.** A disabled mod should leave no commands
  behind:
  ```csharp
  public void OnDisable() => _ctx?.Console.UnregisterCommand("mymod");
  ```
- **Completers return everything.** Don't filter by prefix — the console
  filters and ranks. Return `null` or empty when there's nothing to suggest.
- **Main thread only.** Don't call `Print*` from `logMessageReceived` or any
  other non-main-thread callback.

Output helpers: `Print`, `PrintInfo`, `PrintWarn`, `PrintError`. Visibility:
`IsOpen`, `Open()`, `Close()`, `Toggle()`.

Full interface: [API Reference](API-Reference#gambonanzamodsdkiconsoleapi).
