# Using the Official APIs

Start with [Setting Up](Setting-Up) and [Your First Mod](Your-First-Mod). Then
choose the API for the feature you want to add. These APIs are maintained in
[the framework repository](https://github.com/bentrd/GambonanzaMods); library
APIs are installed as separate mods.

## Choose an API

| I want to… | Use | Start here |
| --- | --- | --- |
| Load a mod, log, add commands or keybinds, respond to settings opening | `Gambonanza.ModSdk` | [Your First Mod](Your-First-Mod) |
| Add a gambit card to the game | `Gambonanza.GambitApi` | [Your First Gambit](Your-First-Gambit) |
| Add a modifier picked before a Custom run | `Gambonanza.StrainApi` | [Your First Strain](Your-First-Strain) |
| Freeze, block or delay the crumble, or act around its turn step | `Gambonanza.CrumbleApi` | [Crumble reference and example](API-Reference#gambonanzacrumbleapicrumble) |
| Make buttons, settings rows or modals that match the game | `Gambonanza.GameUI.Pixel` | [UI guide](https://github.com/bentrd/GambonanzaMods/blob/main/docs/UI_API.md) |

Use several APIs together when needed: a strain can hold a CrumbleApi handle,
and a mod can use the SDK console with GameUI settings. See [API Reference](API-Reference)
for method signatures, limits and return values. Use [Reflection Cookbook](Reflection-Cookbook)
when the public APIs do not cover the game feature you need.

## Reference it, then declare the dependency

A project reference lets your code compile. A `mod.json` dependency tells the
loader which library must be available first. For library mods you need both.

| API | Project, relative to `sample_mods/MyMod/` | DLL | `mod.json` dependency | Registry dependency |
| --- | --- | --- | --- | --- |
| ModSdk | `../../src/ModSdk/ModSdk.csproj` | `Gambonanza.ModSdk.dll` | None | None |
| GameUI | `../../src/GameUI/GameUI.csproj` | `Gambonanza.GameUI.dll` | None | None |
| GambitApi | `../GambitApi/GambitApi.csproj` | `Gambonanza.GambitApi.dll` | `GambitApi` | `gambit-api` |
| StrainApi | `../StrainApi/StrainApi.csproj` | `Gambonanza.StrainApi.dll` | `StrainApi` | `strain-api` |
| CrumbleApi | `../CrumbleApi/CrumbleApi.csproj` | `Gambonanza.CrumbleApi.dll` | `CrumbleApi` | `crumble-api` |

ModSdk and GameUI ship with the framework. Install the library mods you use
through the manager, or build and install the samples. Do not bundle their
DLLs inside your own mod folder. Keep references marked `<Private>false</Private>`.
The tutorials include complete projects targeting `netstandard2.1` and the
Unity/game references needed by their examples.

For a strain that also controls crumble, add these to your existing project:

```xml
<ItemGroup>
  <ProjectReference Include="../StrainApi/StrainApi.csproj">
    <Private>false</Private>
  </ProjectReference>
  <ProjectReference Include="../CrumbleApi/CrumbleApi.csproj">
    <Private>false</Private>
  </ProjectReference>
</ItemGroup>
```

In your **mod's `mod.json`**, use the loader ids, with this casing:

```json
"dependencies": ["StrainApi", "CrumbleApi"]
```

In your **registry entry**, use registry ids:

```json
"dependencies": ["strain-api", "crumble-api"]
```

These are fields to add to each file's existing JSON object. The registry
allows the manager to install dependencies for players; it does not replace
the loader declaration. See [Publishing Your Mod](Publishing-Your-Mod).

## Put work in the right lifetime

- `IMod.OnLoad(ctx)` runs once. Store the context here. The console is ready,
  but gameplay singletons may not exist yet.
- `IModLifecycle.OnEnable()` runs initially and again on each enable. Register
  commands and strains and subscribe to events here when they should follow
  the mod's enabled state. Undo them in `OnDisable()`.
- A `StrainBehaviour` lives while its strain is active on the current run.
  Set up live subscriptions or handles in `Awake`/`Start`; release them in
  `OnDestroy`. Its fields are not automatically saved.
- `OnRunStarted()` is for new-run effects. Continue does not call it again;
  Continue into a match also does not call `OnGameStarted()` again. See
  [the strain hook table](API-Reference#the-hooks).
- Crumble handles compose across mods. Dispose your own handle to release
  your change; passing a Unity owner also releases it when that owner dies.
  Remove event subscriptions when their owner or mod is disabled.

For example, this behaviour delays crumble by two turns while its strain is
active, including after Continue:

```csharp
using Gambonanza.CrumbleApi;
using Gambonanza.StrainApi;

public sealed class BreathingRoom : StrainBehaviour
{
    private CrumbleHandle _delay;

    private void Start() => _delay = Crumble.Delay(2, this);
    private void OnDestroy() => _delay?.Dispose();
}
```

Register it from your mod's `OnEnable`:

```csharp
StrainBuilder.Create("breathing-room")
    .WithName("Breathing Room")
    .WithDescription("The crumble waits two extra turns.")
    .WithBehaviour<BreathingRoom>()
    .Register();
```

Call `Strains.Unregister("breathing-room")` in `OnDisable`. Registration defines
the strain; it does not select or activate it. Players pick it on the Custom
strain screen. Keep the id stable because selections and saved runs use it.

## Build and check the player flow

From the repository root, with a patched game and hydrated `refs/`:

```bash
./sample_mods/build.sh --install
```

The script discovers projects under `sample_mods/`. Open the in-game console
with F10 or backtick, and use `help` for available commands.

For strains, `strain list` confirms registration; `strain on breathing-room`
picks it for the next **Custom** run. `strain apply breathing-room` tests it
immediately on an existing run and changes that run's saved strains. Use
`strain remove breathing-room` to remove it again. For crumble, `crumble`
shows countdown and live handles.

Before publishing, check a new run, quitting and Continue, and disabling and
re-enabling your mod. Check that commands, event subscriptions and handles do
not accumulate. For the example above, the delay should return on Continue
and disappear when the strain mod is disabled. Consult [Troubleshooting](Troubleshooting)
if the dependency fails to load or the strain registers but has no effect.
