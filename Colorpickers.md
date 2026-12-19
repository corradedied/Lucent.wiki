# Colorpickers

<img width="235" height="39" alt="image" src="https://github.com/user-attachments/assets/8c23ad3c-b742-43ed-8cb9-ddb5b0e8ed00" />
<img width="231" height="36" alt="image" src="https://github.com/user-attachments/assets/5b60cf0b-9f30-4669-bf62-f312a67c60b3" />

A **Colorpicker** is a small color swatch that **chains onto** a toggle or a label and lets the user choose a color, with an optional transparency. It's positioned on the right of the row, next to the toggle, in the same place as a [KeyPicker](KeyPickers) badge.

**Click** the swatch to open the picking dialog. **Double click** it to toggle rainbow.

## Creating colorpickers

```lua
local toggle = tab:AddToggle({
	Name = "This is a toggle",
	Default = true,
})

local colorpicker = toggle:AddColorpicker({
	Default = Color3.new(1, 0, 0),
	Title = "Some color",
	Transparency = 0,
	Resizable = true,
})

colorpicker:OnChanged(function()
	print("Color changed!", colorpicker.Value)
	if colorpicker.Transparency then
		print("Transparency changed!", colorpicker.Transparency)
	end
end)

colorpicker:SetValue(Color3.fromRGB(0, 255, 140))
```

`toggle:AddColorpicker`, `label:AddColorpicker` and `Lucent.Colorpicker.new(host, config)` attach a colorpicker to an element. `tab:AddColorpicker`, `subTab:AddColorpicker` and `box:AddColorpicker` add their own label row (the colorpicker's `Name` is the label) and return the colorpicker. An element can carry several colorpickers and keybinds together and line up from the right in the order you add them.

## Settings

| Setting | Default | What it does |
| ------- | ------- | ------------ |
| `Default` | `Color3.new(1, 1, 1)` | The starting color. Doesn't run any callback. |
| `Title` | `nil` | Text shown at the top of the dialog. Without one the dialog has no title row. |
| `Transparency` | `nil` | The starting transparency, from `0` to `1`. **Giving one adds the transparency slider** to the dialog. `true` also does and starts at `0`. Without it, the colorpicker has no transparency and `colorpicker.Transparency` is `nil`. |
| `Resizable` | `true` | Whether the dialog has a grip in its bottom right corner that resizes it. With `false`, the dialog keeps its size. |
| `Callback` | `function() end` | Called with `(color, transparency)` when the color or the transparency changes. `transparency` is `nil` without a transparency slider. |
| `Name` | `"Colorpicker"` | The text of the row for `tab:AddColorpicker`, and of the swatch's tooltip. `Text` also works. |

## The dialog

<img width="278" height="258" alt="image" src="https://github.com/user-attachments/assets/82344be7-e719-4e86-bb88-b3940d54cc04" />

| Part | What it does |
| ---- | ------------ |
| Color square | Saturation runs left to right, brightness bottom to top. Click or drag. |
| Hue bar | The bar on the right of the square. Click or drag. |
| Transparency bar | Only with `Transparency`. Solid on the left, invisible on the right, drawn over a checkerboard. While the transparency is `1`, the color square and the hue bar go away and **the dialog shrinks** to the transparency bar, the preview and the hex box, since there is nothing to see to choose a color for. They come back, and the dialog grows again, as soon as it's less than `1`. While it's shrunk, only its width can be resized. |
| Preview and hex box | The chosen color and its `#RRGGBB` value. Type a hex value (`#FF8800`, `ff8800` or `#f80`) or RGB values (`255, 136, 0`, `255 136 0`, `rgb(255, 136, 0)`; each 0-255, larger or smaller numbers are clamped) and press Enter or click away to apply it. An invalid value is restored. |
| Grip | Only with `Resizable`. Drag it to resize the dialog. It keeps its top left corner, and has a smallest size and stays on screen. |

The dialog opens below the swatch, or above it when there is no room, and closes when you click anywhere else, press `Escape`, or click the swatch again. Only one dialog is open at a time.

## Rainbow

**Double click** the swatch to toggle rainbow: the hue then cycles through the spectrum (about six seconds for a full turn) and the colorpicker's callbacks run as it changes.

Rainbow is **synced**: every colorpicker with rainbow enabled takes its hue from one shared clock, so any number of them always show the same hue, and one that you enable later joins the others exactly in step. Each keeps its own saturation and brightness.

- A color with no saturation or brightness (white, gray, black) would show no hue, so rainbow first makes it bright.
- Dragging the hue bar, typing a hex or RGB value and `SetValue` disables rainbow, because you chose the color manually. Dragging the color square only changes saturation and brightness and keeps it on.
- `colorpicker:SetRainbow(true)` / `(false)` and `colorpicker.Rainbow` do the same from code.
- Disabling rainbow normally leaves the color where it stopped. Create the window with `Lucent:CreateNavigation({ RainbowResetsColor = true })` (or set `Lucent.Colorpicker.ResetOnRainbowOff = true`) and a colorpicker whose rainbow is disabled by a double click or `SetRainbow(false)` instead **goes back to its `Default`** (its callbacks run). Picking a color manually ends the rainbow without resetting, since that color is the one you asked for.
- The callbacks run every frame while rainbow is on. Check `colorpicker.Rainbow` if you do something expensive in them.

## Methods

| Method | What it does |
| ------ | ------------ |
| `SetValue(value, transparency, options)` | Sets the color. `value` is a `Color3`, or HSV components (see `SetValueHSV`). `transparency` (optional) only has an effect when the colorpicker has a transparency slider. |
| `SetValueRGB(color, transparency, options)` | Sets the color from a `Color3`. |
| `SetValueHSV(hsv, transparency, options)` | Sets the color from HSV components, each from `0` to `1`: `{ h, s, v }`, `{ H = h, S = s, V = v }` or a `Vector3`. |
| `SetRainbow(enabled)` | Enables or disables rainbow. |
| `OnChanged(callback)` | Adds a change callback, called with `(color, transparency)`. You can add as many as you like. Returns a connection you can `Disconnect`. |
| `Destroy()` | Destroys the colorpicker and removes it from the UI. |

The three setters run the callbacks when the color really changes and disables rainbow. To change the color silently, pass `{ Callback = false }` as the last argument: `colorpicker:SetValue(color, { Callback = false })` or `colorpicker:SetValueRGB(color, 0.5, { Callback = false })`.

```lua
colorpicker:SetValueHSV({ 0.75, 0.8, 1 }, 0.25) -- violet, a quarter transparent
```

## Properties

| Property | What it is |
| -------- | ---------- |
| `colorpicker.Value` | The current color (`Color3`). |
| `colorpicker.Transparency` | The current transparency (`0`-`1`), or `nil` without a transparency slider. |
| `colorpicker.Rainbow` | Whether rainbow is on. |
| `colorpicker.Changed` | A [signal](Events-and-Signals) that fires `(color, transparency)` on every change. `OnChanged` is the easier way to listen. |
| `colorpicker.Instance` | The swatch (a `CanvasGroup`). |
| `colorpicker.Label` | The label row, when the colorpicker came from `tab:AddColorpicker`. |

## Images

The dialog uses one of Lucent's own [bundled images](Icons-and-Assets#bundled-images), installed with the modules into `LucentLib/assets`:

| Image | Used for |
| ----- | -------- |
| `lucent_transparency.png` | The checkerboard behind the swatch and the preview, so transparency shows, and the background of the transparency bar. <img width="51" height="34" alt="image" src="https://github.com/user-attachments/assets/135d0770-ac4c-4dc1-88f4-2af92db712c3" /> <img width="214" height="34" alt="image" src="https://github.com/user-attachments/assets/1ecbc7fb-0e89-42f7-b5cd-dc1d30d8cd16" />

It requires `getcustomasset`. Without it (or when the download failed) the swatch and preview are placed on plain white instead of the checkerboard.

The color square requires no image: it's the current hue with two gradients over it (white fading out to the right, black fading in toward the bottom).

## Notes

- A colorpicker on its own row (`tab:AddColorpicker`) hides and shows with a [dependency box](Dependency-Boxes) like any other row, and takes `DependsOn` in its settings. A colorpicker cannot yet be the *source* of a dependency.
- A swatch on a disabled toggle is dimmed and doesn't open.
- The swatch follows the theme keys: `Accent`, `Highlight`, `Surface`, `Text`, `Font`, `TextSize`.
