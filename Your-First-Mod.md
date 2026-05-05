# Your First Mod

By the end of this page you will have a working mod called **HelloMod** that
logs to the Unity console when the game starts and adds a custom row to the
settings panel.

---

## 1. Create the project

Inside the `GambonanzaMods` repo, create a folder for your mod under
`sample_mods/` (any folder works, but using `sample_mods/` lets you reuse
the existing csproj layout):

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
    "description": "Logs a friendly message and adds a settings row."
}
```

The `entry` value must match the fully qualified class name you write in
`HelloMod.cs` below. If they disagree, the loader will skip your mod with a
`TypeLoadException`.

### `HelloMod.csproj`

Copy this verbatim — the relative paths assume the standard
`sample_mods/<YourMod>/` layout:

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

The `<Private>false</Private>` markers tell the build to reference these
DLLs without copying them into your output folder. The framework DLLs are
already in the game's `Managed/` directory at runtime; copying them into
your mod folder would cause type-identity errors.

### `HelloMod.cs`

```csharp
using Gambonanza.ModSdk;
using UnityEngine;

namespace HelloMod
{
    /// <summary>
    /// Mod entry point. Implements both IMod (mandatory) and IModLifecycle
    /// (optional, but recommended — lets the player toggle the mod from the
    /// in-game MODS button without restarting).
    /// </summary>
    public sealed class HelloModEntry : IMod, IModLifecycle
    {
        private IModContext _ctx;

        public void OnLoad(IModContext context)
        {
            _ctx = context;
            context.LogLine("Hello Mod loaded.");
            Debug.Log("[HelloMod] OnLoad ran.");
        }

        public void OnEnable()  => _ctx?.LogLine("enabled.");
        public void OnDisable() => _ctx?.LogLine("disabled.");
    }
}
```

`IModContext.LogLine` writes to the Unity log prefixed with
`[ModHost] [HelloMod]`. Plain `UnityEngine.Debug.Log` works too — pick
whichever you like.

---

## 2. Build & install

Add the new mod to the `SAMPLES=` array in `sample_mods/build.sh` so the
script knows about it:

```bash
SAMPLES=(
    "SpeedMod:Gambonanza.SpeedMod:"
    "GambitApi:Gambonanza.GambitApi:"
    "KamikazeGambit:Gambonanza.KamikazeGambit:kamikaze.png"
    "HelloMod:HelloMod:"
)
```

Then build and install:

```bash
cd GambonanzaMods
./sample_mods/build.sh --install
```

You should see `==> Building HelloMod` followed by `installed -> .../Mods/HelloMod`.

---

## 3. See it run

Launch Gambonanza from Steam. Open the Unity Player log (the location
depends on your platform):

| OS      | Log file                                                                    |
| ------- | --------------------------------------------------------------------------- |
| macOS   | `~/Library/Logs/Blukulele/Gambonanza/Player.log`                            |
| Linux   | `~/.config/unity3d/Blukulele/Gambonanza/Player.log`                         |
| Windows | `%USERPROFILE%\AppData\LocalLow\Blukulele\Gambonanza\Player.log`            |

Search for `[HelloMod]`. You should see:

```
[ModHost] online. mods directory = …/Mods
[HelloMod] OnLoad ran.
[ModHost] [HelloMod] Hello Mod loaded.
[ModHost] [HelloMod] enabled.
[ModHost] loaded N mod(s).
```

That is your mod, alive in the game.

If nothing shows up, jump to [Troubleshooting](Troubleshooting).

---

## 4. Add a settings row

Most mods want a UI presence. The `Gambonanza.GameUI` library ships
`Pixel.AddSettingsArrowRow`, which clones a real game settings row so it
matches the pixel-art aesthetic exactly.

Update `HelloMod.cs`:

```csharp
using Gambonanza.GameUI;
using Gambonanza.ModSdk;
using UnityEngine;

namespace HelloMod
{
    public sealed class HelloModEntry : IMod, IModLifecycle
    {
        private IModContext _ctx;
        private int _greetCount;

        public void OnLoad(IModContext context)
        {
            _ctx = context;
            context.OnSettingsOpened += OnSettingsOpened;
        }

        public void OnEnable()  { /* nothing to spawn */ }
        public void OnDisable() { /* nothing to clean up */ }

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

        private void UpdateLabel(int delta)
        {
            _greetCount += delta;
            _ctx?.LogLine($"greet count is now {_greetCount}.");
        }
    }
}
```

Rebuild and reinstall:

```bash
./sample_mods/build.sh --install
```

Launch the game, open settings, and you'll see a "Times Greeted" row with
left / right arrows. Each press runs your code.

The full `Pixel.*` reference is in
[`docs/UI_API.md`](https://github.com/bentrd/GambonanzaMods/blob/main/docs/UI_API.md).

---

## 5. Iterate

The fastest dev loop is:

```bash
./sample_mods/build.sh --install
# alt-tab to Steam, restart the game, check the log
```

You can re-run `--install` as many times as you want. The script wipes the
target mod folder before each install so stale DLLs never linger.

When you're ready to share, the deliverable is just the staged folder:

```
GambonanzaMods/Mods/HelloMod/
├── HelloMod.dll
└── mod.json
```

Zip that up and anyone with the patched game can drop it into their
`Gambonanza/Mods/` directory.

---

## What next?

- Add a real feature. The `SpeedMod` source under `sample_mods/SpeedMod/`
  is a 200-line worked example that uses every part of the framework.
- Ship something gameplay-affecting: write a custom gambit. See
  [Your First Gambit](Your-First-Gambit).
- When you start poking at vanilla state via reflection, the
  [Reflection Cookbook](Reflection-Cookbook) has the patterns.
