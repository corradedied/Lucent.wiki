# Core Concepts

A short tour of how Lucent is put together. Read this once and the rest of the wiki will make sense.

## The big picture

```text
ScreenGui                       (one, created by Lucent:CreateNavigation)
├── Backdrop                    dark tint that fades in with the menu
├── Core window                 the "navigation": header + vertical list of tab rows
│   └── Tab row (xN)            icon, name, chevron
└── Tab panel (xN)              one floating, draggable panel per tab
    ├── Header                  icon, title, chevron (click = fold, drag = move)
    └── Body
        └── Content             <- tab:GetContainer()
            ├── Sub-tab strip   only when the tab has sub-tabs
            ├── Your elements   shown on every page
            └── Page (xN)       <- subTab:GetContainer(), one visible at a time
```

- The **core window** (`Window`) is the always-present vertical list. It lists every tab and owns menu visibility, blur and cursor handling.
- A **tab** (`Tab`) links one **row** in the core window to one **panel** that floats elsewhere on screen.
- A **sub-tab** (`SubTab`) is a page inside a panel. Only one page shows at a time.
- A **container** is the Roblox `Frame` you parent your elements into. Tabs and sub-tabs each expose one with `GetContainer()`.

## Four kinds of "visible"

Lucent separates several states that are easy to mix up:

| State                    | Controlled by                                    | Effect |
| ------------------------ | ------------------------------------------------ | ------ |
| **Menu visible**         | `window:Show()`, `Hide()`, `Toggle()`, toggle key | Fades the core window **and** all open panels, eases the blur in or out, unlocks or releases the cursor. |
| **Tab open**             | `tab:Open()`, `Close()`, clicking the row        | The panel is *logically* open. It is only created while the menu is also visible. |
| **Panel folded**         | `tab.Panel:SetCollapsed(true)`, clicking the panel header | The panel body folds up into its header. |
| **Core window collapsed**| `window:SetCollapsed(true)`                      | The tab list folds up into the core window header. |

There is also **compact mode** (`window:SetCompact(true)`): the core window shows icons only and narrows. It is a layout change, not a visibility change.

> [!TIP]
> Opening a tab while the menu is hidden is fine. `tab:IsOpen()` becomes `true`, and the panel appears the next time the menu is shown.

## Modules and the loader

Every file under `src/` is a Luau chunk that receives a single argument, `import`:

```lua
local import = ...
local Theme = import("Systems/Theme")
```

- `import("Folder/File")` loads `src/Folder/File.lua` once and caches the result.
- Modules return a table or class (`Class.new(...)`).
- **Circular imports are not supported.** A module is cached only after it finishes running, so two modules importing each other would loop forever.

See [Contributing](Contributing) for the conventions used by the codebase.

## What is public

The library table you get from `loadstring(...)()` exposes only these members:

| Member                         | What it is |
| ------------------------------ | ---------- |
| `Lucent:CreateNavigation(opts)`| Builds the core window and returns it |
| `Lucent:GetNavigation()` / `Lucent.Navigation` | The current core window, or `nil` |
| `Lucent:Destroy()`             | Removes the window and unregisters the library |
| `Lucent.Theme`                 | Shared theme values: see [Theming](Theming) |
| `Lucent.Icons`                 | Icon resolver, registry and icon objects: see [Icons and Assets](Icons-and-Assets) |
| `Lucent.Animation`             | Tween presets and helpers: see [Animation](Animation) |
| `Lucent.Glass`                 | Glass surfaces for custom elements: see [Glass and Acrylic](Glass-and-Acrylic) |
| `Lucent.Label`| The label class: see [Labels](Labels) |
| `Lucent.Divider`| The divider class: see [Dividers](Dividers) |
| `Lucent.Version`               | The library's version string |

Internal systems (`Acrylic`, `Draggable`, `Cursor`, `Signal`, `Janitor`, `Container`, `Files`, `Config`, and so on) are **not** exported. You reach their effects through windows, tabs and the members above.

## Shared state

- **Theme is global to the loaded library.** Every component reads from it and listens to `Theme.Changed`. Values you set persist for as long as the library stays loaded, even if you destroy and recreate the window. Re-executing the script loads a fresh copy with default values.
- **Animation bookkeeping is global.** Starting a tween on a property cancels any tween already running on that same property of that same instance.

## Ownership and cleanup

Lucent objects own what they create and clean up after themselves using an internal **Janitor** (a list of connections, instances and callbacks cleaned together):

- Destroying a **window** destroys its tabs, panels, blur, cursor handling, connections, and its `ScreenGui`.
- Connections to `UserInputService`, `RunService` and the theme, running tweens and delayed calls are all released with the object that made them. The tooltip, a notification and a dialog also stop their own tweens when they go away.
- A cleanup step that errors is reported with a warning and doesn't stop the rest of the cleanup.
- Removing a **tab** destroys its row, its panel, and every sub-tab and element inside.
- Removing a **sub-tab** destroys its button and page and everything on the page.
- A **label** or **divider** whose parent is destroyed releases itself automatically.

> [!WARNING]
> Anything **you** create (extra connections, tweens, instances parented outside Lucent containers, listeners on `Lucent.Theme.Changed`) is yours to clean up. Hook the `Destroying` event of your element, or the window's `Destroyed` signal. See [Building Custom Elements](Building-Custom-Elements#cleaning-up).

## Names you will see in Dex

Lucent names its instances so they are easy to find while debugging:

| Instance        | Name |
| --------------- | ---- |
| Screen GUI      | a random 12-letter name |
| Blur effect (in `Lighting`) | a random 10-letter name |
| Core window     | `Core` |
| Tab row         | `Tab_<TabName>` |
| Tab panel       | `Panel_<TabName>` |
| Sub-tab button  | `SubTab_<Name>` |
| Sub-tab page    | `Page_<Name>` |
| Label           | `Label` |
| Divider         | `Divider` |

## Designed for executors

Lucent assumes an executor environment: it prefers `gethui`, uses `cloneref` on services when available, reads and writes workspace files, and downloads images over HTTP. See [Executor Compatibility](Executor-Compatibility).
