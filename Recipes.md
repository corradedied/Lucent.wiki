# Recipes

Copy-paste patterns for common tasks. They assume `Lucent` is loaded and `window` comes from `Lucent:CreateNavigation`.

## 1. A minimal script

```lua
local Lucent = loadstring(game:HttpGet("https://raw.githubusercontent.com/corradedied/Lucent/main/src/init.lua"), "=Lucent")()

local window = Lucent:CreateNavigation({ Title = "My Script" })
local main = window:CreateTab({ Name = "Main", Open = true })
```
<img width="493" height="103" alt="image" src="https://github.com/user-attachments/assets/4f12b3b5-ffa0-48bb-bf60-ec080e9f8230" />

## 2. Load with no network after the first run

The first run installs Lucent into the `LucentLib` workspace folder. This reads that copy and only goes to GitHub when the local copy is missing. Delete `LucentLib` to reinstall. See [Loading Lucent](Loading-Lucent#loading-with-no-network-at-all).

```lua
local Lucent = loadstring(
	isfile("LucentLib/src/init.lua") and readfile("LucentLib/src/init.lua")
		or game:HttpGet("https://raw.githubusercontent.com/corradedied/Lucent/main/src/init.lua"),
	"=Lucent"
)()
```

## 3. A themed, branded window

```lua
local window = Lucent:CreateNavigation({
	Title = "Prism",
	Subtitle = "Beta",
	Logo = "Prism/assets/prism_logo.png",   -- your own uniquely named file
	LogoSize = 44,
	Width = 260,
	BlurSize = 26,
	ToggleKey = Enum.KeyCode.Insert,
	Theme = {
		Accent = Color3.fromRGB(255, 120, 170),
		SurfaceTransparency = 0.4,
	},
})
```
<img width="1274" height="559" alt="image" src="https://github.com/user-attachments/assets/4c220c89-ff87-459f-96e6-9333b9dd0084" />

## 4. Tabs with icons and pages

```lua
local Icons = Lucent.Icons
Icons.Register("sword", "rbxassetid://6031094678")
Icons.Register("eye", "Prism/assets/prism_eye.png")

local combat = window:CreateTab({ Name = "Combat", Icon = "sword", Open = true })
local visuals = window:CreateTab({ Name = "Visuals", Icon = "eye", IconTint = false })

local aim = combat:AddSubTab({ Name = "Aim" })
local misc = combat:AddSubTab({ Name = "Misc", Select = true })
```

## 5. Labels with automatic updates

```lua
local status = misc:AddLabel({ Text = "Status: <font color=\"rgb(73,230,133)\">ready</font>" })

task.spawn(function()
	while window:IsVisible() do
		status:SetText(("FPS: <b>%d</b>"):format(math.floor(1 / game:GetService("RunService").RenderStepped:Wait())))
		task.wait(0.5)
	end
end)
```

## 6a. A small settings tab with custom rows

```lua
local Theme, Glass = Lucent.Theme, Lucent.Glass

local function row(tab, text, callback)
	local button = Instance.new("TextButton")
	button.Size = UDim2.new(1, 0, 0, 30)
	button.AutoButtonColor = false
	button.FontFace = Theme.Get("Font")
	button.Text = text
	button.TextSize = 13
	button.TextColor3 = Theme.Get("Text")
	button.TextXAlignment = Enum.TextXAlignment.Left
	button.Parent = tab:GetContainer()

	local padding = Instance.new("UIPadding")
	padding.PaddingLeft = UDim.new(0, 10)
	padding.Parent = button

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, Theme.Layout.RowCorner)
	corner.Parent = button

	Glass.Interactive(button)
	button.Activated:Connect(function() callback(button) end)
	return button
end

local settings = window:CreateTab({ Name = "Settings" })
local accents = {
	Color3.fromRGB(255, 120, 170),
	Color3.fromRGB(140, 255, 170),
	Color3.fromRGB(104, 196, 255),
}
local index = 0

row(settings, "Next accent color", function()
	index = index % #accents + 1
	Theme.Set("Accent", accents[index])
end)
row(settings, "Toggle compact mode", function() window:ToggleCompact() end)
row(settings, "Fold the core window", function() window:ToggleCollapsed() end)
row(settings, "Reset theme", function() Theme.Reset() end)
```
<img width="239" height="187" alt="image" src="https://github.com/user-attachments/assets/93524d9c-62fa-4332-8dee-e5e6dac15c09" />

## 6b. Frostier glass presets

```lua
local presets = {
	{ 0.92, 0.84, 0.76 }, -- default
	{ 0.85, 0.75, 0.65 }, -- frostier
	{ 0.97, 0.92, 0.85 }, -- barely there
}
local i = 0
row(settings, "Cycle glass strength", function()
	i = i % #presets + 1
	local p = presets[i]
	Theme.Apply({ GlassTransparency = p[1], GlassHoverTransparency = p[2], GlassPressTransparency = p[3] })
end)
```

## 7. Add and remove tabs at runtime

```lua
local extra = {}

row(settings, "Add a tab", function()
	local tab = window:CreateTab({ Name = "Extra " .. (#extra + 1) })
	table.insert(extra, tab)
end)

row(settings, "Remove the last added tab", function()
	local tab = table.remove(extra)
	if tab then
		window:RemoveTab(tab) -- removes the row and panel, fires TabRemoved
	end
end)
```

The core window eases to its new height each time.

## 8. Your own hotkey instead of the built-in one

```lua
local window = Lucent:CreateNavigation({ ToggleKey = false })

game:GetService("UserInputService").InputBegan:Connect(function(input, processed)
	if not processed and input.KeyCode == Enum.KeyCode.Insert then
		window:Toggle()
	end
end)
```

## 9. Change the hotkey from inside the UI

```lua
local keys = { Enum.KeyCode.Insert, Enum.KeyCode.RightControl, Enum.KeyCode.RightShift }
local index = 0
local chipLabel

local button = row(settings, "Cycle toggle key", function()
	index = index % #keys + 1
	window:SetToggleKey(keys[index])
	Lucent.Animation.SetText(chipLabel, string.upper(keys[index].Name)) -- fades the badge text
end)

local current = window:GetToggleKey() -- nil when the hotkey is disabled
local _, _, label = Lucent.Glass.Chip(button, string.upper(current and current.Name or "None"), {
	AnchorPoint = Vector2.new(1, 0.5),
	Position = UDim2.new(1, -8, 0.5, 0),
})
chipLabel = label
```

## 10. React to the window

```lua
window.VisibleChanged:Connect(function(visible)
	print("menu", visible and "shown" or "hidden")
end)

window.Destroyed:Once(function()
	print("cleaning up my own things")
end)
```

## 11. Hide and re-show with a delay

```lua
window:Hide()
task.delay(2, function()
	window:Show()
end)
```

## 12. Clean shutdown

```lua
-- Put this behind your "Unload" button:
Lucent:Destroy()
```

This removes the window and every tab, the blur and the cursor override. Remember to disconnect your own listeners (for example on `Lucent.Theme.Changed`).

## 13. A compact toolbar

```lua
local window = Lucent:CreateNavigation({ Compact = true, Logo = "Prism/assets/prism_logo.png" })
window:CreateTab({ Name = "Combat", Icon = "rbxassetid://6031094678" })
window:CreateTab({ Name = "Visuals", Icon = "rbxassetid://6031094678" })

-- later
window:SetCompact(false) -- text fades in, the window widens
```

## 14. Positioning panels where you want them

```lua
local tab = window:CreateTab({ Name = "Info" })
tab:SetWidth(300, false)
tab.Panel:SetPosition(520, 100)
tab:Open()
```
<img width="794" height="150" alt="image" src="https://github.com/user-attachments/assets/36237aef-5c9b-49bb-9d53-4e53458f54e8" />