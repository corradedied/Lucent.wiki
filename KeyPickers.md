# KeyPickers and the Keybind Menu

<img width="539" height="285" alt="keybind menu" src="https://github.com/user-attachments/assets/d63db58b-0b4a-4a21-85fa-22da39e02dd5" />
<img width="255" height="280" alt="keybinds 1" src="https://github.com/user-attachments/assets/3dacb983-11dc-4fed-8425-e7e9bab2d129" />
<img width="800" height="119" alt="keypickers" src="https://github.com/user-attachments/assets/f177af2b-9aea-4ad4-89b9-75f461034e64" />

A **KeyPicker** is a small key badge that **chains onto** a toggle, button, or label and turns a key (or a mouse button) into a quick action. It sits on the right of the row, next to the toggle.

Click the badge, then press a key to bind it (`Escape` cancels. `MB2` and `MB3` work, a plain left click cancels). **Right click** the badge to open a menu with the modes and, at the bottom, **Remove**, which unbinds the key.

## Creating keybinds

```lua
local toggle = tab:AddToggle({ Name = "Enable Auto Farm" })

local keybind = toggle:AddKeyPicker({
	Name = "Auto Farm Key",
	Default = "F",
	Mode = "Toggle",
	SyncState = true,
})

keybind:OnClick(function()
	print("Keybind clicked:", keybind:GetState())
end)

keybind:OnChanged(function(key, mode)
	print("Key changed to:", key, mode)
end)
```

`toggle:AddKeyPicker`, `button:AddKeyPicker`, `label:AddKeyPicker` and `Lucent.KeyPicker.new(host, config)` attach a keybind to an element. `tab:AddKeyPicker`/`subTab:AddKeyPicker` adds it's own label row (the keybind's `Name` is the label) and returns the keybind. An element can carry several keybinds and line up from the right.

## Settings

| Setting | Default | What it does |
| ------- | ------- | ------------ |
| `Name` | `"KeyPicker"` | The text shown in the Keybind Menu and in the badge's tooltip. Alias: `Text`. |
| `Default` | `"None"` | The starting key: `"F"`, `"LeftShift"`, `"MB2"`, `Enum.KeyCode.F` or `"None"`. |
| `Mode` | `"Toggle"` | `"Toggle"`, `"Hold"`, `"Always"` or `"Press"`. See [Modes](#modes). |
| `SyncState` | `false` | On a **toggle**: the toggle and keybind always have the same active state. On a **button**: pressing the key clicks the button. |
| `WaitForCallback` | `false` | **Press mode only.** Presses are ignored while the callback is still running. |
| `Modes` | `{ "Always", "Toggle", "Hold" }` | Determines what modes the right-click menu lists. The `Mode` you pick is always listed, so `Mode = "Press"` works without listing it. |
| `Disabled` | `false` | The keybind cannot be changed or used, and its badge is dimmed. |
| `NoUI` | `false` | Keeps the keybind out of the [Keybind Menu](#the-keybind-menu). |
| `Blacklist` | `{}` | Keys that cannot be bound, e.g. `{ "W", "A", "S", "D", "MB1" }`. Pressing one while binding flashes the badge red and keeps waiting. |
| `Callback` | `function() end` | Called with the state when it changes (Press mode: `true` on every press). |
| `ChangedCallback` | `function() end` | Called with `(key, mode)` when the key or the mode changes. |
| `Clicked` | `function() end` | Called when the badge is clicked. |

## Modes

| Mode | Behavior |
| ---- | -------- |
| `Toggle` | Every press *toggle*s the state. |
| `Hold` | Active while the key is *held* down. |
| `Always` | *Always* active. The key is ignored. |
| `Press` | Fires the callback once per *press*. The state is only `true` while the callback runs. |

Keys typed into a TextBox, and presses over the Lucent window, are ignored. A keybind with no key (`"None"`) never fires. Its badge shows the Lucide `square-plus` icon instead of text.

<img width="236" height="176" alt="image" src="https://github.com/user-attachments/assets/d8186151-688f-4aa2-92d4-b80094225e5f" />

## Methods

| Method | What it does |
| ------ | ------------ |
| `SetValue(key, mode)` | Sets the key and the mode. `nil` keeps that part as it is. A table also works: `SetValue({ "F", "Hold" })` or `SetValue({ Key = "F", Mode = "Hold" })`. Runs `ChangedCallback` when something changed. |
| `GetState()` | Whether the keybind is active (`Always`: always `true`; disabled: `false`). |
| `SetName(name)` | Updates the keybind's text. |
| `SetNoUI(noUI)` | Shows or hides this keybind in the Keybind Menu. |
| `SetDisabled(disabled)` | Enables or disables the keybind. |
| `OnClick(callback)` | Sets the click callback. |
| `OnChanged(callback)` | Sets the change callback. |
| `SetCallback(callback)` | Sets the state callback. |
| `Destroy()` | Destroys the keybind and removes it from the UI (and from the Keybind Menu). |

`keybind.Value` is the key (`"F"`, `"MB2"`, `"None"`), `keybind.Mode` the mode and `keybind.Instance` the badge.

## The Keybind Menu

<img width="254" height="177" alt="image" src="https://github.com/user-attachments/assets/f44573dd-50f8-4f02-99e3-88282cd74550" />

The Keybind Menu is a floating overlay that lists every registered keybind with its current state. It's created together with the navigation window and is **hidden by default**.

```
[MB2] Auto lockpick safes (Hold)
[X] Increase Number (Press)
```

Active keybinds are bright and others are dimmed. A `Press` keybind lights up for a moment as it fires. Animations: a changed key, name or mode fades to its new text, the active color eases in and out, and lines grow in or shrink away when a keybind is added, removed or hidden with `NoUI`. The badge itself wipes when its key changes.

```lua
Lucent:ToggleKeybindMenu()      -- toggles it
Lucent:ToggleKeybindMenu(true)  -- shows it (false hides it)
Lucent:CreateNavigation({ KeybindMenu = true }) -- or start with it shown
```

`Lucent:ToggleKeybindMenu` also works before `CreateNavigation`; the option is applied when the window is built. The menu object is `Lucent.KeybindMenu` and its Instance is `Lucent.KeybindFrame`:

| Member | What it does |
| ------ | ------------ |
| `SetVisible(visible)` / `ToggleVisible()` / `IsVisible()` | Shows or hides the menu. |
| `SetCollapsed(collapsed)` / `ToggleCollapsed()` / `IsCollapsed()` | Collapsing hides the list and shrinks the frame to the title bar. The chevron in the title bar does the same, and so does a click on the title bar. |
| `SetPosition(position)` / `GetPosition()` | Moves the menu. The title bar also drags it while the Lucent window is open. |
| `VisibleChanged`, `CollapsedChanged` | Signals with the new value. |

Keybinds with `NoUI = true` never appear in the menu.
