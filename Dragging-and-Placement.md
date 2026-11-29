# Dragging and Placement

How windows move, how they are kept on screen, and where tab panels appear the first time they open.

## Dragging

- **Core window**: drag by its **header** (logo and title area).
- **Tab panel**: drag by its **header**. A press that moves less than **4 pixels** counts as a **click**, which folds or unfolds the panel instead.
- Works with **mouse and touch**.
- Pressing a header **raises** that window above all the others.

### Smooth dragging

Windows do not stick rigidly to the pointer. They **ease toward it** and glide to a stop after release.

| Setting | Meaning |
| ------- | ------- |
| `DragSmoothing = 20` (default) | The window covers roughly 63% of the remaining gap every 1/20 of a second |
| Higher number | Tighter, closer to instant |
| `0` or `false` | Instant, native-feeling dragging |

```lua
local window = Lucent:CreateNavigation({ DragSmoothing = 12 })

window:SetDragSmoothing(30)
window:SetDragSmoothing(false) -- instant
window:SetDragSmoothing(nil)   -- back to the default
print(window:GetDragSmoothing())
```

This setting is shared by the core window and **every tab panel**, and it can be changed live (even mid-drag).

Details of the motion:

- Positions land on whole pixels.
- Once the window is within half a pixel of its goal it snaps onto it and the animation stops.
- A single long frame is limited to 1/20 s of movement, so a lag spike cannot throw a window across the screen.
- If you move a window with `SetPosition` after a drag, your move wins and the drag animation stops.

### Enabling and disabling

```lua
window:SetDraggable(false)  -- core window can no longer be dragged
print(window:IsDraggable())
```

> [!NOTE]
> `Draggable` and `SetDraggable` control the **core window only**. Tab panels remain draggable.

### Keeping windows on screen

While dragging, a window is limited by the screen:

- It can **never go above the top edge** and never lower than **60 pixels from the bottom**.
- Horizontally it may extend past either side, but at least **60 pixels** always stay on screen so it can be grabbed again.

Positions set from code (`CreateNavigation({ Position = ... })`, `window:SetPosition`, `tab.Panel:SetPosition`) are **not** limited. A window placed fully off-screen cannot be dragged back.

## Stacking order

Every window and panel owns two layers (the window and its shadow). `window:Raise(guiObject)` moves one above all others; it happens automatically when you press a header and when a tab is opened.

## First-open placement

Panels do not have a position until they are first opened. Then `Window:PlaceTab` places them in a row to the **right of the core window**, in **creation order**:

1. Start `Gap` (14 px) to the right of the core window.
2. Each panel takes a slot `PanelWidth + Gap` (254 px) wide.
3. If the row would leave the screen, placement **wraps** to the next row, shifted down by 56 px (a small cascade).
4. The final position is kept fully on screen.

The slot is based on the tab's **`Order`** (its creation number), not on the order you open them. Opening tab 3 first still puts it in slot 3.

```lua
-- Pin a panel yourself before (or instead of) the automatic placement:
tab.Panel:SetPosition(500, 120)
```

Once a panel has a position (automatic or set by you), later opens reuse it.

> [!IMPORTANT]
> - Placement is computed from where the core window is **at the moment of opening**. Move the core window first and panels line up next to its new position.
> - Placement assumes the **default** panel width. Panels widened with `Tab:SetWidth` can overlap neighbors; place them yourself if it matters.
> - `Order` numbers are never reused, so removing tabs leaves gaps in the slots.
> - The automatic sort-by-creation-order of existing panels is **not implemented yet**; it is on the [Roadmap](Roadmap).
