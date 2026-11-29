# Getting Started

This page takes you from an empty script to a working Lucent menu in a few minutes.

## Requirements

Lucent is designed for **supported Roblox executor environments**. At minimum you need:

| Need                                  | Why                                                                 |
| ------------------------------------- | ------------------------------------------------------------------- |
| `loadstring`                          | Lucent is loaded as source text                                     |
| `game:HttpGet` **or** `readfile`      | To download the modules from GitHub, or read them from a local folder |
| `gethui` (recommended)                | Safest place to parent the interface; there are fallbacks           |
| `getcustomasset` (recommended)        | Needed for local/downloaded icons and Lucent's own glow, shadow and logo images |
| `writefile` (+ `makefolder`)          | Needed to download images (URL icons, bundled assets) into the workspace |

Everything except `loadstring` and one way to fetch the files is optional: when a function is missing, the library still loads and the feature that depends on it quietly falls back. The full list is on [Executor Compatibility](Executor-Compatibility).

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

### What just happened

1. `loadstring(...)()` ran Lucent's entry file. **Loading creates nothing on screen.** It returns the library table.
2. `Lucent:CreateNavigation({...})` created the `ScreenGui`, built the **core window**, and returned it. Every option is optional.
3. `window:CreateTab({...})` added a row to the core window **and** built a hidden floating panel for that tab. `Open = true` opens the panel right away.
4. The menu is visible by default. Press the toggle key (**Right Shift**) to fade it out and back in.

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

Panels are empty until you put something in them. Lucent currently ships one ready-made element, the **Label (Unreleased)**:

```lua
-- Shows on every page of the tab
combat:CreateLabel('[<font color="rgb(73, 230, 133)">Lucent</font>] RichText works by default: <b>bold</b>, <i>italic</i>')

-- Shows only on the Aim page
aim:CreateLabel("Only visible while the Aim page is selected", true, 13)
```

For everything else (buttons, toggles, rows), build your own from regular Roblox instances and parent them into `tab:GetContainer()` or `subTab:GetContainer()`. The pattern is covered in [Building Custom Elements](Building-Custom-Elements).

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
> - `Open = true` and the initial visibility are applied **during** construction, so listeners you connect afterwards will not hear about them. Read the state with `tab:IsOpen()` and `window:IsVisible()` instead.

## Next steps

- Browse the runnable [`Example.lua`](https://github.com/corradedied/Lucent/blob/main/Example.lua) in the repository root. It demonstrates every option and API that exists today.
- Read [Core Concepts](Core-Concepts) to understand windows, tabs, panels, pages and containers.
- Keep [Edge Cases and Reminders](Edge-Cases-and-Reminders) open while you build.
