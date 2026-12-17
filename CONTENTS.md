# Table of Contents

Luau libraries, utilities and scripts for Roblox executors.

## Libraries

Code you load into other scripts.

### [Esp](Libraries/Esp)

Boxes, names, health bars, skeletons, tracers and more on every other player, each one turned on with a flag.

```lua
local ESP = loadstring(game:HttpGet('https://raw.githubusercontent.com/viitals/Projects/refs/heads/main/Libraries/Esp/Esp.lua'))()
```

### [HookManager](Libraries/HookManager)

Hook game metamethods and functions with one handler each, and turn them off or undo them whenever you want.

```lua
local HookManager = loadstring(game:HttpGet('https://raw.githubusercontent.com/viitals/Projects/refs/heads/main/Libraries/HookManager/HookManager.lua'))()
```

## Utilities

Standalone tools for development.

### [SaveInstancer](Utilities/SaveInstancer)

Dumps every client script and module in a Roblox place to disk, with a summary of the instances worth looking at.

```lua
local SaveInstancer = loadstring(game:HttpGet('https://raw.githubusercontent.com/viitals/Projects/refs/heads/main/Utilities/SaveInstancer/SaveInstancer.lua'))()
```

## Scripts

_To be added._
