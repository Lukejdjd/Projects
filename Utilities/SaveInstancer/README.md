# SaveInstancer

A Luau utility for Roblox executors. It dumps every client-side script and module in the place to disk, plus a summary of the instances worth looking at, so you have something readable to work from when you're picking a game apart.

### Loading

```lua
local SaveInstancer = loadstring(game:HttpGet('https://raw.githubusercontent.com/viitals/Projects/refs/heads/main/Utilities/SaveInstancer/SaveInstancer.lua'))()
```

Starts on its own. Waits for the game to load, takes a full snapshot, then keeps polling for new scripts as they come in. Files land in your executor's workspace under `<GameName>_<PlaceId>_Decompiled/Scripts/<...>`, with the summary at `<GameName>_<PlaceId>_Decompiled/Summary.lua`.

### What it saves

- **LocalScripts** — always.
- **ModuleScripts** — when `Modules` is on (default).
- **Scripts with client RunContext** — when `ClientScripts` is on (default).
- **Core services** (`CoreGui`, `CorePackages`, `RobloxReplicatedStorage`) are skipped unless `Core` is on.

Each file is written to a folder tree that mirrors its path in the DataModel, named `<ScriptName>.<kind>.<hash>.<id>.lua`. The hash comes from `getscripthash` and the id from `GetDebugId`, so two scripts with the same name don't collide.

### Summary

On startup it also writes a `Summary.lua` with one block per instance worth knowing about: the full path, the class name, and a short list of its properties and attributes. It picks out the stuff you actually care about when you're reverse engineering:

- Humanoids, HumanoidDescriptions, Tools
- Animations, Sounds
- Attachments, Welds, Motor6Ds
- ProximityPrompts, ClickDetectors
- Remotes (RemoteEvent, RemoteFunction, UnreliableRemoteEvent, Bindables)
- ParticleEmitters, Beams, Trails, Fires
- Constraints, ValueBase, Teams, Players, Accessories
- SurfaceAppearances, SpecialMeshes
- Any BasePart inside a character, any Model with a Humanoid
- Any instance with attributes

### Config

Change these on `getgenv().SaveInstancer` any time:

| Field | Default | What it does |
| --- | --- | --- |
| `Enabled` | `true` | Master switch |
| `Workers` | `3` | How many save threads run in parallel (1–8) |
| `PollInterval` | `1` | Seconds between rescans for new scripts (0.25–30) |
| `RetryDelay` | `30` | Seconds to wait before retrying a script that failed to decompile |
| `Modules` | `true` | Save ModuleScripts |
| `ClientScripts` | `true` | Save Scripts with client RunContext |
| `Core` | `false` | Include Roblox core services |

### API

| Field | What it does |
| --- | --- |
| `getgenv().SaveInstancer.Summarize()` | Rewrite the summary file from the current state |
| `getgenv().SaveInstancer.Unload()` | Stop everything and disconnect listeners. Also runs on its own if you reload the script |

### Requires

An executor with `decompile`, `writefile`, `makefolder`, `isfolder`. `getscripthash`, `getnilinstances`, `getscripts`, `getrunningscripts`, `getloadedmodules`, `getactorthreads` and `getinstances` are used when they're there and skipped when they aren't.
