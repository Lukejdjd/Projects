# HookManager

A Luau library for Roblox executors. Hook game metamethods and functions with one handler each, and turn them off or undo them whenever you want.

### Loading

```lua
local HookManager = loadstring(game:HttpGet('https://raw.githubusercontent.com/viitals/Projects/refs/heads/main/Libraries/HookManager/HookManager.lua'))()
```

Call every method with `:`, not `.`.

### Handlers

Every handler gets called like this:

```lua
function(ArgCount, CallRoot, ...)
```

| Argument | What it is |
| --- | --- |
| `ArgCount` | How many arguments the call had |
| `CallRoot` | The original function. Call it if you need the real result without running your handler again |
| `...` | The arguments the call was made with. For a metamethod hook, the first one is the instance (`Self`) |

What your handler returns decides what happens next:

- **Returns nothing:** the original runs as normal with the original arguments.
- **Returns `Value, true`:** `Value` is returned and the original never runs.
- **Errors:** the error is ignored and the original runs as normal.

Changing the arguments inside your handler does nothing, because the original still gets the arguments it was called with.

### Examples

```lua
-- // Libraries
local HookManager = loadstring(game:HttpGet('https://raw.githubusercontent.com/viitals/Projects/refs/heads/main/Libraries/HookManager/HookManager.lua'))()

-- // Namecall
HookManager:Hook('__namecall', function(ArgCount, CallRoot, Self, ...)
	local Method = getnamecallmethod()
	-- only care about remotes so we skip everything else
	if Method == 'FireServer' or Method == 'InvokeServer' then
		-- tostring works on anything so no type check needed here
		print('[Namecall]', tostring(Self), Method, ...)
	end
end)

-- // Index
HookManager:Hook('__index', function(ArgCount, CallRoot, Self, Key)
	-- checkcaller first so our own Self.Name below doesnt run this hook again
	-- key check next cause its cheap and index fires a ton
	-- typeof before IsA so we never call a method on something thats not an instance
	if not checkcaller() and Key == 'WalkSpeed' and typeof(Self) == 'Instance' and Self:IsA('Humanoid') then
		print('[Index]', Self.Name, Key)
	end
end)

-- // Function
HookManager:HookFunction(math.random, function(ArgCount, CallRoot, ...)
	-- no self here its just a normal function so we print the args
	print('[Function] math.random', ...)
end)
```

### API

| Method | Returns | What it does |
| --- | --- | --- |
| `:Hook(Name, Handler)` | `boolean` | Hooks a metamethod on `game` by name, like `'__namecall'` or `'__index'`. You can also pass a function as `Name`, which does the same thing as `:HookFunction` |
| `:HookFunction(Target, Handler)` | `boolean` | Hooks a function |
| `:IsHooked(Name)` | `boolean` | Whether `Name` or `Target` is hooked right now |
| `:SetEnabled(Name, State)` | `boolean` | Turns a hook off or back on without removing it. When it's off, calls go straight to the original |
| `:GetOriginal(Name)` | `function?` | The original (`CallRoot`) for a hook, or `nil` if it isn't hooked |
| `:Unhook(Name)` | `boolean` | Removes a hook and puts the original back |
| `:UnhookFunction(Target)` | `boolean` | Same as `:Unhook`, but only takes functions |
| `:ClearHooks()` | nothing | Removes every hook |

`:Hook` and `:HookFunction` return `false` when:

- the handler isn't a function
- the name or target is the wrong type
- that name or target is already hooked

You can only have one handler per name or target. To swap a handler, unhook first and then hook again.

### Things to watch out for

- **Check the type before calling a method on `Self`.** `Self` isn't always an Instance, so use `typeof(Self) == 'Instance'` before `:IsA()` or any other method. `==` comparisons and `tostring` are safe on anything, so those don't need a check.
- **Calls from your own script still go through your handler.** The library doesn't filter by caller. If your handler indexes or calls the thing it hooks, it runs the hook again. Put `checkcaller()` first in the condition, or use `CallRoot` to reach the original directly.
- **Handler errors don't show up anywhere.** They're caught and the original runs as if nothing happened. If a hook isn't doing anything, wrap the handler body in your own `pcall` and print the error.
- **Errors during setup do show up.** Errors from `hookfunction`, `hookmetamethod` or `newcclosure` while a hook is being set up are passed back to whatever called `:Hook` or `:HookFunction`.
