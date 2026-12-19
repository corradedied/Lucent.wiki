# Building Custom Elements

<img width="1262" height="569" alt="image" src="https://github.com/user-attachments/assets/72869d01-b5dc-42e6-b851-837f4fa7d03b" />

Lucent allows you to build your own components with regular Roblox instances. Tabs/sub-tabs were designed for this: `GetContainer()` return the frame you can build in, and `Lucent.Glass`, `Lucent.Theme`, `Lucent.Animation` and `Lucent.Icons` give your element the same look and feel.

## The rules of the container

`tab:GetContainer()` and `subTab:GetContainer()` return frames that:

- list their children **vertically** (`UIListLayout`, sorted by `LayoutOrder`, 4 px apart),
- are **as wide as the panel minus padding** (6 px on each side),
- **grow automatically** in height, and the panel follows with an eased resize,
- **clip** their content (panels are `CanvasGroup`s).

So an element normally:

1. is a `GuiObject` with `Size = UDim2.new(1, 0, 0, <height>)`,
2. is parented to a container,
3. leaves `LayoutOrder` at `0` (or any number between `0` and a few thousand; sub-tab pages sort from 1,000,000 up and the strip uses `-1`).

## A clickable glass row

```lua
local Theme = Lucent.Theme
local Glass = Lucent.Glass

local function createButton(container, text, callback)
	local button = Instance.new("TextButton")
	button.Name = "Button"
	button.Size = UDim2.new(1, 0, 0, 30)
	button.AutoButtonColor = false
	button.FontFace = Theme.Get("Font")
	button.Text = text
	button.TextSize = 13
	button.TextColor3 = Theme.Get("Text")
	button.TextXAlignment = Enum.TextXAlignment.Left
	button.Parent = container

	local padding = Instance.new("UIPadding")
	padding.PaddingLeft = UDim.new(0, 10)
	padding.Parent = button

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, Theme.Layout.RowCorner)
	corner.Parent = button

	Glass.Interactive(button) -- translucent fill, sheen, rim, hover and press states

	button.Activated:Connect(function()
		callback(button)
	end)

	return button
end

createButton(tab:GetContainer(), "Reset theme", function()
	Lucent.Theme.Reset()
end)
```

## A toggle with an accent state

```lua
local function createToggle(container, text, default, callback)
	local state = default == true

	local button = Instance.new("TextButton")
	button.Name = "Toggle"
	button.Size = UDim2.new(1, 0, 0, 30)
	button.AutoButtonColor = false
	button.FontFace = Theme.Get("Font")
	button.Text = text
	button.TextSize = 13
	button.TextColor3 = Theme.Get("Text")
	button.TextXAlignment = Enum.TextXAlignment.Left
	button.Parent = container

	local padding = Instance.new("UIPadding")
	padding.PaddingLeft = UDim.new(0, 10)
	padding.Parent = button

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, Theme.Layout.RowCorner)
	corner.Parent = button

	-- Accent = true: the active state becomes accent-colored glass
	local glass = Glass.Interactive(button, { Accent = true, Active = state })

	button.Activated:Connect(function()
		state = not state
		glass:SetActive(state)
		callback(state)
	end)

	return {
		Button = button,
		Get = function() return state end,
		Set = function(value)
			state = value and true or false
			glass:SetActive(state)
		end,
	}
end

local godMode = createToggle(combat:GetContainer(), "Enabled", false, function(on)
	print("enabled:", on)
end)
```

## A row with a keybind badge

```lua
local row = createButton(tab:GetContainer(), "Cycle toggle key", function() end)
local _, _, keyLabel = Glass.Chip(row, "RIGHTSHIFT", {
	AnchorPoint = Vector2.new(1, 0.5),
	Position = UDim2.new(1, -8, 0.5, 0),
})

-- later
Lucent.Animation.SetText(keyLabel, "INSERT")
```

## Following the theme

Components stay in sync by listening to `Theme.Changed`:

```lua
local connection = Theme.Changed:Connect(function(key)
	if key == "Text" then
		Lucent.Animation.To(button, "Smooth", { TextColor3 = Theme.Get("Text") })
	elseif key == "Font" then
		button.FontFace = Theme.Get("Font")
	end
end)
```

Glass already follows the `Glass*`, `Accent` and `Highlight` keys on its own; you only handle the keys your own parts use.

## Cleaning up

Everything you connect is yours to disconnect. The simplest pattern is to tie it to the instance:

```lua
local connection = Theme.Changed:Connect(function(key) --[[ ... ]] end)
button.Destroying:Connect(function()
	connection:Disconnect()
end)
```

When a tab, sub-tab or window is destroyed, instances inside its containers are destroyed with it, so `Destroying` fires and your cleanup runs. Listeners on **`Lucent.Theme.Changed`** are the most important ones to clean, because the theme outlives the window.

## Using Lucent's own animation helpers

```lua
local Animation = Lucent.Animation
Animation.To(button, "Fast", { BackgroundTransparency = 0.5 })
Animation.Snap(button, { TextTransparency = 0 })
Animation.SetText(button, "New text")
```

Details are on [Animation](Animation).

## Checklist for a well-created element

- [ ] Parented to `GetContainer()` with a full-width `Size`.
- [ ] `Glass.Apply`/`Glass.Interactive` used on a plain `GuiObject` (no own `UIListLayout`), and background properties left to Glass.
- [ ] `AutoButtonColor = false` on buttons.
- [ ] Colors, fonts and sizes read from `Theme`, and `Theme.Changed` handled for the keys you use.
- [ ] Connections disconnected when the element is destroyed.
- [ ] Stays inside the panel (content is clipped).
- [ ] State changes use `Animation.To` / `Animation.Snap` so tweens never conflict.
- [ ] Height changes are fine: the panel updates automatically.

> [!TIP]
> Want your element to become a built-in component? Follow the steps in [Contributing](Contributing#adding-a-new-element). `Label` is the reference example.
