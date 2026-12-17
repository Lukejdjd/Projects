# Esp

A Luau ESP library for Roblox executors. It draws boxes, names, health bars, skeletons, tracers and more on every other player, with each feature turned on or off by a flag.

### Loading

```lua
local ESP = loadstring(game:HttpGet('https://raw.githubusercontent.com/viitals/Projects/refs/heads/main/Libraries/Esp/Esp.lua'))()
```

It starts itself as soon as it loads. It tracks players joining and leaving, and it redraws every frame on `Heartbeat`. Nothing shows until you turn on `Enabled`.

### Example

```lua
-- // Libraries
local ESP = loadstring(game:HttpGet('https://raw.githubusercontent.com/viitals/Projects/refs/heads/main/Libraries/Esp/Esp.lua'))()

-- // Flags
-- flags are read every frame so you can change them whenever
ESP.Flags['Enabled'] = true
ESP.Flags['TeamCheck'] = true
ESP.Flags['Boxes'] = true
ESP.Flags['Names'] = true
ESP.Flags['Healthbar'] = true
ESP.Flags['HealthText'] = true
ESP.Flags['Distance'] = true
ESP.Flags['Skeletons'] = true
```

### Features

| Feature | Flag | What it does |
| --- | --- | --- |
| Boxes | `Boxes` | A full 2D box or corner box around the player |
| Fill | `Fill` | A gradient fill inside the box, which can spin |
| Names | `Names` | Display name, username, or both |
| Health bar | `Healthbar` | A green to yellow to red bar, with health text if you want it |
| Armor bar | `Armorbar` | An armor bar under the box. It always shows full for now |
| Distance | `Distance` | How far away they are, in studs |
| Weapon | `Weapon` | The name of the tool they're holding, like `[Sword]` |
| State flags | `EspFlags` | Tags like Running, Jumping, Falling, Climbing, Swimming, Seated, Flying and Ragdoll |
| Skeletons | `Skeletons` | Bone lines for R15 and R6, joined at the real joints |
| Head | `Head` | A circle on the head, with an optional fill |
| Highlights | `Highlights` | A Roblox Highlight on their character |
| Tracers | `Tracers` | A line from the screen to the player |
| Look | `Look` | A line showing which way they're facing |

### How it works

- **Boxes fit the character.** They're worked out from the body's resting pose, so animations don't make the box jump around. Turn on `BoxDynamic` to fit the live pose instead. Ragdolled players always use the live pose.
- **Players are skipped when they're:**
  - dead
  - behind you
  - partly off screen
  - farther than `MaxDistance` (`0` means no limit)
  - on your team, if `TeamCheck` is on
- **Ragdolls are detected** from the humanoid state, but sitting players and players welded to a seat don't count as ragdolled.
- **The font** is Tahoma Bold 8px. The first time it runs, it downloads the font into `Prefire/Fonts` in your executor's workspace folder and reuses it after that.
- **The GUI goes in `gethui()`** when your executor has it, and in `CoreGui` when it doesn't.
- **If `getgenv().Library.Window.Open` is true**, skeletons, look lines and tracers hide. This is for UI libraries that set that value while their menu is open.

### Flags

These are the defaults. Every color flag takes a `Color3`.

| Flag | Default | Options |
| --- | --- | --- |
| `Enabled` | `false` | |
| `TeamCheck` | `false` | |
| `MaxDistance` | `0` | `0` means no limit |
| `NameType` | `'Both'` | `'Display'`, `'Username'`, `'Both'` |
| `BoxType` | `'2D'` | `'2D'` for a full box, anything else for corners |
| `BoxDynamic` | `false` | |
| `FillType` | `'Full'` | `'Full'`, `'Half'` |
| `FillHalf` | `'Top'` | `'Top'`, `'Bottom'` |
| `FillTransparency` | `0.5` | |
| `FillSpin` / `FillSpinSpeed` | `false` / `60` | Speed is in degrees per second |
| `HeadFill` / `HeadFillType` | `false` / `'Full'` | `'Full'`, `'Half'` |
| `HeadOutline` | `true` | |
| `HeadSpin` / `HeadSpinSpeed` | `false` / `60` | |
| `HealthText` | `false` | |
| `HealthTextDynamic` | `false` | |
| `HealthHigh` / `HealthMid` / `HealthLow` | green / yellow / red | Health bar gradient colors |
| `ArmorText` | `false` | |
| `SkeletonOutline` | `true` | |
| `HighlightFillTransparency` | `0.5` | |
| `HighlightOutline` / `HighlightOutlineTransparency` | `true` / `0` | |
| `HighlightDepth` | `'AlwaysOnTop'` | `'AlwaysOnTop'`, `'Occluded'` |
| `TracerOrigin` | `'Bottom'` | `'Bottom'`, `'Top'`, `'Center'`, `'Mouse'` |
| `TracerThickness` / `TracerOutline` | `1` / `true` | |
| `LookLength` / `LookThickness` | `3` / `1` | |
| `LookOutline` | `true` | |

Color flags: `NameColor`, `BoxColor`, `BoxOutlineColor`, `FillColor`, `HeadColor`, `HeadFillColor`, `HeadOutlineColor`, `HealthTextColor`, `ArmorColor`, `DistanceColor`, `WeaponColor`, `FlagColor`, `SkeletonColor`, `SkeletonOutlineColor`, `HighlightFill`, `HighlightOutlineColor`, `TracerColor`, `TracerOutlineColor`, `LookColor`, `LookOutlineColor`.

### Hooking it up to a UI

Pass your UI library's flags to `ESP:Init` and the ESP reads from them directly, so you don't have to copy values over:

```lua
ESP:Init(Library.Flags)
```

Any flag that's missing falls back to the default. A value can be a plain value, an object with a `:Get()` method, or a table with a `Color` field or the color in its first slot.

### Custom colors per player

```lua
-- // Tint
-- these are the flags that get swapped to the tint color
ESP.TintKeys = { 'BoxColor', 'NameColor' }

ESP.Tint = function(Player)
	-- return a color to tint them, false to hide them, or nil to leave them alone
	if Player:IsFriendsWith(game.Players.LocalPlayer.UserId) then
		return Color3.fromRGB(0, 255, 120)
	end
end
```

`Tint` runs for every player on every frame, so keep it cheap. The `IsFriendsWith` call above is a web request, so for real use, cache the result per player.

### Menu preview

You can draw the ESP on a model inside a `ViewportFrame`, for a settings menu:

```lua
local Preview = ESP:CreatePreview(ViewportFrame)
Preview:SetModel(Model, Camera)

game:GetService('RunService').RenderStepped:Connect(function()
	Preview:Step()
end)
```

The preview animates its health bar and always shows a state flag, so you can see what they look like. Call `Preview:Destroy()` when you're done with it.

### API

| Method | What it does |
| --- | --- |
| `ESP:Init(ExtFlags?)` | Starts the ESP. It already runs once on load, so only call it again to pass in UI flags |
| `ESP:Unload()` | Disconnects everything, removes all drawings and the GUI, and clears its state |
| `ESP:CreatePreview(Viewport)` | Makes a preview. See Menu preview above |
| `ESP.Flags` | The default flag table. Change values here if you're not using `Init` |
