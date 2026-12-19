# Sliders

<img width="300" height="400" alt="sliders" src="https://github.com/user-attachments/assets/3c9c1eda-8935-4b61-baed-dc37a73b4a42" />

A **Slider** exposes a numeric setting. It's a glass row with the name on the left, the current value (w/the maximum) on the right, and a track with a dot underneath. Press or drag the track (or its dot) to move the dot.

## Creating sliders

```lua
local sensitivity = tab:AddSlider({
	Name = "Sensitivity",
	Default = 50,
	Min = 0,
	Max = 100,
	Rounding = 0,
	Suffix = "%",
})

sensitivity:OnChanged(function(value) print("Slider changed to", value) end)
```

`tab:AddSlider`, `subTab:AddSlider`, and `Lucent.Slider.new(parent, config)` all return the slider.

## Settings

| Setting | Default | What it does |
| ------- | ------- | ------------ |
| `Name` | `"Slider"` | The title (RichText works). Hidden when `Compact` is `true`. |
| `Default` | `0` | The starting value. It doesn't run any callback. |
| `Min` | `0` | The lowest selectable value. |
| `Max` | `100` | The highest selectable value. |
| `Rounding` | `0` | Decimal places the value keeps. |
| `Step` | `nil` | How far each drag moves the value, e.g. `2`, `5`, `10`. See [Step](#step). |
| `Prefix` | `""` | Text before the number, e.g. `"$"`. |
| `Suffix` | `""` | Text after the number, e.g. `"%"`. |
| `Compact` | `false` | Hides the name and shows only the value, on a single line. |
| `HideMax` | `false` | Shows only the value (`52`) instead of `52/100`. |
| `Callback` | `function() end` | Called with the value when it changes. Prefer `OnChanged`, which can be added any number of times. |
| `Tooltip` | `nil` | Text shown next to the cursor after hovering for a moment. |
| `DisabledTooltip` | `nil` | Shown instead of `Tooltip` while the slider is disabled. |
| `AllowInput` | `false` | **Double click** the value text to type an exact value. Enter applies it and Escape or clicking away cancels. Dragging only works on the track and its dot. |
| `AllowOutOfRange` | `false` | With `AllowInput`, typed values (and `SetValue`) may go below `Min` or above `Max`. The dot stays at the nearest end. |
| `Disabled` | `false` | Ignores input and dims the slider. |
| `Visible` | `true` | Whether the slider is shown. |

## Step

`Step` makes every drag land on multiples of it, counted from `Min`. `Step = 10` gives `0, 10, 20, ... 100`. If `Max` cannot be reached in whole steps from `Min` (for example `Step = 10` with `Max = 99`), the slider would never get to its maximum, so Lucent **prints a warning and removes the Step**. `SetMin` and `SetMax` have the same check.

## Methods

| Method | What it does |
| ------ | ------------ |
| `SetValue(value, options?)` | Sets the value (rounded to `Step` and `Rounding`, and kept between `Min` and `Max` unless `AllowOutOfRange`). The callbacks run when it changes. Pass `{ Callback = false }` to change it silently. |
| `SetName(name)` | Changes the title with a fade. |
| `SetMin(min)` / `SetMax(max)` | Sets a limit. The value is brought back inside the new range (running the callbacks if it moves) and `Step` is checked again. |
| `SetPrefix(text)` / `SetSuffix(text)` | Changes the text around the number. |
| `SetDisabled(disabled)` | Enables or disables the slider. |
| `SetVisible(visible)` | Fades the slider in or out. The space it takes shrinks and grows with it, so no gap is left. |
| `OnChanged(callback)` | Adds a callback that receives the value. Returns a connection. |
| `Destroy()` | Removes the slider from the interface. |

`slider.Value` is the current value.

## Theme behavior

Sliders follow `Glass*`, `GlassInset*`, `Accent`, `Highlight`, `Text`, `TextMuted`, `Font`, and `TextSize`.
