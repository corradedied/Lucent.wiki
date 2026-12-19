# Toggles

<img width="350" height="400" alt="toggles" src="https://github.com/user-attachments/assets/b204d0ca-8bb0-43ba-868d-a3a4740eea75" />

A **Toggle** changes between two opposing states (yes/no, true/false), usually to switch a feature on or off. It's a glass row with the name on the left and a **switch** (or a **checkbox**) on the right. Only the switch or the checkbox can be pressed, not the rest of the row. The switch knob slides and widens while pressed. The checkbox draws its check mark.

## Creating toggles

```lua
local toggle = tab:AddToggle({
	Name = "Auto farm",
	Default = false,
	Tooltip = "Farms nearby enemies",
	Callback = function(state) print("Auto farm:", state) end,
})

toggle:OnChanged(function(state) print("Changed:", state) end)
tab:AddToggle({ Name = "Show ESP", Checkbox = true })
```

`tab:AddToggle`, `subTab:AddToggle`, and `Lucent.Toggle.new(parent, config)` all return the toggle.

## Settings

| Setting | Default | What it does |
| ------- | ------- | ------------ |
| `Name` | `"Toggle"` | The title (RichText works). Long names are cut off with `...`. |
| `Default` | `false` | The starting state. It doesn't run any callback. |
| `Tooltip` | `nil` | Text shown next to the cursor after hovering for a moment. |
| `DisabledTooltip` | `nil` | Shown instead of `Tooltip` while the toggle is disabled. |
| `Checkbox` | `false` | Draw a checkbox instead of a toggle. Its check mark is the Lucide `check` icon. |
| `Callback` | `function() end` | Called with the new state when it changes. Prefer `OnChanged`, which can be added any number of times. |
| `Dangerous` | `false` | Red name and the "on" color turns red. |
| `Disabled` | `false` | Ignores clicks and is dimmed. |
| `Visible` | `true` | Whether the toggle is shown. |

## Methods

| Method | What it does |
| ------ | ------------ |
| `SetState(state, options?)` | Sets the state. The callbacks run when it really changes. Pass `{ Callback = false }` to change it without firing them (`Callback` defaults to `true`). |
| `SetName(name)` | Changes the title with a fade. |
| `SetDisabled(disabled)` | Disables or enables the toggle. |
| `SetVisible(visible)` | Fades the toggle in or out. The space it takes shrinks and grows with it. |
| `OnChanged(callback)` | Adds a callback that receives the new state. Returns a connection. |
| `Destroy()` | Removes the toggle from the interface. |

`toggle.Value` is the current state (`true` or `false`).

## Theme behavior

Toggles follow `Glass*`, `Accent`, `Danger`, `Highlight`, `GlassInset*`, `TextMuted`, `Text`, `Font` and `TextSize`.

## Keybinds

`Toggles` can carry one or more keybinds: chain `:AddKeyPicker({ Name = "...", Default = "F", Mode = "Toggle" })` onto it. See [KeyPickers](KeyPickers). They can carry a color swatch too: chain `:AddColorpicker({ Default = Color3.new(1, 0, 0) })`. See [Colorpickers](Colorpickers).
<img width="232" height="37" alt="image" src="https://github.com/user-attachments/assets/92fa474a-5a67-4a65-973e-95d657baba45" />

`Toggles (and Checkboxes)` can have a gear that opens a box of more elements: chain `:AddSettings({ Width = 220 })` onto it. See [Settings](Settings).
<img width="229" height="127" alt="image" src="https://github.com/user-attachments/assets/f2ed0d4c-abf0-42a0-9795-2b896649275b" />
