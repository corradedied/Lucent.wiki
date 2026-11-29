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

Builds the core window from an options table and returns it. This is the entry point of every Lucent interface.

```lua
local window = Lucent:CreateNavigation({
	Title = "Lucent",
	Subtitle = "My script",
	Logo = nil,
	LogoSize = 40,
	Position = Vector2.new(24, 72),
	Width = 240,
	Compact = false,
	Draggable = true,
	UnlockCursor = true,
	DragSmoothing = 20,
	ToggleKey = Enum.KeyCode.RightShift,
	Visible = true,
	Blur = true,
	BlurSize = 22,
	Theme = { Accent = Color3.fromRGB(104, 196, 255) },
})
```

What it does, in order:

1. Checks that `options` is `nil` or a table (anything else raises an error).
2. Warns about unknown option names (`Lucent: CreateNavigation ignored unknown option "Titel"`), which catches typos.
3. **Destroys the existing navigation window**, if there is one.
4. Applies `options.Theme` to the shared theme, so the window is built with the colors it was asked for.
5. Creates the `ScreenGui` and builds the window. If building fails, the half-built GUI is removed and the original error is rethrown.
6. Stores the window as `Lucent.Navigation` and clears it again when the window's `Destroyed` signal fires.

### `Lucent:GetNavigation() -> Window?`

Returns the current core window, or `nil` before `CreateNavigation` / after it was destroyed.

### `Lucent:Destroy()`

Destroys the navigation window (and every tab) and removes the library's `getgenv().Lucent` entry. Safe to call when no window exists.

## `CreateNavigation` options

Every option is optional.

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `Title` | `string` | `"Lucent"` | Header title. Shown **exactly as given**; it is not forced to capitals. |
| `Subtitle` | `string` | `nil` | Smaller muted text under the title. `nil` or empty hides it. |
| `Logo` | icon source or `false` | `nil` | `nil` = the built-in Lucent mark, `false` = no logo, otherwise any [icon source](Icons-and-Assets). |
| `LogoSize` | `number` | `40` | Logo size in pixels. See the note below about clamping. |
| `Position` | `Vector2` | `Vector2.new(24, 72)` | Pixel position of the core window's top-left corner, measured from the screen's top-left. |
| `Width` | `number` | `240` | Core window width in pixels (used while not compact). |
| `Compact` | `boolean` | `false` | Icons only: just the logo and the tab icons, no text. See [Compact mode](Navigation-Window#compact-mode). |
| `Draggable` | `boolean` | `true` | Whether the **core window** can be dragged by its header. |
| `UnlockCursor` | `boolean` | `true` | Unlock and show the mouse while the menu is open, even in first person or shift lock. |
| `DragSmoothing` | `number` or `false` | `20` | How tightly windows follow the pointer while dragging. Higher is tighter; `0` or `false` drags instantly. Applies to the core window **and** every tab panel. |
| `ToggleKey` | `Enum.KeyCode`, `string` or `false` | `Enum.KeyCode.RightShift` | Hotkey that toggles the menu. A string is a `KeyCode` name (`"Insert"`). `false` disables the hotkey. |
| `Visible` | `boolean` | `true` | Whether the menu starts visible. |
| `Blur` | `boolean` | `true` | Animated background blur while the menu is open. |
| `BlurSize` | `number` | the theme's `BlurSize` (20) | Blur strength override for this window. |
| `Theme` | table | `nil` | Theme keys to apply before the window is built. See [Theming](Theming). |

### Option notes and edge cases

- **`LogoSize`** is used as given when passed to `CreateNavigation`. `window:SetLogoSize` clamps to the range **16 to 96**. Stay inside that range in both places.
- **`ToggleKey` strings** must be valid `Enum.KeyCode` names. A name that does not exist silently falls back to **Right Shift**; it does not warn.
- **`Position`** is not clamped, so a position outside the screen is accepted. Dragging, on the other hand, keeps part of the window reachable. See [Dragging and Placement](Dragging-and-Placement).
- **`Theme` persists.** The values are written to the shared theme, and `Lucent.Theme.Reset()` later restores the **library defaults**, not the values you passed here.
- **Loader settings are not options.** `LocalPath`, `BaseUrl`, `AssetsPath`, `AssetsUrl` and `CacheFolder` belong to the loadstring call. See [Loading Lucent](Loading-Lucent).
- **`Visible = false`** creates the window hidden. Use `window:Show()` or the toggle key to reveal it. No `VisibleChanged` event fires for the initial state.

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
