![Lucent banner](https://github.com/user-attachments/assets/3101db32-3e6c-4a37-b575-be4cd79cbebd)

# Lucent Wiki

**Lucent** is a customizable Roblox UI library with a modern **glass / glassmorphism** look, smooth animations, expandable vertical navigation, and independently managed components. It is built for **executor environments** and is organized so every system and element has its own small class file instead of one giant script.

---

## Tour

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
| Understand first-run install, the loading panel and dev mode | [Loading Lucent](Loading-Lucent)                |
| Understand how the pieces fit together           | [Core Concepts](Core-Concepts)                              |
| Look up every window option and method           | [Navigation Window](Navigation-Window), [Lucent API](Lucent-API) |
| Add tabs, pages and text                         | [Tabs](Tabs), [Sub-Tabs](Sub-Tabs), [Labels](Labels), [Buttons](Buttons), [Toggles](Toggles), [Inputs](Inputs), [Sliders](Sliders), [Dropdowns](Dropdowns), [KeyPickers](KeyPickers), [Colorpickers](Colorpickers), [Dependency Boxes](Dependency-Boxes), [Dividers](Dividers), [Images](Images), [Notifications](Notifications), [Dialogs](Dialogs), [Settings](Settings), [Search](Search) |
| Use icons, logos and custom images               | [Icons and Assets](Icons-and-Assets)                        |
| Change colors, fonts, glass strength, shadows    | [Theming](Theming)                                          |
| Use the blur and particles on my own frames | [Effects](Effects)                                      |
| Build my own buttons, toggles and rows           | [Building Custom Elements](Building-Custom-Elements)        |
| Avoid the common traps                           | [Edge Cases and Reminders](Edge-Cases-and-Reminders)        |
| Fix something that is not working                | [Troubleshooting](Troubleshooting)                          |

---

## What Lucent has today

- **Core navigation window**: a draggable window with a logo, title, subtitle and a vertical list of tab rows. It can be folded up into its header (**collapsed**) or narrowed to an icons-only strip (**compact**).
- **Tabs**: every tab owns a row in the core window and a draggable **panel**. Rows have a chevron that turns downward while the panel is open.
- **Sub-tabs**: a tab can hold several pages, switched by a strip under the panel header with a glowing underline that grows from the center.
- **Buttons**: glass buttons built from a settings table, with ripples, tooltips, Safety, icons and sub buttons.
- **Toggles**: glass switches and checkboxes built from a settings table, with `OnChanged`, tooltips and `Dangerous`/`Disabled` states.
- **Dropdowns**: lists of values with search, multi-select, drag select, dividers, disabled values, images and player/team sources.
- **Sliders**: draggable numeric settings with `Step`, `Prefix`/`Suffix`, typed input, `OnChanged` and a compact mode.
- **Dependency Boxes**: invisible containers that reveal elements only while other elements are in a given state (a toggle on, a dropdown value, a slider range...).
- **KeyPickers**: key badges chained onto toggles, buttons and labels with Hold / Always / Toggle / Press modes, plus a floating Keybind Menu.
- **Colorpickers**: color swatches chained onto toggles and labels, with a resizable picking dialog, optional transparency, and a double-click rainbow that stays in sync across pickers.
- **Inputs**: glass text boxes with input modes, limits, `OnChanged`, and a numeric stepper that shares its row with a button.
- **Labels**: animated text with RichText on by default, optional wrapping, and fade/type animations.
- **Dividers**: a purely visual glass separator with optional centered text and margin spacing.
- **Notifications**: timed and persistent toasts with a queue, a cap, four corners, priorities and a choice of how they are closed (a button or a click).
- **Dialogs**: modal overlays with a title, a description, any elements and a row of footer buttons (variants, ordering, a `WaitTime` progress bar).
- **Settings**: a gear on a toggle, label, button, input or dropdown that opens a floating box of more elements.
- **Search**: a global fuzzy search bar that finds any option by name and flashes it with a glowing spotlight when you jump to it.
- **Images**: a static picture (asset, link or custom asset) with tint, transparency, cropping, scaling and a height.
- **Settings tables**: every element is created from a table, for example `tab:AddButton({ Text = "Go", Func = go })`, so options are named and optional.
- **Tooltips**: elements with a `Tooltip` setting show a small glass label next to the cursor after a short hover.
- **Acrylic background**: a blur and a dark backdrop tint ease in when the menu opens and out when it closes.
- **Native effects**: panels are ready for Roblox's `UIBlur`, faint `ParticleEmitter2D` dust drifts in notifications and dialogs, and inset `UIShadow`s give elements depth. See [Effects](Effects).
- **Glass surfaces**: panels, tab rows, sub-tabs and option rows share one layered look (fill, sheen, specular edge, rim, shadow, glow).
- **Theme system**: one shared table of colors, transparencies, fonts and sizes. Change a key and the interface re-applies itself instantly.
- **Icon system**: asset ids, `getcustomasset` results, workspace files, HTTPS URLs, registered names and sprite sheets, with an automatic lettered-badge fallback.
- **Smooth dragging**: windows ease toward the pointer and come to a stop; the cursor is unlocked while the menu is open.
- **Typed API**: `Lucent.d.luau` gives Luau LSP full autocomplete. See [Type Definitions](Type-Definitions).

---

## Inspirations

Lucent is its own project, with its own design and its own code. The work below inspired it, but Lucent is not a copy, fork, or port of any of it, and it isn't affiliated with or endorsed by the people and companies named here.

- [Vape V4 for Roblox](https://7granddadpgn.github.io/) by @7granddad
- [Vape V4 for Minecraft](http://vape.gg/) by Manthe (Manthe Industries, LLC)
- [Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/liquid-glass) by [Apple Inc.](https://www.apple.com/), with design led by [Alan Dye](https://en.wikipedia.org/wiki/Alan_Dye)
- [Obsidian](https://github.com/deividcomsono/Obsidian) by [@deividcomsono](https://github.com/deividcomsono/) and [mstudio45](https://mstudio45.com/)
- [Cascade](https://cascadeui.github.io/Cascade/) by [@biggaboy212](https://github.com/biggaboy212)
- [Linoria](https://github.com/violin-suzutsuki/LinoriaLib/tree/main) by [@violin-suzutsuki](https://github.com/violin-suzutsuki/)
- The [Rule of Modularity](https://www.catb.org/~esr/writings/taoup/html/) from *The Art of Unix Programming* by Eric S. Raymond

See [Inspirations](Inspirations) for how Lucent follows the Rule of Modularity.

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
