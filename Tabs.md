# Tabs

<img width="237" height="231" alt="image" src="https://github.com/user-attachments/assets/d599739a-6fe0-478b-8ef2-17a1990c6adb" />
<img width="239" height="557" alt="image" src="https://github.com/user-attachments/assets/8310c728-2dc6-4380-b730-abbc5c501b19" />
<img width="236" height="43" alt="image" src="https://github.com/user-attachments/assets/1f393f0d-1e94-48c3-8fea-a267e9c993ff" />

A **tab** connects one row in the [core window](Navigation-Window) to one floating **panel**. You create tabs with `window:CreateTab`, fill them through `tab:GetContainer()`, and open or close them from code or by clicking the row.

```lua
local combat = window:CreateTab({
	Name = "Combat",
	Icon = "lucent/assets/prism_combat.png",
	IconTint = false,
	Open = true,
})
```

## Creating a tab

`window:CreateTab(config)` (alias `AddTab`):

| Key | Type | Default | Description |
| --- | ---- | ------- | ----------- |
| `Name` | `string` | required | Row label and panel title. |
| `Icon` | icon source | `nil` | A Lucide icon name (`"home"`) or any other source. See [Icons and Assets](Icons-and-Assets). `nil` shows a lettered badge made from the first letter of the name. |
| `IconTint` | `boolean` | `true` | `true`: the icon is tinted with the text color (accent color while the tab is open). `false`: the icon keeps its own colors. |
| `Open` | `boolean` | `false` | Open the panel right away. |

## Fields

| Field | Description |
| ----- | ----------- |
| `Window` | The owning navigation window. |
| `Name` | Current name. |
| `Icon`, `IconTint` | Current icon source and tint setting. |
| `Order` | Creation number (1, 2, 3, ...). Used for row order and first placement, and reserved for future auto-sorting. |
| `Button` | The row in the core window (see [below](#the-row-tabbutton)). |
| `Panel` | The floating panel (see [below](#the-panel-tabpanel)). |
| `SubTabs` | Array of sub-tabs. Prefer `GetSubTabs()`. |

Signals: `Opened`, `Closed`, `SubTabChanged`. See [Events and Signals](Events-and-Signals).

## Methods

### Opening and closing

| Method | Description |
| ------ | ----------- |
| `Open()` | Opens the panel. The first time, it is placed automatically and raised above other panels. Fires `Opened`. |
| `Close()` | Folds the panel up and fades it out. Fires `Closed`. |
| `Toggle()` | Opens if closed, closes if open. This is what clicking the row does. |
| `IsOpen() -> boolean` | Whether the tab is logically open. |

`Open` and `Close` do nothing if the tab is already in that state or has been destroyed.

### Content

| Method | Description |
| ------ | ----------- |
| `GetContainer() -> Frame` | The frame to parent elements into. Elements here appear on **every** sub-tab page. |
| `AddLabel(config?) -> Label` | Adds a [Label](Labels) to the container. |
| `AddDivider(config?) -> Divider` | Adds a [Divider](Dividers) to the container. |

### Look

| Method | Description |
| ------ | ----------- |
| `SetName(name)` | Renames the tab. Updates the row, the panel title and instance names. `window:GetTab` uses the new name. |
| `SetIcon(icon, tint?)` | Changes the icon on both the row and the panel header. `tint` is optional; leaving it `nil` keeps the current setting. |
| `SetIconTint(tint)` | Animates between tinted and untinted icons. |
| `SetWidth(width, animate?)` | Resizes the **panel** (default width is 240). Glides unless `animate` is `false`. |

### Sub-tabs

`AddSubTab`, `GetSubTab`, `GetSubTabs`, `GetSelectedSubTab`, `SelectSubTab`, `RemoveSubTab`: see [Sub-Tabs](Sub-Tabs).

### Destroying

`tab:Destroy()` tears down the tab's own row, panel and sub-tabs. To remove a tab properly, use **`window:RemoveTab(tab)`**, which also updates `window.Tabs` and fires `TabRemoved`.

## The row (`TabButton`)

`tab.Button` is the row in the core window. It is a pane of glass: faint at rest, brighter on hover, accent-tinted while the panel is open. A small glowing accent bar appears on its left edge while open.

| Field | Description |
| ----- | ----------- |
| `Root` | The `TextButton` (named `Tab_<Name>`). |
| `Icon` | The row's icon object. |
| `Label` | The name `TextLabel`. |
| `Chevron` | The arrow. It points right when closed and rotates **90 degrees** to point down when open. |
| `Clicked` | Signal fired when the row is clicked. |

A row that is pressed and then released somewhere else (or whose cursor leaves) returns to its normal state immediately.

## The panel (`TabPanel`)

`tab.Panel` is the floating, draggable surface the tab opens.

| Field / Method | Description |
| -------------- | ----------- |
| `Root` | The panel's `CanvasGroup`. |
| `Content` | The frame returned by `tab:GetContainer()`. |
| `Strip` | The sub-tab button strip (a `ScrollingFrame`). |
| `Title`, `Icon`, `Chevron` | Header parts. |
| `Shown` | `true` while the tab is open. |
| `MenuVisible` | `true` while the whole menu is showing. |
| `Collapsed` | `true` while the panel is folded into its header. |
| `Placed` | `true` once the panel has a position. |
| `CollapsedChanged` | Signal `(collapsed)`. |
| `SetPosition(x, y)` | Places the panel and marks it as placed. |
| `SetCollapsed(collapsed)` | Folds or unfolds the body. |

### Header behavior

- **Drag** the header to move the panel. It is raised above the others as soon as you press.
- **Click** the header (less than 4 pixels of movement) to fold or unfold the body.
- The header never moves while the body expands or collapses; only the body changes height.

### How the panel behaves

- The panel is as tall as its header plus its content. When content grows or shrinks (elements added, labels changing size, pages switching) the body eases to the new height.
- When the **menu** is hidden, panels fade out with it but keep their open and folded state.
- Panels start at an automatic position the first time they open. See [Dragging and Placement](Dragging-and-Placement#first-open-placement).

## Sizing

```lua
tab:SetWidth(320)         -- glides
tab:SetWidth(320, false)  -- snaps
```

Automatic placement always assumes the **default** panel width, so panels you widen can overlap their neighbors on first open. Position them yourself with `tab.Panel:SetPosition(x, y)` if that matters.

## Edge cases and reminders

> [!IMPORTANT]
> - **`Open = true` fires `Opened` before you can listen.** Read `tab:IsOpen()` instead.
> - **A tab opened while the menu is hidden** reports `IsOpen() == true` but isn't created until the menu is shown.
> - **An empty tab** opens as just its header. Add something to its container.
> - **Folding only works while the tab is open.** Re-opening a tab always unfolds it.
> - **Elements must fill the width yourself.** The container lists children vertically with 4 pixels between them; use `UDim2.new(1, 0, 0, height)` for full-width rows.
> - **`Order` numbers are never reused.** Removing tab 2 of 3 leaves orders 1 and 3.
> - **Tab names are unique.** Two tabs cannot share a name.
> - **Panels are `CanvasGroup`s**, so anything inside is clipped to the panel. A popup that extends beyond the panel's edges would be cut off.
> - **Icon tint multiplies colors.** Tinting works best with single-color (white) icons; use `IconTint = false` for colored artwork.
