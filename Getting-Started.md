# Getting Started

This page takes you from an empty script to a working Lucent menu in a few minutes.

## Requirements

Lucent is designed for **supported Roblox executor environments**. At minimum you need:

| Need                                  | Why                                                                 |
| ------------------------------------- | ------------------------------------------------------------------- |
| `loadstring`                          | Lucent is loaded as source text                                     |
| `game:HttpGet`                        | To download Lucent the first time (and when it updates)             |
| `readfile`, `writefile`, `isfile`, `makefolder`, `isfolder` | So Lucent can install itself and load from disk afterwards |
| `gethui` (recommended)                | Safest place to parent the interface; there are fallbacks           |
| `getcustomasset` (recommended)        | Needed for local/downloaded icons and Lucent's own glow, shadow and logo images |

Everything except `loadstring` and `HttpGet` is optional. When a function is missing, the library still loads and the feature that depends on it quietly falls back. Without the file functions, Lucent downloads its modules on every load. The full list is on [Executor Compatibility](Executor-Compatibility).

## Your first window

```lua
local Lucent = loadstring(game:HttpGet("https://raw.githubusercontent.com/corradedied/Lucent/main/src/init.lua"), "=Lucent")()

local window = Lucent:CreateNavigation({
	Title = "My Script",
	Subtitle = "v1.0",
	ToggleKey = Enum.KeyCode.RightShift,
})

local combat = window:CreateTab({ Name = "Combat", Open = true })
local misc = window:CreateTab({ Name = "Misc" })
```

### What this does

1. `loadstring(...)()` runs Lucent's entry/loader file. **The first time, it also installs Lucent**: a loading panel at the top of the screen shows the files being downloaded into the `LucentLib` workspace folder, and every later run loads from that folder. Other than that panel, **loading creates nothing on screen.** It returns the library table. See [Loading Lucent](Loading-Lucent).
2. `Lucent:CreateNavigation({...})` creates the `ScreenGui`, builds the **core window**, and returns it. Every option is optional.
3. `window:CreateTab({...})` adds a row to the core window **and** builds a hidden panel for that tab. `Open = true` opens the panel right away.
4. The menu is made visible by default. The toggle key (**Right Shift**) can be used to fade it out and back in.

## Using the interface

- **Click a tab row** to open or close its panel. The arrow on the row turns downward while the panel is open.
- **Drag the core window** by its header (logo and title area).
- **Drag a panel** by its header. A short click (less than 4 pixels of movement) on the header **folds or unfolds** the panel instead.
- **Press the toggle key** to hide or show the whole menu. Panels keep their open/folded state while the menu is hidden.

## Adding pages

A tab can hold several pages. Add sub-tabs and a strip appears under the panel header:

```lua
local aim = combat:AddSubTab({ Name = "Aim" })
local visuals = combat:AddSubTab({ Name = "Visuals" })

combat:SelectSubTab("Visuals") -- or visuals:Select()
```

The first sub-tab is selected automatically. See [Sub-Tabs](Sub-Tabs).

## Adding content

Panels are empty until you put something in them.

```lua
-- Shows on every page of the tab
combat:AddLabel({ Text = '[<font color="rgb(73, 230, 133)">Lucent</font>] RichText works by default: <b>bold</b>, <i>italic</i>' })

-- Shows only on the Aim page
aim:AddLabel({ Text = "Only visible while the Aim page is selected", Size = 13 })

-- A divider separates elements; give it text and spacing if you like
aim:AddDivider({ Text = "Movement", Margin = 6 })
```

For custom elements, build your own from regular Roblox instances and parent them into `tab:GetContainer()` or `subTab:GetContainer()`. The pattern is covered in [Building Custom Elements](Building-Custom-Elements).

## Choosing a look

Pass a `Theme` table to `CreateNavigation`, or change keys any time:

```lua
Lucent.Theme.Set("Accent", Color3.fromRGB(255, 120, 170))
Lucent.Theme.Apply({ SurfaceTransparency = 0.35, ShadowTransparency = 1 }) -- shadows off
```

Every key is listed on [Theming](Theming).

## Cleaning up

```lua
Lucent:Destroy() -- removes the window and every tab, restores the cursor, removes the blur
```

Re-running your script is also safe: loading Lucent again automatically destroys the previous instance first. See [Loading Lucent](Loading-Lucent#re-executing-your-script).

## Quick reminders

> [!IMPORTANT]
> - There is **one navigation window at a time**. Calling `CreateNavigation` again replaces the previous one (and all of its tabs).
> - Give your own icon image files **unique names** (for example `prism_logo.png`), not generic ones like `logo.png`. See [Icons and Assets](Icons-and-Assets#naming-your-own-icon-files).
> - `Open = true` and the initial visibility are applied **during** construction, so listeners you connect afterwards will not be affected. Read the state with `tab:IsOpen()` and `window:IsVisible()` instead.

## Next steps

- Browse the runnable [`Example.lua`](https://github.com/corradedied/Lucent/blob/main/Example.lua) in the repository root. It demonstrates every option and API that exists today.
- Read [Core Concepts](Core-Concepts) to understand windows, tabs, panels, pages and containers.
- Keep [Edge Cases and Reminders](Edge-Cases-and-Reminders) open while you build.
