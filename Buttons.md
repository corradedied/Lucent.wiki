# Buttons

<img width="236" height="231" alt="image" src="https://github.com/user-attachments/assets/eda28384-affa-4bc7-8189-7b535fc0cf07" />
<img width="236" height="231" alt="buttons" src="https://github.com/user-attachments/assets/477c106c-0139-4beb-9b4c-fb1ffb5733ed" />

A **Button** runs a function when it's clicked. It's a glass pane like the other rows: it brightens on hover, dims on press, and a ripple spreads from the point you click.

## Creating buttons

```lua
tab:AddButton({
	Text = "This is a button",
	Func = function() print("Button clicked!") end,
})

tab:AddButton({
	Text = "This is a button",
	Tooltip = "This text is shown as you hover over the button",
	Dangerous = true,
	Func = function() print("Dangerous Button clicked!") end,
})
```

`tab:AddButton`, `subTab:AddButton` and `Lucent.Button.new(parent, config)` all return the button.

## Settings

| Setting | Default | What it does |
| ------- | ------- | ------------ |
| `Text` | `nil` | The label (w/RichText support). |
| `Func` | `nil` | Called when the button is clicked. |
| `Icon` | `nil` | An icon shown to the left of the text; any icon source from [Icons and Assets](Icons-and-Assets). |
| `Safety` | `false` | The first click only arms the button (it turns accent colored and says "Click again to confirm"); a second click within 2 seconds runs `Func`. |
| `Tooltip` | `nil` | Text shown next to the cursor after hovering for a moment. |
| `DisabledTooltip` | `nil` | Shown instead of `Tooltip` while the button is disabled. |
| `Dangerous` | `false` | Red text (and a red ripple) for risky actions. |
| `Disabled` | `false` | Ignores clicks and hover, and is dimmed. |
| `Visible` | `true` | Whether the button is shown. |

## Methods

| Method | What it does |
| ------ | ------------ |
| `SetIcon(icon, tint)` | Sets the icon, or removes it when `icon` is `nil`. |
| `SetDisabled(disabled)` | Disables or enables the button. |
| `SetVisible(visible)` | Fades the button in or out. The others in its row share the space. A row with nothing shown takes no space. |
| `AddButton(settings)` | Adds a sub button next to this one (see below) and returns it. |
| `AddInput(settings)` | Places an [Input](Inputs) next to this button and returns it. The button becomes a sub button. |
| `Destroy()` | Removes the button from the interface. |

## Button and SubButton

There are two kinds, and **you do not choose**: it follows from the space in the row. A button from `tab:AddButton` gets the whole row. Calling `:AddButton` on a button places a **SubButton** next to it, and the two share the row equally with a small gap.

```lua
tab:AddButton({ Text = "primary button" })   -- the primary button
	:AddButton({ Text = "Sub button" })       -- becomes a sub button
```

`button.Type` tells you which one it is (`"Button"` or `"SubButton"`). A sub button has everything a button has, including its own `AddButton`. Each button needs about 84 px. When the row has no room for another one, the new button makes a row of its own (and is a `Button`). If the sub button is destroyed, the primary button takes the full row again.

## Theme behavior

Buttons follow `Glass*`, `Highlight`, `Accent`, `Text`, `Danger`, `Font`, `TextSize` and `Surface`.

## Keybinds

`Buttons` can carry one or more keybinds: chain `:AddKeyPicker` onto it. See [KeyPickers](KeyPickers).

`Buttons` and `SubButtons` can have a gear that opens a box of more elements: chain `:AddSettings({ Width = 220 })` onto it. See [Settings](Settings).
