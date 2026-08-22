# Your First Mod

By the end of this page you will have a working mod called **HelloMod** that
logs on startup, adds a row to the settings panel, registers its own console
command, and responds to a rebindable key.

Prerequisite: [Setting Up](Setting-Up) — you need a patched game, a hydrated
`refs/` folder and the .NET SDK.

---

## 1. Create the project

Any folder under `sample_mods/` works, and the build script **auto-discovers**
whatever it finds there — there is no list to edit.

```bash
cd GambonanzaMods/sample_mods
mkdir HelloMod
cd HelloMod
```

Create three files: `mod.json`, `HelloMod.csproj`, and `HelloMod.cs`.

### `mod.json`

```json
{
    "id":          "HelloMod",
    "name":        "Hello Mod",
    "version":     "1.0.0",
    "author":      "you",
    "entry":       "HelloMod.HelloModEntry",
    "enabled":     true,
    "gameVersion": ">=1.0",
    "description": "Logs a friendly message and adds a settings row.",
    "keybinds": [
        { "name": "greet", "description": "say hello in the console", "key": "F7" }
    ]
}
```

`entry` must match the fully qualified class name in `HelloMod.cs` exactly.
If they disagree the loader skips your mod with a `TypeLoadException`.

### `HelloMod.csproj`

Copy this verbatim — the relative paths assume `sample_mods/<YourMod>/`:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>netstandard2.1</TargetFramework>
    <AssemblyName>HelloMod</AssemblyName>
    <RootNamespace>HelloMod</RootNamespace>
    <LangVersion>latest</LangVersion>
    <Nullable>disable</Nullable>
    <AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
    <CopyLocalLockFileAssemblies>false</CopyLocalLockFileAssemblies>
  </PropertyGroup>

  <ItemGroup>
    <ProjectReference Include="..\..\src\ModSdk\ModSdk.csproj">
      <Private>false</Private>
    </ProjectReference>
    <ProjectReference Include="..\..\src\GameUI\GameUI.csproj">
      <Private>false</Private>
    </ProjectReference>
  </ItemGroup>

  <ItemGroup>
    <Reference Include="UnityEngine.CoreModule">
      <HintPath>..\..\refs\UnityEngine.CoreModule.dll</HintPath>
      <Private>false</Private>
    </Reference>
  </ItemGroup>

</Project>
```

> **`<Private>false</Private>` is not optional.** It tells the build to
> reference these DLLs without copying them into your output. The framework
> DLLs are already in the game's `Managed/` at runtime; a second copy in your
> mod folder produces type-identity errors that read like nonsense
> (`Object of type 'X' cannot be cast to type 'X'`).

### `HelloMod.cs`

```csharp
using Gambonanza.ModSdk;
using UnityEngine;

namespace HelloMod
{
    /// <summary>
    /// Mod entry point. IMod is mandatory; IModLifecycle is optional but
    /// recommended — it lets the mod be toggled at runtime instead of
    /// requiring a restart.
    /// </summary>
    public sealed class HelloModEntry : IMod, IModLifecycle
    {
        private IModContext _ctx;

        public void OnLoad(IModContext context)
        {
            _ctx = context;
            context.LogLine("Hello Mod loaded.");
            context.Console.PrintInfo("Hello Mod is here. Type 'hello' for a greeting.");
        }

        public void OnEnable()  => _ctx?.LogLine("enabled.");
        public void OnDisable() => _ctx?.LogLine("disabled.");
    }
}
```

`IModContext.LogLine` writes to the Unity log prefixed with
`[ModHost] [HelloMod]`. `ctx.Console` writes to the in-game console, which is
already alive by the time `OnLoad` runs — it is never null.

---

## 2. Build & install

```bash
cd GambonanzaMods
./sample_mods/build.sh --install
```

You should see `==> Building HelloMod` followed by
`installed -> …/Mods/HelloMod`. The script discovers your folder on its own,
wipes the target before copying, and brings along any loose files next to your
`.csproj` (PNGs, JSON) automatically.

> Working in a **Dev modpack** (see [Setting Up](Setting-Up))? `--install`
> writes into whichever modpack is active, so make sure Dev is the active one
> before you build.

---

## 3. See it run

Launch the game (from Steam, or the manager's **Play** button) and check the
Player log:

| OS | Log file |
| --- | --- |
| macOS | `~/Library/Logs/Blukulele/Gambonanza/Player.log` |
| Linux | `~/.config/unity3d/Blukulele/Gambonanza/Player.log` |
| Windows | `%USERPROFILE%\AppData\LocalLow\Blukulele\Gambonanza\Player.log` |

Search for `[HelloMod]`:

```
[ModHost] online. mods directory = …/Mods
[ModHost] [HelloMod] Hello Mod loaded.
[ModHost] [HelloMod] enabled.
[ModHost] loaded N mod(s).
```

Faster still: press <kbd>`</kbd> or <kbd>F10</kbd> in game and type `mods`.
Your mod should be in the list.

If it isn't, jump to [Troubleshooting](Troubleshooting).

---

## 4. Register a console command

The cheapest UI a mod can have. Three lines, no layout code, tab-completion
and a `help` entry for free.

```csharp
public void OnLoad(IModContext context)
{
    _ctx = context;

    context.Console.RegisterCommand(
        "hello",
        "hello [name] - say hello",          // shows up in `help`
        args =>
        {
            var who = args.Length > 0 ? args[0] : "world";
            context.Console.PrintInfo($"Hello, {who}!");
        });
}
```

Multi-word command names work (`"hello there"`) and are matched longest-first,
which is how `mods`, `mods rescan` and `mods enable` coexist. The handler
receives the args *after* the command name.

Unregister in `OnDisable` so a disabled mod leaves no commands behind:

```csharp
public void OnDisable() => _ctx?.Console.UnregisterCommand("hello");
```

Optionally pass a completer as the fourth argument and Tab starts suggesting
values. Return **all** candidates — the console filters and ranks them:

```csharp
context.Console.RegisterCommand("hello", "hello [name]", Handler,
    (args, argIndex) => argIndex == 0 ? new[] { "world", "gambonanza" } : null);
```

More: [Console Commands](Console-Commands).

---

## 5. Respond to a keybind

You declared `"greet"` in `mod.json`. Reading it needs a `MonoBehaviour`,
because keys are polled per frame:

```csharp
using Gambonanza.ModSdk;
using UnityEngine;

namespace HelloMod
{
    internal sealed class HelloRunner : MonoBehaviour
    {
        public IModContext Ctx;

        private void Update()
        {
            if (Ctx != null && Ctx.WasKeybindPressed("greet"))
                Ctx.Console.PrintInfo("Hello from the keyboard!");
        }
    }
}
```

Spawn it in `OnEnable`, kill it in `OnDisable` — that is what makes the toggle
actually mean something:

```csharp
private HelloRunner _runner;

public void OnEnable()
{
    if (_runner != null) return;
    var go = new GameObject("HelloMod.Runner");
    Object.DontDestroyOnLoad(go);
    _runner = go.AddComponent<HelloRunner>();
    _runner.Ctx = _ctx;
}

public void OnDisable()
{
    if (_runner == null) return;
    Object.Destroy(_runner.gameObject);
    _runner = null;
}
```

Players rebind with `keybind HelloMod greet` in the console, then press the key
they want. You never write a rebinding UI, and the choice persists.

Use `IsKeybindHeld` for hold-to-show behaviour (that's what Enemy Threat
Overlay does with Space) and `WasKeybindPressed` for one-shot actions.

---

## 6. Add a settings row

For things players expect to find in settings, `Gambonanza.GameUI` clones a
real game row so it matches the pixel-art styling exactly.

```csharp
using Gambonanza.GameUI;

public void OnLoad(IModContext context)
{
    _ctx = context;
    context.OnSettingsOpened += OnSettingsOpened;
}

private int _greetCount;

private void OnSettingsOpened(MonoBehaviour settingsCanvas)
{
    Pixel.AddSettingsArrowRow(
        settingsCanvas,
        injectedName: "HelloMod_GreetCount",
        title:        "Times Greeted",
        initialValue: _greetCount.ToString(),
        onLeft:       () => UpdateLabel(-1),
        onRight:      () => UpdateLabel(+1));
}
```

**Be idempotent.** `OnSettingsOpened` fires every single time the panel opens,
so a naive handler adds a duplicate row each time. `injectedName` exists so you
can find your own row and bail if it's already there.

`Pixel` also gives you buttons, toggles, checkboxes and full modals — the
complete reference with worked examples is in
[`docs/UI_API.md`](https://github.com/bentrd/GambonanzaMods/blob/main/docs/UI_API.md),
summarised on [API Reference](API-Reference).

---

## 7. Iterate

```bash
./sample_mods/build.sh --install
# restart the game, check the console / the log
```

About ten seconds a loop. A few notes:

- **Code changes need a game restart.** .NET can't unload an assembly, so
  `mods rescan` picks up *new* mod folders but won't reload a changed DLL.
- **`mods folder`** in the console opens the right directory, which saves
  guessing which modpack is active.
- Keep a terminal tailing the log:
  `tail -f <Player.log> | grep -E "ModHost|HelloMod"`.

---

## 8. Ship it

Your deliverable is the staged folder:

```
GambonanzaMods/Mods/HelloMod/
├── HelloMod.dll
└── mod.json
```

Zip it and anyone with a patched game can drop it into `Gambonanza/Mods/` — it
will show up in their manager as installed by hand.

To get it into *everyone's* mod manager instead, with automatic updates:
**[Publishing Your Mod](Publishing-Your-Mod)**.

---

## What next?

- **[Your First Gambit](Your-First-Gambit)** — a real card in the shop.
- **[Reflection Cookbook](Reflection-Cookbook)** — when you start poking at
  private vanilla state, which is most non-trivial mods.
- Read the samples. `EnemyThreatOverlay` is the smallest complete mod;
  `BetterCollection` shows a console command driving a real setting;
  `KamikazeGambit` is a full feature mod.
