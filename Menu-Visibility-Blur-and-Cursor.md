# Menu Visibility, Blur and Cursor

Showing and hiding the menu does four things at once: it fades the windows, eases the background blur and tint, unlocks the mouse, and tells your code. This page explains each part.

![Menu open and close](https://github.com/user-attachments/assets/1f96f93f-f9ef-43d9-a72d-37358e415905)

## Showing and hiding

```lua
window:Show()
window:Hide()
window:Toggle()
window:SetVisible(true)
print(window:IsVisible())

window.VisibleChanged:Connect(function(visible)
	print("menu is now", visible and "shown" or "hidden")
end)
```

When the menu **hides**:

0. Whatever floating list or dialog is open (a dropdown list, a keybind's mode menu, a colorpicker dialog, etc.) closes first, so nothing stays on screen over the game.
1. The core window fades out (0.24s) and its tab list **folds up into the header**.
2. Every panel fades out, keeping its open and folded state.
3. The blur and backdrop ease out (0.32s) and the blur effect is then disabled.
4. The cursor is released.
5. `VisibleChanged(false)` fires. Once the fade finishes the core window is made invisible.

When it **shows**, the reverse happens: the tab list unfolds downward from the header while the window fades in (0.38s), panels of open tabs fade in, the blur eases in (0.55s), and the cursor is unlocked.

A request to show or hide while it is already in that state does nothing and fires no event.

## The toggle key

```lua
window:SetToggleKey(Enum.KeyCode.Insert)
window:SetToggleKey("RightControl")   -- a KeyCode name
window:SetToggleKey(false)            -- no hotkey; use window:Toggle() yourself
print(window:GetToggleKey())          -- Enum.KeyCode or nil
```

- The default is **Right Shift**.
- Only the key itself is checked. Mouse buttons and key combinations are not supported.
- Input that was already **processed** (e.g. typing in a TextBox or chat) is ignored.
- An invalid `KeyCode` name falls back to Right Shift.

> [!TIP]
> If the game uses your key (Right Shift is commonly bound to sprint), pick another with `SetToggleKey`, or disable it and call `window:Toggle()` from your own input handling.

## Background blur and backdrop

While the menu is open Lucent applies these effects:

| Effect | What it is | Controlled by |
| ------ | ---------- | ------------- |
| **Native blur** | A `UIBlur` on each panel that blurs the game and the UI behind it, fading with the panel | `Blur` option, `SetBlur`, theme `BlurStrength`, `BlurColor`, and `BlurTransparency` |
| **Screen blur** | A `BlurEffect` in `Lighting` that blurs the whole game, easing from 0 up to the blur size | `Blur`, `BlurSize` options, `SetBlur`, `SetBlurSize`, theme `BlurSize` |
| **Backdrop** | A full-screen dark tint behind the panels | theme `BackdropColor` and `BackdropTransparency` |

`Blur` picks which ones are used:

| Value | Native blur | Screen blur |
| ----- | ----------- | ----------- |
| `true` or `"Auto"` (default) | Yes | Yes, until Roblox draws `UIBlur` in live games |
| `"Native"` | Yes | No |
| `"Screen"` | No | Yes |
| `false` | No | No |

> [!IMPORTANT]
> **`UIBlur` isn't drawn in live games yet**, so `"Native"` shows no blur there for now. See [Effects](Effects#uiblur-is-not-live-yet).

```lua
window:SetBlur("Screen")     -- only the full-screen blur
window:SetBlur(false)        -- blur off (the backdrop tint still shows)
window:SetBlur(true, 30)     -- on, and override the strength
window:SetBlurSize(12)       -- override the strength only
window:SetBlurSize(nil)      -- follow the theme's BlurSize again

Lucent.Theme.Set("BackdropTransparency", 1)  -- no tint
Lucent.Theme.Set("BlurSize", 28)             -- default strength for windows that don't override it
```

Rules:

- `BlurSize` is the strength of the screen blur, clamped to **0 to 56**. `0` turns the native blurs off too.
- `SetBlur(enabled)` without a size leaves any size override untouched.
- The blur and the tint are **independent**: `Blur = false` removes only the blur; set `BackdropTransparency = 1` to remove the tint.
- Theme changes to `BlurSize`, `BackdropTransparency` and `BackdropColor` apply automatically while the menu is open.
- The `BlurEffect` has a random name and is created when first needed. If the game deletes it, Lucent creates it again the next time it is needed.

> [!WARNING]
> The **ScreenGui** is protected as well as the executor allows (see [Executor Compatibility](Executor-Compatibility)), but the **`BlurEffect` is in `Lighting`** where the game can see it. Games that watch `Lighting` may react to it.

## Cursor unlock

With `UnlockCursor = true` (default), the mouse is unlocked and shown while the menu is open.

```lua
window:SetUnlockCursor(false)
print(window:GetUnlockCursor())
```

How it works:

- When the menu opens, Lucent remembers the current mouse behavior and icon visibility.
- On every frame, after the game's camera has run (last render priority), it forces the mouse to be free and visible.
- When the menu closes (or the window is destroyed), the remembered behavior and visibility are restored immediately.
- Turning `UnlockCursor` off while the menu is open releases the mouse right away; turning it on locks the behavior in when the menu is open.

> [!IMPORTANT]
> While the menu is open, Lucent overrides the game's mouse settings every frame. If your own script manages the mouse (a custom camera, a crosshair mode), set `UnlockCursor = false` and handle the cursor yourself.

## Edge cases and reminders

> [!IMPORTANT]
> - The **initial** show during `CreateNavigation` fires no `VisibleChanged`; read `IsVisible()`.
> - With `Visible = false` the menu is created hidden: no blur, no cursor change.
> - Opening a tab while the menu is hidden does not draw its panel until the menu is shown.
> - Destroying the window while it is open removes the blur and releases the cursor immediately (no fade).
> - The collapsed state of the core window survives hiding and showing.
