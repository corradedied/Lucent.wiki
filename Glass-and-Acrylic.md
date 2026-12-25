# Glass and Acrylic

Lucent builds its frosted look from **thin layers** stacked on translucent frames, and Roblox's native [`UIBlur` and `ParticleEmitter2D`](Effects). This page explains the layers and the public `Lucent.Glass` helpers you can use on your own elements. Apple's Liquid Glass is one of the [inspirations](Inspirations) for the look. The layers described here are Lucent's own.

![Full window](https://github.com/user-attachments/assets/8495bf1a-b0ea-4204-a8ed-9a4311683084)

## Acrylic panels

Every panel (the core window and each tab panel) is a `CanvasGroup`, which lets the whole panel fade as one piece. It is built from these layers, all configured by [theme keys](Theming):

| Layer | Theme key | What it looks like |
| ----- | --------- | ------------------ |
| Blur | `BlurStrength`, `BlurColor`, `BlurTransparency` | A `UIBlur` that puts what is behind the panel out of focus ([not drawn in live games yet](Effects#uiblur-is-not-live-yet)) |
| Fill | `Surface`, `SurfaceTransparency` | Translucent body; the blurred game shows through |
| Sheen | `SheenTransparency` | White light pooling in the top-left corner |
| Tint | `TintTransparency`, `Accent` | A faint accent bloom in the bottom-right corner |
| Specular | `SpecularTransparency` | A bright line along the top edge |
| Rim | `StrokeColor`, `StrokeTransparency` | 1 px border, bright at the top-left and fading away |
| Shadow | `Shadow*` | Soft shadow sitting below the panel |

The background blur and dark backdrop that sit behind all panels are described on [Menu Visibility, Blur and Cursor](Menu-Visibility-Blur-and-Cursor).

> [!NOTE]
> Panels are created internally (`Acrylic` is not exported on the `Lucent` table). You get panels by creating tabs, and you style them through the theme.

### Things to know

- **Content is clipped to the panel**, because `CanvasGroup` clips its children. Popups that need to overflow a panel (e.g. future dropdowns) cannot extend past its edges.
- **The shadow is a separate image** that follows the panel's position, size, layer, visibility and fade. It's created from `lucent_glow.png`, so it needs `getcustomasset` (see [Icons and Assets](Icons-and-Assets#bundled-images)).
- **The rim fades with the panel.** A `UIStroke` on a `CanvasGroup` is not affected by the group's transparency, so Lucent keeps them in sync itself.

## `Lucent.Glass`

`Glass` makes any `GuiObject` look like a pane of glass and gives it hover, pressed and active states. It's what tab rows, sub-tabs and option rows use.

Each pane is built from:

- **fill**: a translucent tint whose transparency follows the state
- **sheen**: a top-lit gradient child frame (`GlassSheen`)
- **rim**: a 1 px gradient `UIStroke` (`GlassRim`), bright on the top-left and fading away

### `Glass.Apply(object, options?) -> handle`

```lua
local glass = Lucent.Glass.Apply(frame, { Kind = "Raised", Accent = true, Active = false, Corner = 8 })

glass:SetHover(true)
glass:SetPressed(false)
glass:SetActive(true)
glass:Refresh()          -- re-evaluate the look (animated); glass:Refresh(true) is instant
glass:Destroy()
```

| Option | Default | Description |
| ------ | ------- | ----------- |
| `Kind` | `"Raised"` | `"Raised"` is a light pane. `"Inset"` is a darker well for chips and inputs. |
| `Accent` | `false` | When `true`, the **active** state becomes accent-colored. When `false`, active simply becomes a step brighter. |
| `Active` | `false` | Starting state. |
| `Corner` | `8` (the theme's `RowCorner`) | Corner radius in pixels, used only when the object has no `UICorner` yet. |

The handle exposes `Object`, `Kind`, `Accent`, `Sheen`, `Rim`, and the methods above.

What `Apply` does to your object:

- Adds a `UICorner` if there is none, and sets `BorderSizePixel = 0`.
- Adds a `GlassSheen` frame and a `GlassRim` stroke as children.
- Takes control of the object's `BackgroundColor3` and `BackgroundTransparency`.
- Compensates for a `UIPadding` on the object so the sheen still covers the whole pane (and follows later padding changes).
- Follows the theme (`Glass*`, `Accent` and `Highlight` keys).
- Cleans itself up when the object is destroyed.

> [!IMPORTANT]
> - The object **must not have its own `UIListLayout`**. The sheen layer is a child and would join the list.
> - **Do not set the object's background color or transparency yourself.** Glass owns them and will overwrite your values when the state changes.
> - Rims use border mode, so on a `TextButton` the stroke never outlines the text.

### `Glass.Interactive(button, options?) -> handle`

`Apply` plus mouse events: hover on `MouseEnter`, hover off and unpress on `MouseLeave`, pressed on `MouseButton1Down`, released on `MouseButton1Up`.

```lua
local button = Instance.new("TextButton")
button.AutoButtonColor = false
button.Size = UDim2.new(1, 0, 0, 30)
button.Text = "Click me"
button.Parent = tab:GetContainer()

Lucent.Glass.Interactive(button)
button.Activated:Connect(function() print("clicked") end)
```

> [!TIP]
> Set `AutoButtonColor = false` on buttons so Roblox's default button shading does not fight the glass states.

### `Glass.Chip(parent, text, options?) -> chip, handle, label`

A small inset badge such as `RIGHTSHIFT`, a value or a count. It sizes itself to its text.

```lua
local chip, glass, label = Lucent.Glass.Chip(row, "RIGHTSHIFT", {
	AnchorPoint = Vector2.new(1, 0.5),
	Position = UDim2.new(1, -8, 0.5, 0),
})
Lucent.Animation.SetText(label, "INSERT") -- update it later
```

| Option | Default | Description |
| ------ | ------- | ----------- |
| `Height` | `20` | Chip height. |
| `AnchorPoint`, `Position` | top-left | Placement. |
| `LayoutOrder` | `0` | Order inside a list. |
| `Accent` | `false` | Accent-colored active state. |

The chip follows the theme's `Text`, `FontBold` and `TextSize` (three pixels smaller than the base size).

### `Glass.FadeDivider(divider) -> UIGradient`

Fades a 1 px divider out toward both ends so it reads as a line of light instead of a ruler.

```lua
local divider = Instance.new("Frame")
divider.Size = UDim2.new(1, 0, 0, 1)
divider.BackgroundColor3 = Lucent.Theme.Get("StrokeColor")
divider.BackgroundTransparency = Lucent.Theme.Get("DividerTransparency")
divider.BorderSizePixel = 0
divider.Parent = tab:GetContainer()
Lucent.Glass.FadeDivider(divider)
```

## Glass state reference

| State | Raised pane | Inset well |
| ----- | ----------- | ---------- |
| Rest | `GlassTransparency` fill | `GlassInsetColor` at `GlassInsetTransparency` |
| Hover | `GlassHoverTransparency` | slightly stronger |
| Pressed | `GlassPressTransparency` | stronger still |
| Active (`Accent = false`) | one step brighter | n/a |
| Active (`Accent = true`) | accent-tinted fill and accent rim | accent-tinted |

![Glass strength variants](https://github.com/user-attachments/assets/1a3561a3-ac7d-4dcc-be42-d57247242efb)
