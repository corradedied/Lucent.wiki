# Animation

Almost everything in Lucent that changes is **tweened**. This page covers the shared presets, the helper functions you can use for your own elements, and the `animate` convention used across the API.

## The `animate` convention

Methods that change visuals take an optional trailing `animate` argument:

- **Omitted, `nil` or `true`**: animate.
- **`false`**: snap to the new state immediately.

```lua
window:SetWidth(300)          -- eases
window:SetWidth(300, false)   -- snaps
tab:SetWidth(320, false)
label:SetText("Hello", false)
```

Methods that accept it:

| Object | Methods |
| ------ | ------- |
| Window | `SetTitle`, `SetSubtitle`, `SetLogo` (3rd argument), `SetLogoSize`, `SetPosition`, `SetWidth`, `SetCompact`, `ToggleCompact`, `SetCollapsed`, `ToggleCollapsed` |
| Tab | `SetWidth` |
| Label | `SetText`, `SetSize`, `SetWrap`, `SetVisible` |
| Divider | Theme changes only: its colors and text ease to new theme values (it has no methods that animate) |
| Icon | `SetSize` |

Others (for example `window:SetVisible`) always use their built-in animation.

## Presets

`Lucent.Animation.Presets` holds named `TweenInfo` values. Methods accept a preset **name** or a full `TweenInfo`.

| Preset | Time | Style | Used for |
| ------ | ---- | ----- | -------- |
| `Instant` | 0 | none | Snaps that still go through the tween system |
| `Fast` | 0.14 s | Quad Out | Hover and press states, color changes |
| `Smooth` | 0.3 s | Quint Out | General changes, fades, content height |
| `Expand` | 0.42 s | Quint Out | Panels and the tab list unfolding |
| `Collapse` | 0.3 s | Quart InOut | Panels and the tab list folding |
| `Show` | 0.38 s | Quint Out | Menu fading in |
| `Hide` | 0.24 s | Quad Out | Menu fading out |
| `BlurIn` | 0.55 s | Quint Out | Blur and backdrop appearing |
| `BlurOut` | 0.32 s | Quad Out | Blur and backdrop disappearing |
| `Glide` | 0.5 s | Quint Out | Sizes and positions |
| `Page` | 0.3 s | Quint Out | Page fade-in |
| `PageOut` | 0.1 s | Quad Out | Page and text fade-out |
| `Line` | 0.42 s | Quint Out | Sub-tab underline growing |
| `LineOut` | 0.2 s | Quad Out | Sub-tab underline shrinking |

An unknown preset name falls back to `Smooth`.

> [!TIP]
> Presets are looked up when a tween starts. Replacing one (for example `Lucent.Animation.Presets.Glide = TweenInfo.new(0.25, Enum.EasingStyle.Back)`) changes the feel library-wide for animations that start afterwards.

## Functions

### `Animation.To(instance, info, properties) -> Tween`

Tweens `properties` on `instance` and returns the `Tween`.

```lua
local Animation = Lucent.Animation

Animation.To(frame, "Smooth", { BackgroundTransparency = 0.4 })
Animation.To(frame, TweenInfo.new(1, Enum.EasingStyle.Bounce), { Size = UDim2.fromOffset(200, 80) })

local tween = Animation.To(frame, "Glide", { Position = UDim2.fromOffset(40, 40) })
tween.Completed:Wait()
```

**Conflict handling:** before starting, `To` cancels any tween still running on the **same property of the same instance**, so rapid state changes never conflict. Tweens on *different* properties are left alone. A canceled tween leaves the property where it was, and the new tween starts from there.

### `Animation.Snap(instance, properties)`

Sets the properties immediately, **after cancelling** in-progress tweens on those properties.

```lua
Animation.Snap(frame, { Position = UDim2.fromOffset(0, 0) })
```

> [!IMPORTANT]
> Use `Snap` instead of assigning properties directly when a Lucent tween might be running on them. A plain assignment can be overwritten by the tween that is still in progress.

### `Animation.SetText(label, text, instant?)`

Changes a `TextLabel` / `TextButton` / `TextBox` text with a fade: fade out (0.1 s), swap, fade in (0.3 s).

```lua
Animation.SetText(statusLabel, "Connected")
Animation.SetText(statusLabel, "Ready", true) -- no animation
```

- `text` goes through `tostring`.
- Rapid calls keep only the **latest** text.
- If the new text equals the current text, the text just fades back in.
- If the label has no parent, or `instant` is `true`, the text is set directly.
- At the end the text transparency is set to `0`, so do not use it on text you want to keep semi-transparent.

## Where Lucent animates

| Action | What moves |
| ------ | ---------- |
| Menu shown / hidden | Core window and open panels fade, the tab list unfolds or folds, blur and backdrop ease |
| Tab opened / closed | Panel fades and its body expands or collapses; the chevron rotates 90 degrees; the row's accent bar and glow grow or shrink |
| Panel folded | Body collapses into the header |
| Sub-tab selected | Old page fades out, new page fades in, underline grows from the center, the panel eases to the new height |
| Tabs added or removed | The core window eases to its new height |
| Theme changed | Surface, accent, text and glass colors ease to the new values |
| Window changes | Title/subtitle crossfade, logo resizing, width, position, compact and collapsed transitions |
| Dragging | Windows ease toward the pointer and glide to a stop (see [Dragging and Placement](Dragging-and-Placement)) |

![Menu open and close](https://github.com/user-attachments/assets/1f96f93f-f9ef-43d9-a72d-37358e415905)

## Edge cases and reminders

> [!IMPORTANT]
> - **Snaps cancel tweens; tweens cancel tweens.** If something seems to ignore your property change, a tween on that property may be overwriting it. Use `Animation.Snap`.
> - **Tween completion signals** (`tween.Completed`) report `Enum.PlaybackState.Cancelled` when a conflicting tween replaced yours. Check the state if you do work on completion.
> - **Destroyed instances** simply stop mattering; no cleanup is needed for the tween records.
> - **Animation bookkeeping uses weak references**, so it never keeps an instance alive longer than it has to.
