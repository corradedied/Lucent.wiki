# Inputs

<img width="300" height="400" alt="inputs (text)" src="https://github.com/user-attachments/assets/61bb6dff-b0e2-447e-b024-77b23d3851c2" />

An **Input** collects text or numbers typed by the user. It's a glass text box with its name above it. In `Numeric` mode, the box shrinks to half the row and gets a **stepper**: a `-` button on its left and a `+` button on its right.

## Creating inputs

```lua
local name = tab:AddInput({
	Name = "Player name",
	Placeholder = "Type a name",
	InputMode = "Alphabetic",
	MaxLength = 16,
	Callback = function(text) print("Name:", text) end,
})

name:OnChanged(function(text) print("Changed:", text) end)
```

`tab:AddInput`, `subTab:AddInput` and `Lucent.Input.new(parent, config)` all return the input.

## Settings

| Setting | Default | What it does |
| ------- | ------- | ------------ |
| `Name` | `"Input"` | The title above the box (RichText works). |
| `Default` | `""` | The starting text. It doesn't run any callback. |
| `InputMode` | `"Alphanumeric"` | Which characters are accepted: see [Input modes](#input-modes). |
| `ClearOnFocus` | `true` | Clears the text when the box is focused. Leaving the box without typing anything restores the old text. |
| `Placeholder` | `""` | Text shown while the box is empty. |
| `AllowEmpty` | `"---"` | `true`: the box may stay empty (the value is `""`). A **string**: that string is the value used while the box is empty. `false`: an empty box goes back to the previous value. |
| `MaxLength` | `nil` | The most characters the box accepts. Further typing is rejected. |
| `Tooltip` | `nil` | Text shown next to the cursor after hovering for a moment. |
| `DisabledTooltip` | `nil` | Shown instead of `Tooltip` while the input is disabled. |
| `Callback` | `function() end` | Called with the value when it changes. Prefer `OnChanged`, which can be added any number of times. |
| `CallbackOnEnter` | `false` | Only call the callbacks when **Enter** is pressed. Leaving the box without Enter cancels the edit and restores the last set value. |
| `Disabled` | `false` | The box cannot be edited and is dimmed. |
| `Visible` | `true` | Whether the input is shown. |

## Input modes

| Mode | Accepts |
| ---- | ------- |
| `"Alphabetic"` | Letters only. |
| `"Alphanumeric"` | Letters and numbers (the default). |
| `"Numeric"` | Numbers only: digits, one decimal point (when the stepper keeps decimals) and a leading `-` (when `Minimum` is below zero or not set). |

Anything else that's typed or pasted is removed. The value of a text input is the text. The callbacks run on every change (or on Enter with `CallbackOnEnter`).

## Numeric inputs

<img width="300" height="400" alt="inputs (steppers)" src="https://github.com/user-attachments/assets/5344c1ec-22b6-434f-ad44-d1dea59aad8b" />

`InputMode = "Numeric"` adds these settings:

| Setting | Default | What it does |
| ------- | ------- | ------------ |
| `Minimum` | `nil` | The lowest value. Typing, `SetText`, and the stepper all stay above it. |
| `Maximum` | `nil` | The highest value. |
| `Stepper` | `{}` | A table: `Step` (default `1`) is how much `-` and `+` change the value. `Rounding` (default: the decimals of `Step`) is how many decimal places the value keeps. |

```lua
local quantity = tab:AddInput({
	Name = "Quantity",
	InputMode = "Numeric",
	Default = 3, -- the stepper starts from this
	Minimum = 0,
	Maximum = 10,
	Stepper = { Step = 1, Rounding = 0 },
	Callback = function(value) print(value) end, -- value is a number
})
```

The value is a **number**. Its callbacks run when a number is accepted: pressing the stepper, pressing Enter, or leaving the box. A box left with something that's not a number restores it's previous value (unless `AllowEmpty = true`, which makes the value `""`). A stepper button dims when the value reaches `Minimum` or `Maximum`.

### Sharing the row with a button

A numeric input takes **half** of its row. The other half stays free for one button, chained from either side:

```lua
quantity:AddButton({ Text = "Reset", Func = function() quantity:SetText(3) end }) -- the button goes to the right

tab:AddButton({ Text = "Max" }):AddInput({ Name = "Count", InputMode = "Numeric" }) -- the button becomes a sub button on the left
```

Buttons and inputs in one row line up along the bottom edge, so a button sits level with the box. If the row has no room, the new element starts a row of its own.

<img width="235" height="61" alt="image" src="https://github.com/user-attachments/assets/2c82fee4-e530-4e92-8999-3d080e2a10f4" />

## Methods

| Method | What it does |
| ------ | ------------ |
| `SetName(name)` | Changes the title with a fade. |
| `SetText(text, options?)` | Sets the text (filtered, clamped and rounded like typed text). The callbacks run when the value changes; pass `{ Callback = false }` to change it silently. |
| `SetDisabled(disabled)` | Enables or disables the input. |
| `SetVisible(visible)` | Fades the input in or out. The space it takes shrinks and grows with it. |
| `OnChanged(callback)` | Adds a callback that receives the value. Returns a connection; call `:Disconnect()` to stop listening. |
| `AddButton(settings)` | Adds a button next to the input and returns it. |
| `Destroy()` | Removes the input from the interface. . |

`input.Value` is the current value (the text, or a number for `Numeric`).

## Theme behavior

Inputs follow `Glass*`, `GlassInset*`, `Accent`, `Highlight`, `Text`, `TextMuted`, `Font` and `TextSize`.

`Inputs` can have a gear that opens a box of more elements: chain `:AddSettings({ Width = 220 })` onto it. See [Settings](Settings).
<img width="233" height="53" alt="image" src="https://github.com/user-attachments/assets/f6fc4c01-825b-46c0-9b8c-cc3c9bc5169f" />
<img width="233" height="75" alt="image" src="https://github.com/user-attachments/assets/77640905-6c80-49dd-b4e1-94af2709b227" />
