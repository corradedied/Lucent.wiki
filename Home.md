![Lucent banner](https://github.com/user-attachments/assets/86108d81-5643-4c9b-8c67-d52e664a1d20)

# Lucent Wiki

**Lucent** is a customizable Roblox UI library with a modern **glass / glassmorphism** look, smooth animations, expandable vertical navigation, and independently managed components. It is built for **executor environments** and is organized so every system and element lives in its own small class file instead of one giant script.

> [!NOTE]
> This wiki documents the **current state of the repository**: release **0.3.0** plus the **Unreleased** section of the changelog (the `Label` component). Anything that only exists in unreleased work is tagged **(Unreleased)**.

---

## 30-second tour

```lua
local Lucent = loadstring(game:HttpGet("https://raw.githubusercontent.com/corradedied/Lucent/main/src/init.lua"), "=Lucent")()

local window = Lucent:CreateNavigation({
	Title = "My Script",
	Subtitle = "v1.0",
	ToggleKey = Enum.KeyCode.RightShift,
	Theme = { Accent = Color3.fromRGB(104, 196, 255) },
})

local combat = window:CreateTab({ Name = "Combat", Open = true })
local aim = combat:AddSubTab({ Name = "Aim" })
local visuals = combat:AddSubTab({ Name = "Visuals" })
```

Press **Right Shift** to fade the menu in and out. Click a tab row to open its floating panel, drag panels by their headers, and click a panel header to fold it.

---

## Where to start

| I want to...                                     | Read                                                        |
| ------------------------------------------------ | ----------------------------------------------------------- |
| Get a window on screen                           | [Getting Started](Getting-Started)                          |
| Load Lucent from GitHub or a local folder        | [Loading Lucent](Loading-Lucent)                            |
| Understand how the pieces fit together           | [Core Concepts](Core-Concepts)                              |
| Look up every window option and method           | [Lucent API](Lucent-API), [Navigation Window](Navigation-Window) |
| Add tabs, pages and text                         | [Tabs](Tabs), [Sub-Tabs](Sub-Tabs), [Labels](Labels)       |
| Use icons, logos and custom images               | [Icons and Assets](Icons-and-Assets)                        |
| Change colors, fonts, glass strength, shadows    | [Theming](Theming)                                          |
| Build my own buttons, toggles and rows           | [Building Custom Elements](Building-Custom-Elements)        |
| Avoid the common traps                           | [Edge Cases and Reminders](Edge-Cases-and-Reminders)        |
| Fix something that is not working                | [Troubleshooting](Troubleshooting)                          |
| Upgrade from 0.2.x                               | [Migration Guide](Migration-Guide)                          |

---

## What Lucent has today

- **Core navigation window**: a draggable window with a logo, title, subtitle and a vertical list of tab rows. It can be folded up into its header (**collapsed**) or narrowed to an icons-only strip (**compact**).
- **Tabs**: every tab owns a row in the core window and a floating, draggable **panel**. Rows have a chevron that turns downward while the panel is open.
- **Sub-tabs**: a tab can hold several pages, switched by a strip under the panel header with a glowing underline that grows from the center.
- **Labels (Unreleased)**: animated text with RichText on by default, optional wrapping, and fade/type animations.
- **Animated acrylic background**: a `BlurEffect` plus a dark backdrop tint ease in when the menu opens and out when it closes.
- **Glass surfaces**: panels, tab rows, sub-tabs and option rows share one layered look (fill, sheen, specular edge, rim, shadow, glow).
- **Theme system**: one shared table of colors, transparencies, fonts and sizes. Change a key and the interface re-applies itself live.
- **Icon system**: asset ids, `getcustomasset` results, workspace files, HTTPS URLs, registered names and sprite sheets, with an automatic lettered-badge fallback.
- **Smooth dragging**: windows ease toward the pointer and glide to a stop; the cursor is unlocked while the menu is open.
- **Typed API**: `Lucent.d.luau` gives Luau LSP full autocomplete. See [Type Definitions](Type-Definitions).

## What is coming

Buttons, toggles, sliders, dropdowns, inputs, color pickers, keybinds, dividers, notifications, dialogs, overlays and a settings page are on the [Roadmap](Roadmap). Until they exist you can build your own rows with [Building Custom Elements](Building-Custom-Elements).

---

## Conventions used in this wiki

- Code is **Luau**. You should be comfortable with tables, methods (`obj:Method()`), `function`s, and Roblox `Instance`s.
- `window` is the object returned by `Lucent:CreateNavigation`, `tab` is a tab from `window:CreateTab`, and `subTab` is a page from `tab:AddSubTab`.
- **animate argument**: most methods that change visuals accept a trailing `animate` argument. Pass `false` to snap instead of tween. See [Animation](Animation).
- Callout boxes:

> [!TIP]
> Helpful shortcuts and good habits.

> [!IMPORTANT]
> Things that will bite you if you skip them.

> [!WARNING]
> Behavior that can break your script or leave something behind.

---

**Project links:** [Repository](https://github.com/corradedied/Lucent) · [Roadmap board](https://trello.com/b/gkyggKTa/lucent-glassmorphic-ui-library) · [MIT License](https://github.com/corradedied/Lucent/blob/main/LICENSE)
