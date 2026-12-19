# Dialogs

<img width="800" height="503" alt="dialogs" src="https://github.com/user-attachments/assets/b05391f9-1404-40fd-b63d-f6715a37167c" />

A **Dialog** is a modal overlay that demands the user's attention. The screen behind it darkens and takes every click, so nothing underneath can be used until the dialog is dismissed. Dialogs are commonly used for yes/no questions and small option menus.

A dialog has a header (an optional icon, a title and a description), a body that takes the same `Add` methods as a tab, and a footer of buttons.

## Creating dialogs

```lua
local Dialog = window:AddDialog({
    Title = "Test Dialog",
    Description = "This is a test dialog. Please confirm or cancel.",
    AutoDismiss = true,
    BackgroundDismiss = true,
    FooterButtons = {
        Cancel = { Title = "Cancel", Variant = "Ghost", Order = 1, Callback = function() print("Cancelled") end },
        Secondary = { Title = "Secondary", Variant = "Secondary", Order = 2, Callback = function() print("Secondary") end },
        Delete = { Title = "Delete", Variant = "Destructive", Order = 3, Callback = function() print("Deleted") end },
        Confirm = {
            Title = "Confirm",
            Variant = "Primary",
            WaitTime = 3, -- 3 seconds before the button can be pressed
            Order = 4,
            Callback = function(self) print("Confirmed the dialog.") end,
        },
    },
})

Dialog:AddToggle({
    Name = "Disable Secondary Button",
    Default = false,
    Callback = function(enabled)
        Dialog:SetButtonDisabled("Secondary", enabled)
    end,
})
Dialog:AddInput({ Text = "Type something here:", Callback = function(value) print("Typed:", value) end })
Dialog:AddToggle({
    Name = "Send Delete to Right",
    Default = false,
    Callback = function(enabled)
        Dialog:SetButtonOrder("Delete", enabled and 5 or 3)
    end,
})
```

| Where | What you get |
| ----- | ------------ |
| `window:AddDialog(config)` | A dialog on the navigation window. `CreateDialog` is an identical alias. |

The dialog opens as soon as it's created, with the darkened background fading in and the card rising into place. It stays open even if the menu is hidden, and the mouse is unlocked while it is.

### Settings

| Setting | Default | Description |
| ------- | ------- | ----------- |
| `Title` | `"Untitled"` | The title of the dialog. |
| `TitleColor` | the theme's `Text` color | Color of the title. Follows the theme while unset. |
| `Description` | `"No Description"` | The text under the title. `false` or `""` hides it. |
| `DescriptionColor` | the theme's `Text` color, 20% transparent | Color of the description. A color you set is displayed solid. |
| `AutoDismiss` | `true` | Whether the dialog closes by itself after a footer button's `Callback` ran. |
| `BackgroundDismiss` | `false` | Whether clicking the darkened background closes the dialog. |
| `FooterButtons` | `{}` | The footer buttons: a dictionary of name to button settings (see below). |
| `Icon` | `nil` | An icon shown beside the dialog title: any [icon source](Icons-and-Assets). |
| `Width` | `420` | Width of the dialog in pixels. It grows when the footer buttons need more room and never exceeds the screen. |

### Footer buttons

<img width="414" height="64" alt="image" src="https://github.com/user-attachments/assets/7cbf1dcd-d66e-4abb-948a-024451fd3b2b" />

Footer buttons are positioned along the bottom-right edge. Each is a dictionary entry: the key is the button's **name**, the value its settings. A function instead of a table is a `Callback` on its own.

| Setting | Default | Description |
| ------- | ------- | ----------- |
| `Title` | the name | The text on the button. |
| `Variant` | `"Secondary"` | `"Primary"` (accent colored), `"Secondary"`, `"Destructive"` (the theme's `Danger` color) or `"Ghost"` (no fill until hovered). An unknown variant warns and uses `"Secondary"`. |
| `Order` | creation order | Buttons are laid out from left to right in ascending order (lowest -> highest based on `Order`). |
| `WaitTime` | none | Seconds. An animated progress bar fills the button and it can't be pressed until the time is up. |
| `Disabled` | `false` | The button can't be pressed. |
| `Callback` | none | `function(dialog, name)` run when the button is pressed. |

Buttons created from the `FooterButtons` table without an `Order` are sorted by name, because a dictionary has no order of its own. Give them an `Order` (or add them one by one with `AddFooterButton`) when the order matters.

## Elements in a dialog

<img width="407" height="135" alt="image" src="https://github.com/user-attachments/assets/c57b3462-a4c0-4b86-9b5b-5acd4f257de1" />

Dialogs inherit every `Add` method of [Tabs](Tabs)/[Sub-Tabs](Sub-Tabs). Elements are placed in the body between the header and the footer. A dialog without elements has no body. Dropdown lists and color pickers open above the dialog.

## Methods

| Method | Description |
| ------ | ----------- |
| `SetTitle(text, color?)` | Changes the title with a fade. A `Color3` as the second argument sets `TitleColor`. `false` goes back to the theme color. |
| `SetDescription(text, color?)` | Changes the description with a fade and `false` hides it. The color works as with `SetTitle`. |
| `AddFooterButton(name, config)` | Adds a footer button (or replaces the one with that name). The other buttons get pushed aside. Returns the button's `TextButton`. |
| `RemoveFooterButton(name, instant?)` | Removes a footer button and fades it out. |
| `SetButtonDisabled(name, disabled)` | Disables or enables a footer button. A disabled button is dimmed and can't get pressed. |
| `IsButtonDisabled(name) -> boolean` | Returns whether the footer button is disabled.
| `SetButtonOrder(name, order)` | Moves a button and the other buttons move to their new places. |
| `Dismiss(instant?)` | Closes the dialog: it fades out and the dialog and all its elements are destroyed. `true` skips the animation. |
| `Destroy()` | Closes the dialog instantly. |
| `IsOpen() -> boolean` | `false` once the dialog was dismissed. |
| `GetContainer() -> Frame` | The frame the elements are parented to. |

`SetButtonDisabled`, `SetButtonOrder` and `IsButtonDisabled` with a name that doesn't exist warn and do nothing.

Window methods: `window:GetDialogs()` returns the open dialogs and `window:DismissDialogs(animate?)` closes them all. `window:Destroy()` dismisses every open dialog.

### Closing

`dialog.Closed` fires with a reason and name:

| Reason | When | Name |
| ------ | ---- | ---- |
| `"Button"` | A footer button was pressed and `AutoDismiss` closed the dialog. | The button's name. |
| `"Background"` | The darkened background was clicked (`BackgroundDismiss`). | none |
| `"Dismiss"` | `dialog:Dismiss()` was called. | none |
| `"Destroyed"` | `dialog:Destroy()` or `window:Destroy()`. | none |

```lua
Dialog.Closed:Connect(function(reason, name)
    print("closed:", reason, name)
end)
```

## WaitTime

A button with a `WaitTime` starts its timer when it's created. An animated bar fills the button from left to right, the label is dimmed and presses are ignored. When the time is up the bar dissolves and the button flashes ready. It's meant for actions people should read twice before confirming.

## Theme

The darkened background uses `BackdropColor` with the transparency `DialogBackdropTransparency` (default `0.45`). The card is a normal [acrylic panel](Glass-and-Acrylic), and the buttons follow `Accent`, `Danger`, `Text` and the `Glass*` keys.

## Edge cases and reminders

> [!IMPORTANT]
> - **A dialog blocks the whole screen.** Its background takes every click, including clicks on the menu. Keep one open only as long as you need an answer.
> - **`AutoDismiss` runs after the `Callback`.** If the callback already called `Dismiss()`, nothing happens twice. With `AutoDismiss = false`, the dialog stays until you dismiss it (or `BackgroundDismiss` does).
> - **A button's `Callback` receives the dialog first**, so `function(self)` is the dialog. The second argument is the button's name.
> - **Disabled and waiting buttons ignore presses.** They are dimmed and don't react to the cursor.
> - **Keep dialogs short.** The card grows with its elements and is not scrollable.
> - **The Escape key doesn't close a dialog.** Add a `Cancel` button or use `BackgroundDismiss`.
> - **Dismissing an open dropdown list** that was opened from the dialog also closes the list.
