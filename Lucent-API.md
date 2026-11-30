# Lucent API

Everything on the library table returned by `loadstring(...)()`, plus the full list of `CreateNavigation` options.

```lua
local Lucent = loadstring(game:HttpGet("https://raw.githubusercontent.com/corradedied/Lucent/main/src/init.lua"), "=Lucent")()
```

## Members

| Member | Type | Description |
| ------ | ---- | ----------- |
| `Version` | `string` | The library's version string. |
| `Theme` | table | Shared colors, transparencies, fonts and sizes. See [Theming](Theming). |
| `Icons` | table | Icon resolver, name registry and the icon object. See [Icons and Assets](Icons-and-Assets). |
| `Animation` | table | Tween presets plus `To`, `Snap` and `SetText`. See [Animation](Animation). |
| `Glass` | table | `Apply`, `Interactive`, `Chip` and `FadeDivider` for custom elements. See [Glass and Acrylic](Glass-and-Acrylic). |
| `Label` **(Unreleased)** | class | `Label.new(parent, text, wrap, size, visible)`. See [Labels](Labels). |
| `Navigation` | `Window?` | The current core window; `nil` before `CreateNavigation` and after it is destroyed. |

## Methods

### `Lucent:CreateNavigation(options?) -> Window`

Builds the core window from an optional options table and returns it. This is the entry point of every Lucent interface.

```lua
local window = Lucent:CreateNavigation({ Title = "My Script", Theme = { Accent = Color3.fromRGB(104, 196, 255) } })
```

Every option, its default, the method that changes it later, and what construction does step by step are documented on [Navigation Window](Navigation-Window#creating-the-window).

### `Lucent:GetNavigation() -> Window?`

Returns the current core window, or `nil` before `CreateNavigation` / after it was destroyed.

### `Lucent:Destroy()`

Destroys the navigation window (and every tab) and removes the library's `getgenv().Lucent` entry. Safe to call when no window exists.

## Replacing and destroying

```lua
local first = Lucent:CreateNavigation({ Title = "One" })
local second = Lucent:CreateNavigation({ Title = "Two" }) -- `first` is destroyed

print(Lucent.Navigation == second) --> true
```

> [!IMPORTANT]
> Objects you kept from a destroyed window (tabs, sub-tabs, labels) are dead. Do not reuse them after the window is replaced or destroyed. Connect to `window.Destroyed` if you need to react.

## Reading state

```lua
local window = Lucent:GetNavigation()
if window then
	print(window:IsVisible(), window:IsCompact(), #window:GetTabs())
end
```
