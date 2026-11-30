# Theming

Every color, transparency, font and size Lucent uses is in **one shared theme**. Components read from it and listen for changes, so you can restyle the interface **while it's running**.

![Theme variants](https://github.com/user-attachments/assets/590a9441-4f01-447f-bdde-abf4cd7889a5)

## The Theme API

```lua
local Theme = Lucent.Theme

Theme.Get("Accent")                                   --> Color3
Theme.Set("Accent", Color3.fromRGB(255, 120, 170))    -- one key
Theme.Apply({ TextSize = 15, ShadowTransparency = 1 }) -- several keys at once
Theme.Reset()                                         -- back to the library defaults

Theme.Changed:Connect(function(key, value)
	print("theme changed:", key, value)
end)
```

| Member | Description |
| ------ | ----------- |
| `Get(key)` | Current value of a key. |
| `Set(key, value)` | Sets a key. Does nothing if the value is unchanged; otherwise fires `Changed(key, value)`. |
| `Apply(table)` | `Set` for every entry in the table. |
| `Reset()` | Restores **every key to its value when the library loaded**. |
| `Changed` | Signal fired with `(key, value)` after each change. |
| `Layout` | Table of layout metrics (see [below](#layout-metrics)). |

You can also pass `Theme = { ... }` to `CreateNavigation`; it is applied before the window is built.

## Theme keys

### Colors and surfaces

| Key | Default | Description |
| --- | ------- | ----------- |
| `Accent` | `(104, 196, 255)` | Highlight color: open tabs, selected sub-tabs, underline, glows, logo halo, accent bloom on panels. |
| `Surface` | `(14, 17, 24)` | Panel body color. |
| `SurfaceTransparency` | `0.5` | Panel body transparency. How much of the blurred game shows through. |
| `Text` | `(240, 243, 248)` | Main text color. |
| `TextMuted` | `(150, 158, 174)` | Secondary text: subtitles, inactive sub-tabs, arrows. |
| `Highlight` | white | Base color of the glass panes and their rims. |
| `StrokeColor` | white | Panel rim and divider color. |
| `StrokeTransparency` | `0.45` | Panel rim transparency (a gradient fades it from the top-left corner). |
| `DividerTransparency` | `0.86` | Divider lines under headers. |

### Panel glass layers

| Key | Default | Description |
| --- | ------- | ----------- |
| `SheenTransparency` | `0.9` | Light that pools at the top-left of every panel. |
| `TintTransparency` | `0.9` | Accent bloom in the bottom-right of every panel. `1` disables. |
| `SpecularTransparency` | `0.55` | Bright line along the top edge of every panel. `1` disables. |

### Glass panes (tab rows, sub-tabs, option rows, chips)

| Key | Default | Description |
| --- | ------- | ----------- |
| `GlassTransparency` | `0.92` | Pane fill at rest. |
| `GlassHoverTransparency` | `0.84` | Pane fill on hover. |
| `GlassPressTransparency` | `0.76` | Pane fill while pressed. |
| `GlassRimTransparency` | `0.6` | The 1 px edge of the pane (before its fade). |
| `GlassSheenTransparency` | `0.9` | Top-lit gradient inside the pane. |
| `GlassInsetColor` | black | Darker "wells" such as chips and keybind badges. |
| `GlassInsetTransparency` | `0.5` | Transparency of those wells. |
| `HoverTransparency` | `0.93` | Flat hover fill for custom elements (built-in glass uses the `Glass*` keys). |
| `PressTransparency` | `0.88` | Flat pressed fill for custom elements. |

![Glass strength](https://github.com/user-attachments/assets/de14b455-02a2-4ad3-936d-c6309bd86a59)

### Text

| Key | Default | Description |
| --- | ------- | ----------- |
| `TextSize` | `14` | Base size for tab names, panel titles and similar text. |
| `Font` | `Enum.Font.GothamMedium` | Regular font. |
| `FontBold` | `Enum.Font.GothamBold` | Bold font (window title, chips). |

### Blur and backdrop

| Key | Default | Description |
| --- | ------- | ----------- |
| `BlurSize` | `20` | Background blur strength while the menu is open (0 to 56). |
| `BackdropColor` | `(5, 7, 12)` | Tint laid over the game while the menu is open. |
| `BackdropTransparency` | `0.72` | Tint transparency. `1` disables the tint. |

### Shadows and glow

| Key | Default | Description |
| --- | ------- | ----------- |
| `ShadowColor` | black | Drop shadow behind every panel. |
| `ShadowTransparency` | `0.55` | `1` disables the shadows. |
| `ShadowSize` | `0.8` | Blur radius multiplier. |
| `ShadowOffset` | `8` | Pixels the shadow sits below the panel. |
| `GlowTransparency` | `0.55` | Glow behind the sub-tab underline and the open-tab indicator. `1` disables. |

## What each key affects

| Key group | Updates automatically in |
| --------- | --------------- |
| `Accent` | Panel bloom, logo and halo, open tab rows, indicator, sub-tab underline and glow, accent glass |
| `Surface*`, `Stroke*`, `Sheen*`, `Tint*`, `Specular*` | Every panel (animated) |
| `Glass*`, `Highlight` | Tab rows, sub-tabs, option rows, chips |
| `Text`, `TextMuted` | Titles, tab names, sub-tabs, chips, labels |
| `Font`, `FontBold` | Tab names, panel titles, sub-tab text, subtitle (`Font`), window title and chips (`FontBold`), labels (`Font`) |
| `TextSize` | Tab names, panel titles, sub-tab text (one smaller) and chips (three smaller) |
| `BlurSize`, `Backdrop*` | The blur and backdrop (while the menu is open) |
| `Shadow*` | Drop shadows |
| `GlowTransparency` | Glows that are currently showing |

> [!NOTE]
> The core window **title and subtitle** use fixed sizes from the layout metrics, and **labels** use the size you give them, so `TextSize` does not change those.

## Examples

```lua
-- A pink accent
Theme.Set("Accent", Color3.fromRGB(255, 120, 170))

-- Frostier glass
Theme.Apply({ GlassTransparency = 0.85, GlassHoverTransparency = 0.75, GlassPressTransparency = 0.65 })

-- More of the game showing through
Theme.Set("SurfaceTransparency", 0.7)

-- Flat look: no shadows, no glows, no backdrop tint
Theme.Apply({ ShadowTransparency = 1, GlowTransparency = 1, BackdropTransparency = 1 })

-- Different fonts
Theme.Apply({ Font = Enum.Font.Code, FontBold = Enum.Font.Code })
```

## Layout metrics

`Theme.Layout` holds sizes used when components are **built**.

| Key | Default | Meaning |
| --- | ------- | ------- |
| `PanelWidth` | `240` | Default width of panels and the core window |
| `HeaderHeight` | `44` | Header height |
| `RowHeight` | `38` | Tab row height |
| `Padding` | `6` | Padding around lists |
| `Gap` | `14` | Spacing between panels when first placed |
| `Corner` | `12` | Panel corner radius |
| `RowCorner` | `8` | Row/pane corner radius |
| `RimBleedX`, `RimBleedY` | `2`, `1` | Spare room so glass rims are not clipped |
| `IconSize` | `18` | Default icon size |
| `LogoSize` | `40` | Default logo size |
| `TitleSize`, `SubtitleSize` | `15`, `12` | Core window title and subtitle sizes |

> [!WARNING]
> Layout values don't update automatically. Changing them does not fire `Changed` and does not resize anything that already exists. If you adjust one (e.g. `Theme.Layout.PanelWidth`), do it **before** calling `CreateNavigation`.

## Edge cases and reminders

> [!IMPORTANT]
> - **Keys are not validated.** `Theme.Set("Acent", ...)` quietly creates a new key that nothing reads. Unknown names are only reported for `CreateNavigation` *options*, not for theme keys. The `Lucent.d.luau` types catch typos in your editor (see [Type Definitions](Type-Definitions)).
> - **`Reset()` restores library defaults.** It does **not** go back to the `Theme` table you passed to `CreateNavigation`.
> - **The theme outlives the window.** Values stay set when you destroy and recreate the window in the same loaded library. Re-executing your script loads a fresh library with default values.
> - **Your `Theme.Changed` connections are yours.** Disconnect them when you are done (see [Events and Signals](Events-and-Signals)).
> - **Transparency of `1` is the "off" switch** for `TintTransparency`, `SpecularTransparency`, `BackdropTransparency`, `ShadowTransparency` and `GlowTransparency`.
> - **`HoverTransparency` and `PressTransparency`** are provided for your own flat elements; the built-in glass uses the `Glass*` keys.
> - **Divider changes on panels** are picked up the next time a panel is folded or unfolded; the core window's divider updates immediately.
