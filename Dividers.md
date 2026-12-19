# Dividers

<img width="280" height="384" alt="dividers 2" src="https://github.com/user-attachments/assets/da3419f5-2a60-44d2-857b-67738a3139a8" />
<img width="253" height="317" alt="dividers 1" src="https://github.com/user-attachments/assets/c1d4fb0e-b368-423e-9c1e-6d0602b4816a" />

A **Divider** adds separation between the elements of a tab or page. It's **purely visual** and has no options to change afterwards with no callbacks, and the only thing you can do with one is create and destroy it.

It looks like a groove etched into the glass: a faint dark line with a strip of light just under it, dissolving toward both ends, with a soft glint in the accent color where the light catches it. Give it text and the line splits around it, each half pooling its light next to the text.

## Creating dividers

```lua
tab:AddDivider()                                              -- a plain line
tab:AddDivider({ Text = "Movement" })                         -- text in the middle
subTab:AddDivider({ Text = "Combat", Margin = 8 })            -- 8 px more space above and below
subTab:AddDivider({ MarginTop = 12, MarginBottom = 0 })       -- plain line, 12 px above and none below
local custom = Lucent.Divider.new(someFrame, { Text = "Any parent works too", Margin = 6 })
```

| Where | What you get |
| ----- | ------------ |
| `tab:AddDivider(...)` | A divider in the tab's container. Shown on **every** page. |
| `subTab:AddDivider(...)` | A divider on one sub-tab's page. |
| `Lucent.Divider.new(parent, ...)` | A divider in **any** Instance you choose. |

### Settings

| Setting | Default | Description |
| ------- | ------- | ----------- |
| `Text` | `nil` (plain line) | Text in the middle of the divider. RichText markup allowed. Non-strings are converted with `tostring`, and an empty string `""` gives a plain line. |
| `Margin` | `0` | General spacing applied directly **above and below** the divider, in pixels. Can be overridden by `MarginTop` or `MarginBottom`. |
| `MarginTop` | `Margin` | Spacing directly **above** the divider. Overrides `Margin`. |
| `MarginBottom` | `Margin` | Spacing directly **below** the divider. Overrides `Margin`. |

Margins must be numbers or `nil` (anything else raises an error). They are rounded to whole pixels and kept between `0` and `1000`. An explicit `0` **does** override `Margin`:

```lua
tab:AddDivider({ Text = "A", Margin = 8 })                      -- 8 above, 8 below
tab:AddDivider({ Text = "B", Margin = 8, MarginTop = 0 })       -- 0 above, 8 below
tab:AddDivider({ Text = "C", Margin = 8, MarginBottom = 20 })   -- 8 above, 20 below
tab:AddDivider({ Text = "D", MarginTop = 4 })                   -- 4 above, 0 below
```

`Divider.new` raises an error if `parent` isn't an `Instance`.

> [!NOTE]
> Margins are added to the container's own **4 pixel gap** between elements. With the default margin of `0`, a divider already has 4 pixels above and below it, like every other element.

## Fields

| Field | Description |
| ----- | ----------- |
| `Root` | The underlying full-width `Frame` (named `Divider`). It's height is the divider plus its margins. |
| `Text` | The text in the middle, or `nil` for a plain line. |
| `MarginTop` | The space above, in pixels (`MarginTop`, or `Margin` when `MarginTop` wasn't given). |
| `MarginBottom` | The space below, in pixels (`MarginBottom`, or `Margin` when `MarginBottom` wasn't given). |

These describe how the divider was created. Changing them does nothing.

## Methods

| Method | Description |
| ------ | ----------- |
| `Destroy()` | Removes the divider, its space, and releases its connections. . |

```lua
local divider = tab:AddDivider({ Text = "Temporary", Margin = 6 })
divider:Destroy()
```

## Size and layout

| Divider | Height (without margins) |
| ------- | ------------------------ |
| Plain line | `6` px: a 2 px line with a little air |
| With text | The text size plus `2`, rounded up to an even number. `16` px at the default `TextSize` of `14` |

- The text is **muted** and **two pixels smaller than the theme's `TextSize`** (12 at the default).
- The lines on both sides always meet the text evenly, with a 10 px gap.
- **Text that doesn't fit** is cut off with `...` instead of pushing the lines off the panel. Each line keeps at least 14 px.
- Dividers are as wide as the container and re-fit when the panel is resized.

## RichText

<img width="237" height="34" alt="image" src="https://github.com/user-attachments/assets/d52a017b-1847-40cd-a8e3-f98fbaa972ce" />

Divider text uses Roblox's RichText, like [labels](Labels#richtext):

```lua
tab:AddDivider({ Text = '<font color="rgb(73, 230, 133)">Rich</font> <b>Text</b>' })
```

> [!WARNING]
> Text you didn't write (player names, server data, user input) can contain `<`, `>` or `&`, which RichText treats as markup. Escape them first. See [Labels](Labels#richtext) for a helper.

## Theme behavior

A divider follows these theme keys, with an animated change.

| Theme key | Effect on dividers |
| --------- | ------------------ |
| `GlassInsetColor`, `GlassInsetTransparency` | The dark groove of the line |
| `Highlight`, `DividerTransparency` | The strip of light under the groove |
| `Accent`, `GlowTransparency` | The glint. `GlowTransparency = 1` turns it off |
| `TextMuted` | Text color |
| `Font` | Text font |
| `TextSize` | Text size (two smaller) and with it the divider's height. The panel follows with an eased resize |

## Edge cases and reminders

> [!IMPORTANT]
> - **Dividers have no state.** There is nothing to show, hide or change after creating one. Create a new one or `Destroy` it.
> - **`nil` is not `0`** for `MarginTop` and `MarginBottom`: leaving them out falls back to `Margin`, `0` overrides it.
> - **A plain line with space below**: `AddDivider({ MarginBottom = 10 })`.
> - **After `Destroy()`** (or after the tab/sub-tab or window that owns the divider is destroyed) the divider is released automatically and calling `Destroy()` again does nothing.
> - **Dividers sit in the container's vertical list** in creation order, with the same `LayoutOrder` of `0` as everything else.
> - **Instance names aren't unique.** Every divider's `Root` is named `Divider`.
