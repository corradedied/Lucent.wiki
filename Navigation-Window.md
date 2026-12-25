# Navigation Window

<img width="240" height="275" alt="image" src="https://github.com/user-attachments/assets/45248f86-149c-4e14-a68f-e31366d77e38" />

The **navigation window** (class `Window`) is the object returned by `Lucent:CreateNavigation`. It is the core of a Lucent interface: a header with the logo and title, a vertical list of tab rows, and control over visibility, blur, cursor and tab creation.

```lua
local window = Lucent:CreateNavigation({ Title = "My Script" })
```

## Creating the window

`Lucent:CreateNavigation(options?)` builds the window and returns it. It takes **one optional table**. Every key is optional, so `Lucent:CreateNavigation()` works too.

```lua
local window = Lucent:CreateNavigation({
	Title = "Prism",
	Subtitle = "Beta build",
	Logo = "Prism/assets/prism_logo.png",
	LogoSize = 44,
	Position = Vector2.new(24, 72),
	Width = 260,
	Compact = false,
	Draggable = true,
	DragSmoothing = 20,
	UnlockCursor = true,
	ToggleKey = Enum.KeyCode.Insert,
	Visible = true,
	Blur = true,
	BlurSize = 26,
	Theme = { Accent = Color3.fromRGB(255, 120, 170) },
})
```

### Options

The last column is the method that changes the same setting after the window exists.

#### Header

| Option | Type | Default | Description | Change later with |
| ------ | ---- | ------- | ----------- | ----------------- |
| `Title` | `string` | `"Lucent"` | Header title. | `SetTitle` |
| `Subtitle` | `string` | `nil` | Smaller text under the title. `nil` or empty hides it. | `SetSubtitle` |
| `Logo` | icon source or `false` | `nil` | `nil` = the built-in Lucent mark, `false` = no logo, otherwise any [icon source](Icons-and-Assets). | `SetLogo` |
| `LogoSize` | `number` | `40` | Logo size in pixels. | `SetLogoSize` |

#### Layout

| Option | Type | Default | Description | Change later with |
| ------ | ---- | ------- | ----------- | ----------------- |
| `Position` | `Vector2` | `Vector2.new(24, 72)` | Pixel position of the window's top-left corner, measured from the screen's top-left. | `SetPosition` |
| `Width` | `number` | `240` | Width in pixels while not compact. | `SetWidth` |
| `Compact` | `boolean` | `false` | Start in [compact mode](#compact-mode) (icons only). | `SetCompact` |

#### Interaction

| Option | Type | Default | Description | Change later with |
| ------ | ---- | ------- | ----------- | ----------------- |
| `Draggable` | `boolean` | `true` | Whether the **core window** can be dragged by its header. | `SetDraggable` |
| `DragSmoothing` | `number` or `false` | `20` | How tightly windows follow the pointer while dragging. Higher is tighter; `0` or `false` drags instantly. Applies to the core window **and** every tab panel. | `SetDragSmoothing` |
| `UnlockCursor` | `boolean` | `true` | Unlock and show the mouse while the menu is open, even in first person or shift lock. | `SetUnlockCursor` |
| `ToggleKey` | `Enum.KeyCode`, `string` or `false` | `Enum.KeyCode.RightShift` | Hotkey that toggles the menu. A string is a `KeyCode` name such as `"Insert"`; `false` disables the hotkey. | `SetToggleKey` |

#### Menu

| Option | Type | Default | Description | Change later with |
| ------ | ---- | ------- | ----------- | ----------------- |
| `Visible` | `boolean` | `true` | Whether the menu starts shown. `false` creates it hidden. | `Show`, `Hide`, `SetVisible` |
| `Blur` | `boolean`, `"Auto"`, `"Native"`, or `"Screen"` | `true` (`"Auto"`) | Background blur while the menu is open. See [the modes](Menu-Visibility-Blur-and-Cursor#background-blur-and-backdrop). | `SetBlur` |
| `BlurSize` | `number` | the theme's `BlurSize` (20) | Blur strength for this window. | `SetBlurSize` |
| `Quality` | `"High"` / `"Low"` | `"High"` | Low turns off the real-time blur, the glass layers, the shadows and the extra search effects. It is global, same as `Lucent:SetQuality`. See [Performance and Quality](Performance-and-Quality) (with the measured saving). | `Lucent:SetQuality` |

#### Elements

| Option | Type | Default | Description | Change later with |
| ------ | ---- | ------- | ----------- | ----------------- |
| `RainbowResetsColor` | `boolean` | `false` | When a [Colorpicker](Colorpickers#rainbow)'s rainbow is disabled, its color is restored back to its `Default` instead of staying where the rainbow stopped. | `Lucent.Colorpicker.ResetOnRainbowOff` |

#### Notifications

| Option | Type | Default | Description | Change later with |
| ------ | ---- | ------- | ----------- | ----------------- |
| `Notifications` | table | `{}` | All the [notification](Notifications) options in one table, each optional: `Side`, `Cap`, `Priority`, `CloseMethod`, `OnError`. | `Lucent:SetNotifySide`, `SetNotifyCap`, `SetNotifyPriority`, `SetNotifyCloseMethod` |

#### Search

| Option | Type | Default | Description | Change later with |
| ------ | ---- | ------- | ----------- | ----------------- |
| `Search` | `boolean` or table | `true` | The global [search bar](Search): docked at the top of the window, a floating pill, or at a set position. `false` disables it. Keys: `Enabled`, `Position`, `AnchorPoint`, `Offset`, `Width`, `Placeholder`, `MaxResults`, `Draggable`, `HighlightDuration`, `FocusKey`. | `window.Search:SetPosition`, `SetEnabled`, `SetPlaceholder`, etc. |

#### Theme

| Option | Type | Default | Description | Change later with |
| ------ | ---- | ------- | ----------- | ----------------- |
| `Theme` | table | `nil` | [Theme keys](Theming) applied before the window is built, so it is created with these colors. | `Lucent.Theme.Set` / `Apply` |

### Option notes

- **Unknown option names** don't error: Lucent warns (`Lucent: CreateNavigation ignored unknown option "Titel"`) and carries on, which catches typos. Passing anything other than a table or `nil` raises an error.
- **`LogoSize`** is used as given at creation. `SetLogoSize` clamps to **16 to 96**, so stay inside that range in both places.
- **`ToggleKey` strings** must be valid `Enum.KeyCode` names. An unknown name prints a warning and falls back to **Right Shift**.
- **`Position`** is not clamped, so a position outside the screen is accepted.
- **`Visible = false`** creates the window hidden: no blur and no cursor change. Reveal it with `window:Show()` or the toggle key.
- **`Theme` values persist** in the shared theme, and `Lucent.Theme.Reset()` later restores the **library defaults**, not the values you passed here.

### What construction does

1. Checks that `options` is `nil` or a table.
2. Warns about unknown option names.
3. **Destroys the existing navigation window**, if there is one (see [Replacing and destroying](Lucent-API#replacing-and-destroying)).
4. Applies `options.Theme` to the shared theme.
5. Creates the `ScreenGui` in the safest parent the executor offers ([Executor Compatibility](Executor-Compatibility#where-the-interface-is-parented)).
6. Builds the header, the tab list, the blur and the cursor and drag handling from your options.
7. Shows the menu unless `Visible = false`.
8. Stores the window as `Lucent.Navigation` and clears it again when the window's `Destroyed` signal fires.

If building fails, the half-built GUI is removed and the original error is rethrown.

The window is as tall as its header plus its tab list. When tabs are added or removed the window eases to its new height.

## Fields

| Field | Type | Description |
| ----- | ---- | ----------- |
| `Gui` | `ScreenGui` | The screen GUI holding everything. Also `window:GetGui()`. |
| `Root` | `CanvasGroup` | The core window's frame (named `Core`). |
| `Tabs` | `{ Tab }` | Tabs in creation order. Read it; use `CreateTab` and `RemoveTab` to change it. |
| `Dialogs` | `{ Dialog }` | The [dialogs](Dialogs) that are open. |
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
window:SetLogo("lucent/assets/prism_logo.png")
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
| `SetBlur(enabled, size?)` | Turns the background blur on or off, or picks its mode (`"Auto"`, `"Native"`, `"Screen"`). A `size` also overrides the strength. |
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

`config` takes `Name`, `Icon`, `IconTint` and `Open`; each key is described on [Tabs](Tabs#creating-a-tab). A missing or non-string `Name` raises `Lucent: AddTab expects { Name = string, Icon = ... }`.

```lua
local tab = window:CreateTab({ Name = "Combat", Icon = "swords", Open = true })
window:RemoveTab(tab) -- fires TabRemoved
```

More on tabs: [Tabs](Tabs).

## Dialogs

| Method | Description |
| ------ | ----------- |
| `AddDialog(config) -> Dialog` | Opens a modal [dialog](Dialogs). Alias: `CreateDialog`. |
| `GetDialogs() -> { Dialog }` | The dialogs that're open. |
| `DismissDialogs(animate?)` | Closes every open dialog (instantly unless `animate` is `true`). |

```lua
local dialog = window:AddDialog({ Title = "Sure?", Description = "This can't be undone.", FooterButtons = { Yes = { Variant = "Primary" } } })
```

## Destroying

`window:Destroy()` dismisses every open dialog, destroys every tab, fires `Destroyed`, releases the blur, cursor handling, drag handling and all connections, and destroys the window's `ScreenGui`. Prefer `Lucent:Destroy()` when you're done with the library entirely, because it also clears `getgenv().Lucent`.

## Edge cases and reminders

> [!IMPORTANT]
> - **Initial state does not fire events.** The first show during `CreateNavigation` and `Visible = false` happen before you hold the window, so connect your listeners and then read `window:IsVisible()`.
> - **Toggle key ignores "processed" input.** Typing in a `TextBox` (including chat) or pressing a key the game already processed will not toggle the menu. Only the key itself is checked: no mouse buttons, no modifier combinations.
> - **One navigation window at a time.** Creating another destroys the first.
> - **Use `RemoveTab`** to remove tabs so `window.Tabs` stays correct and `TabRemoved` fires.
> - **Tab names are not unique.** `GetTab` returns the first match; renaming with `Tab:SetName` is what `GetTab` uses afterward.
> - **Collapsed and compact are independent.** A window can be both.
