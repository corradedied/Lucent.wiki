# Settings

<img width="300" height="400" alt="settings" src="https://github.com/user-attachments/assets/0c998080-2d9a-45d9-9fd9-d3f27159513d" />

**Settings** add a gear button to an element. Clicking the gear opens a floating box with more elements: a slider for a toggle, a target dropdown for a button, and so on. The box works like a [tab](Tabs)/[sub-tab](Sub-Tabs): every `Add` method works on it.

Settings are supported on [Toggles](Toggles) (and Checkboxes), [Labels](Labels), [Buttons and SubButtons](Buttons), [Inputs](Inputs) and [Dropdowns](Dropdowns). Each element can only have one `Settings`.

## Creating Settings

Call `AddSettings` on the element. It returns the `Settings` object.

```lua
local Toggle = Tab:AddToggle({ Text = "Aimbot", Default = false })
local Settings = Toggle:AddSettings({ Width = 220 })

Settings:AddSlider({ Text = "FOV", Default = 90, Min = 10, Max = 360, Rounding = 0 })
```

```lua
local Button = Tab:AddButton({ Text = "Teleport", Func = function() print("Teleporting") end })
local Settings = Button:AddSettings()

Settings:AddDropdown({ Text = "Target", Values = { "Spawn", "Shop", "Boss" }, Default = 1 })
Settings:AddToggle({ Text = "Tween teleport", Default = true })
```

## Configuration

| Key | Type | Default | Description |
| --- | ---- | ------- | ----------- |
| `Width` | number | `nil` | Fixed width of the box in layout pixels. `nil` uses the width of the element's row. |

## Methods

`Settings` has every element method of a tab/sub-tab, including `DependsOn` in an element's config.

| Method | Description |
| ------ | ----------- |
| `Open()` | Opens the box. Does nothing while the element is disabled. Opening one box closes the one that was open. |
| `Close()` | Closes the box. |
| `Toggle()` | Opens or closes the box. |
| `IsOpen() -> boolean` | Whether the box is open. |
| `SetWidth(width)` | Sets the width. Pass `nil` to use the default width. |
| `Destroy()` | Destroys the box, all of its elements, and the gear button. |

| Signal | Fires |
| ------ | ----- |
| `Opened` | After the box opened. |
| `Closed` | After the box closed. |

`Settings.Content` is the frame the elements are parented to and `Settings.Instance` is the gear.

## Behavior

- The gear is placed on the element's right side, in the same holder as [KeyPickers](KeyPickers) and [Colorpickers](Colorpickers). The gear is always the right-most. The element's text makes room for it.
- The box opens under the gear, with its right edge on the right edge of the element's row. It flips above the gear when there is no room below, and stays on screen.
- It closes when you click outside it (that click doesn't reach what's underneath), press Escape, or when the element is disabled, hidden, scrolled out of view or destroyed, and when the window is hidden.
- Dropdowns inside the box open their lists over it. Choosing a value doesn't close the box.
- The gear is the Lucide `settings` icon (see [Icons and Assets](Icons-and-Assets#lucide-icons)).
- A disabled element dims its gear. Destroying the element also destroys its `Settings`.

## Edge cases and reminders

> [!IMPORTANT]
> - **One `Settings` per element.** A second `AddSettings` warns and returns the existing one. Destroy the first to add another.
> - **The box is not scrollable.** It grows with its elements. Keep it short.
> - **Escape also opens the Roblox menu**, as it does for dropdown lists, because the key press is not consumed.
> - **Elements inside are normal elements.** They keep working while the box is closed, so you can read their values at any time.
