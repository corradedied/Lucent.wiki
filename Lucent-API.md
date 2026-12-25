# Lucent API

Everything on the library table returned by `loadstring(...)()`, plus the full list of `CreateNavigation` options.

```lua
local Lucent = loadstring(game:HttpGet("https://raw.githubusercontent.com/corradedied/Lucent/main/src/init.lua"), "=Lucent")()
```

The first run installs Lucent and shows a loading panel; see [Loading Lucent](Loading-Lucent).

## Members

| Member | Type | Description |
| ------ | ---- | ----------- |
| `Version` | `string` | The library's version string. |
| `Theme` | table | Shared colors, transparencies, fonts and sizes. See [Theming](Theming). |
| `Icons` | table | Icon resolver, name registry and the icon object. See [Icons and Assets](Icons-and-Assets). |
| `Animation` | table | Tween presets plus `To`, `Snap`, and `SetText`. See [Animation](Animation). |
| `Glass` | table | `Apply`, `Interactive`, `Chip`, and `FadeDivider` for custom elements. See [Glass and Acrylic](Glass-and-Acrylic). |
| `Effects` | table | `Blur`, `Particles`, and `Depth`: native effects for custom elements. See [Effects](Effects). |
| `Assets` | table | The built-in Lucent images: `Path(name)` is their workspace path, `Get(name)` a content id. See [Icons and Assets](Icons-and-Assets#bundled-images). |
| `Label` | class | `Label.new(parent, config)`. See [Labels](Labels). |
| `Dropdown` | class | `Dropdown.new(parent, config)` and `Dropdown.Divider(title)`. See [Dropdowns](Dropdowns). |
| `DropdownDivider` | function | `Lucent:DropdownDivider(title)`: a divider entry for dropdown `Values`. |
| `KeyPicker` | class | `KeyPicker.new(host, config)`. Toggles, buttons and labels have `:AddKeyPicker(config)`. See [KeyPickers](KeyPickers). |
| `Colorpicker` | class | `Colorpicker.new(host, config)`. Toggles and labels have `:AddColorpicker(config)`, tabs/sub-tabs and boxes add its own row. See [Colorpickers](Colorpickers). |
| `KeybindMenu`, `KeybindFrame` | object, Instance | The floating list of every keybind, made by `CreateNavigation`. See [KeyPickers](KeyPickers#the-keybind-menu). |
| `DependencyBox` | class | `DependencyBox.new(parent, config)`. Tabs/sub-tabs and boxes have `:AddDependencyBox(config)` and every element config takes `DependsOn`. See [Dependency Boxes](Dependency-Boxes). |
| `ToggleKeybindMenu` | function | `Lucent:ToggleKeybindMenu(visible?)` shows or hides the Keybind Menu. |
| `Slider` | class | `Slider.new(parent, config)`. See [Sliders](Sliders). |
| `Input` | class | `Input.new(parent, config)`. See [Inputs](Inputs). |
| `Toggle` | class | `Toggle.new(parent, config)`. See [Toggles](Toggles). |
| `Button` | class | `Button.new(parent, config)`. See [Buttons](Buttons). |
| `SetQuality` / `GetQuality` | function | `Lucent:SetQuality("Low")` or `("High")` enables or disables expensive effects for every window. About 11% fewer UI objects and 7-14% less GPU time in the measured case. See [Performance and Quality](Performance-and-Quality#how-much-does-it-save). |
| `Notify` | function | `Lucent:Notify(config)` shows a notification. Also `SetNotifySide`, `SetNotifyCap`, `SetNotifyPriority` and `SetNotifyCloseMethod` (each with a `Get`) and `ClearNotifications`. `Lucent.Notification` and `Lucent.Notifier` are the class and the manager. See [Notifications](Notifications). |
| `Image` | class | `Image.new(parent, config)`. Tabs/sub-tabs and dependency boxes also have `:AddImage(config)`. See [Images](Images). |
| `Divider` | class | `Divider.new(parent, config)`. See [Dividers](Dividers). |
| `Navigation` | `Window?` | The current core window. `nil` before `CreateNavigation` and after it's destroyed. |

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
> Objects you kept from a destroyed window (tabs/sub-tabs, labels, dividers) are dead. Don't reuse them after the window is replaced or destroyed. Connect to `window.Destroyed` if you need to react.

## Reading state

```lua
local window = Lucent:GetNavigation()
if window then
	print(window:IsVisible(), window:IsCompact(), #window:GetTabs())
end
```
