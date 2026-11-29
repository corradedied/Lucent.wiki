# Navigation Window

The **navigation window** (class `Window`) is the object returned by `Lucent:CreateNavigation`. It is the core of a Lucent interface: a header with the logo and title, a vertical list of tab rows, and control over visibility, blur, cursor and tab creation.

```lua
local window = Lucent:CreateNavigation({ Title = "My Script" })
```

## Anatomy

```text
┌──────────────────────────┐
│ [logo]  Title            │  <- header (drag handle)
│         Subtitle         │
├──────────────────────────┤  <- divider
│ [icon]  Combat        >  │  <- tab rows (click to open the panel)
│ [icon]  Visuals       v  │     chevron turns down while a panel is open
│ [icon]  Misc          >  │
└──────────────────────────┘
```

The window is as tall as its header plus its tab list. When tabs are added or removed the window eases to its new height.

## Fields

| Field | Type | Description |
| ----- | ---- | ----------- |
| `Gui` | `ScreenGui` | The screen GUI holding everything. Also `window:GetGui()`. |
| `Root` | `CanvasGroup` | The core window's frame (named `Core`). |
| `Tabs` | `{ Tab }` | Tabs in creation order. Read it; use `CreateTab` and `RemoveTab` to change it. |
| `Blur` | table | The blur/backdrop controller. Use `SetBlur` and `SetBlurSize` instead of touching it directly. |

Signals: `TabAdded`, `TabRemoved`, `VisibleChanged`, `CollapsedChanged`, `CompactChanged`, `Destroyed`. See [Events and Signals](Events-and-Signals).

## Header

| Method | Description |
| ------ | ----------- |
| `SetTitle(text, animate?)` | Changes the title. The text fades out, swaps and fades back in. `text` is converted with `tostring`; `nil` becomes an empty string. |
| `SetSubtitle(text, animate?)` | Sets the subtitle. `nil` or `false` hides it. Hidden while in compact mode. |
| `SetLogo(source, tint?, animate?)` | Sets the logo to any [icon source](Icons-and-Assets). `false` removes it. Pass `Lucent.Icons.Logo` to bring back the built-in mark. |
| `SetLogoSize(size, animate?)` | Resizes the logo (clamped to **16 to 96**). The header, logo and text re-layout together. |
| `SetLogoTint(tint)` | Animates the logo between keeping its own colors (`false`) and taking the accent color (`true`). |

```lua
window:SetTitle("Prism")
window:SetSubtitle("Beta build")
window:SetLogo("Lucent/assets/prism_logo.png")
window:SetLogoSize(48)
window:SetLogoTint(true)
```

> [!IMPORTANT]
> `SetLogo`'s `tint` argument is **not remembered**. Each call without `tint = true` makes the logo keep its own colors, so call `SetLogoTint(true)` again after changing a logo you want tinted.

A soft accent-colored halo sits behind the logo and follows the accent color.

## Position and size

| Method | Description |
| ------ | ----------- |
| `SetPosition(position, animate?)` | Moves the window to a `Vector2` of pixel offsets. Glides by default. |
| `GetPosition() -> Vector2` | The window's **current** position. During a glide this is the in-between value, not the destination. |
| `SetWidth(width, animate?)` | Sets the regular (non-compact) width. Eases by default. |

```lua
window:SetPosition(Vector2.new(300, 140))          -- glides
window:SetPosition(Vector2.new(24, 72), false)     -- snaps
window:SetWidth(300)
```

- Coordinates start at the **true top-left of the screen**; the Roblox top-bar inset is ignored.
- `SetPosition` and `Position` do **not** keep the window on screen. If you move it entirely off-screen, the header is out of reach and you cannot drag it back.
- `SetWidth` stores the width even while compact; it is applied when compact mode is turned off.
- Tab panels have their own width. See [`Tab:SetWidth`](Tabs#sizing).

## Compact mode

Compact mode shows **icons only**: the header keeps just the logo, every tab row keeps just its icon, and the window narrows.

| Method | Description |
| ------ | ----------- |
| `SetCompact(compact, animate?)` | Turns compact mode on or off. Fires `CompactChanged`. |
| `IsCompact() -> boolean` | Current state. |
| `ToggleCompact(animate?)` | Flips the state. |

```lua
window:SetCompact(true)  -- text fades out, tab icons center, the window narrows
```

- The compact width is **calculated**, not set: roughly the logo size plus 28 pixels (never less than 58). A bigger logo makes a wider compact window.
- Tabs created **while compact** are compacted automatically.
- Give every tab an `Icon` if you plan to use compact mode. A tab without one shows a lettered badge, which still works but looks generic.
- The subtitle is hidden while compact.

## Collapsing

`SetCollapsed(true)` folds the whole tab list up into the header (the header and divider stay). Open panels are not affected.

| Method | Description |
| ------ | ----------- |
| `SetCollapsed(collapsed, animate?)` | Fold or unfold. Fires `CollapsedChanged`. |
| `IsCollapsed() -> boolean` | Current state. |
| `ToggleCollapsed(animate?)` | Flips the state. |

> [!NOTE]
> The collapsed state is remembered across hiding and showing the menu.

## Visibility

| Method | Description |
| ------ | ----------- |
| `SetVisible(visible)` | Shows or hides the **whole menu**: the core window and all open panels fade, the blur eases, the cursor is unlocked or released. |
| `Show()` / `Hide()` / `Toggle()` | Shortcuts. |
| `IsVisible() -> boolean` | Current state. |
| `SetToggleKey(key)` | `Enum.KeyCode`, its name as a string, or `false` to disable the hotkey. |
| `GetToggleKey() -> Enum.KeyCode?` | The current key, or `nil` when disabled. |
| `SetBlur(enabled, size?)` | Turns the background blur on or off. A `size` also overrides the strength. |
| `SetBlurSize(size)` | Overrides the blur strength; `nil` goes back to the theme's `BlurSize`. |
| `SetUnlockCursor(enabled)` / `GetUnlockCursor()` | Whether the mouse is unlocked and shown while the menu is open. |

Details, timings and edge cases are on [Menu Visibility, Blur and Cursor](Menu-Visibility-Blur-and-Cursor).

## Dragging

| Method | Description |
| ------ | ----------- |
| `SetDraggable(enabled)` / `IsDraggable()` | Enables or disables dragging of the **core window**. |
| `SetDragSmoothing(smoothing)` / `GetDragSmoothing()` | Follow speed for the core window **and every tab panel**. A number, `false` (instant) or `nil` (default, 20). |
| `Raise(guiObject)` | Brings a window or panel above everything else. |

> [!NOTE]
> `Draggable` and `SetDraggable` only control the **core window**. Tab panels stay draggable. Smoothing, on the other hand, is shared by all of them.

## Tabs

| Method | Description |
| ------ | ----------- |
| `CreateTab(config) -> Tab` | Creates a tab. `AddTab` is an identical alias. |
| `RemoveTab(tab)` | Removes a tab (takes the `Tab` object, not a name). |
| `GetTab(name) -> Tab?` | First tab with exactly that name, or `nil`. |
| `GetTabs() -> { Tab }` | All tabs in creation order. |
| `GetList() -> Frame` | The frame that holds the tab rows. |
| `PlaceTab(tab)` | Assigns a panel its first position. Called automatically when a tab is first opened. |

`config` for `CreateTab`:

| Key | Type | Default | Description |
| --- | ---- | ------- | ----------- |
| `Name` | `string` | required | Shown on the row and the panel header. A missing or non-string name raises `Lucent: AddTab expects { Name = string, Icon = ... }`. |
| `Icon` | icon source | `nil` | Any [icon source](Icons-and-Assets). `nil` shows a lettered badge. |
| `IconTint` | `boolean` | `true` | Whether the icon takes the text/accent color. Use `false` for full-color icons. |
| `Open` | `boolean` | `false` | Opens the panel immediately. |

```lua
local tab = window:CreateTab({ Name = "Combat", Icon = 6031094678, Open = true })
window:RemoveTab(tab) -- fires TabRemoved
```

More on tabs: [Tabs](Tabs).

## Destroying

`window:Destroy()` destroys every tab, fires `Destroyed`, releases the blur, cursor handling, drag handling and all connections. It is safe to call more than once. Prefer `Lucent:Destroy()` when you are done with the library entirely, because it also clears `getgenv().Lucent`.

## Edge cases and reminders

> [!IMPORTANT]
> - **Initial state does not fire events.** The first show during `CreateNavigation` and `Visible = false` happen before you hold the window, so connect your listeners and then read `window:IsVisible()`.
> - **Toggle key ignores "processed" input.** Typing in a `TextBox` (including chat) or pressing a key the game already consumed will not toggle the menu. Only the key itself is checked: no mouse buttons, no modifier combinations.
> - **One navigation window at a time.** Creating another destroys the first.
> - **Use `RemoveTab`** to remove tabs so `window.Tabs` stays correct and `TabRemoved` fires.
> - **Tab names are not unique.** `GetTab` returns the first match; renaming with `Tab:SetName` is what `GetTab` uses afterward.
> - **Collapsed and compact are independent.** A window can be both.
