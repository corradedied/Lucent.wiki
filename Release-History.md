# Release History

A summary of the repository's changelog. The full text is in [`CHANGELOG.md`](https://github.com/corradedied/Lucent/blob/main/CHANGELOG.md).

## Unreleased

- **Label**, the first component (`src/Elements/Label.lua`). RichText on by default; methods `SetText`, `SetSize`, `SetWrap`, `SetVisible`, `Destroy` that animate by default. A hidden label no longer takes space.
- **`Label:SetWrap`**: typing animation when wrapping turns off (deletes backwards, then `...`) and on (types back in).
- **`Tab:CreateLabel`** and **`SubTab:CreateLabel`**, and `Lucent.Label` exposing the class. `Lucent.d.luau` gains the label types.
- **Example.lua** gains a Labels tab.

## 0.3.0 (11.29.2026)

- **Breaking:** the core window is no longer created from `getgenv().LucentConfig` on load. `Lucent:CreateNavigation` builds it and returns it. See the [Migration Guide](Migration-Guide).
- **Breaking:** window methods and re-exported signals live only on the returned window. `Lucent.Window` and `Lucent.Gui` were replaced by `Lucent.Navigation` / `Lucent:GetNavigation()` and `Window.Gui`.
- Added `Window:CreateTab`, a `Window.Destroyed` signal, and `Window:Destroy` is safe to call twice.
- **Smooth dragging** with `DragSmoothing` and `Window:SetDragSmoothing` / `GetDragSmoothing`.
- **Cursor unlock** while the menu is open.
- **Compact mode** (icons only) with `Compact`, `SetCompact`, `ToggleCompact`, `IsCompact` and `CompactChanged`.
- Assets renamed with a `lucent_` prefix. Title is shown exactly as given.
- Fixed: built-in logo and glow/shadow textures showing another script's image.
- Fixed: tab buttons stuck in the pressed state.
- Fixed: tab content and sub-tab buttons being slightly cut off at the sides.

## 0.2.1 (11.27.2026)

- **Sub-tabs**: `Tab:AddSubTab` / `SelectSubTab` / `RemoveSubTab`, a strip under the panel header, per-page containers.
- **Drop shadows** and **glows** with new theme keys (`ShadowColor`, `ShadowTransparency`, `ShadowSize`, `ShadowOffset`, `GlowTransparency`).
- Sub-tab underline grows from the bottom center.
- More animations: `Animation.SetText`, page cross-fades, eased header/panel resizing, icon cross-fades, animated tint changes, animated theme surface changes.
- Core window animations: the tab list unfolds on open, folds on close, eases as tabs are added or removed.
- `Window:SetCollapsed` / `ToggleCollapsed` / `IsCollapsed` and `CollapsedChanged`.
- Optional `animate` argument (`false` snaps) across many methods; `Animation.Snap`.
- **`Lucent.Glass`** (`Apply`, `Interactive`, `Chip`, `FadeDivider`) and new glass theme keys.
- The chevron is now a Lucide asset tinted with the icon color.
- Fixed sub-tab buttons creating extra space while the underline tweened, and panel borders not fading with the panel.

## 0.2.0 (11.26.2026)

- Large logo image in the header.
- Window options: `Subtitle`, `Logo`, `LogoSize`, `Width`, `Draggable`, `ToggleKey`, `Visible`, `Blur`, `BlurSize`.
- Window API: `Show` / `Hide` / `Toggle`, `SetTitle`, `SetSubtitle`, `SetLogo`, `SetLogoSize`, `SetPosition`, `SetWidth`, `SetDraggable`, `SetToggleKey`, `SetBlur`, `SetBlurSize`, `VisibleChanged`.
- Animated acrylic blur and backdrop tint.
- Icons from `getcustomasset`, workspace paths, URLs (cached), registered names and sprite sheets, with a badge fallback and `IconTint`.
- `Theme.Apply` / `Theme.Reset`, `BlurSize` and `Backdrop` keys.
- `Example.lua`.
- Fixed tab icons from file paths or custom assets rendering blank.

## 11.26.2026 (initial)

- Initial modular architecture, core window and navigation, animation and theme foundations.

## Tags

`v0.2`, `v0.2.0`, `v0.2.1`, `v0.3.0`, `November2026`.

## Changelog legend

```diff
+   =   New features and additions
-   =   Removals, deprecations, or bug fixes
!   =   Changes, improvements, and tweaks
```
