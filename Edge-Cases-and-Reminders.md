# Edge Cases and Reminders

Everything that tends to surprise people, in one place. Each item links to the page with the full explanation.

## Loading

> [!IMPORTANT]
>
> 1. **Loading creates nothing.** Call `Lucent:CreateNavigation` to build the window. ([Loading Lucent](Loading-Lucent))
> 2. **The first run installs Lucent** into the `LucentLib` workspace folder and displays a loading panel. Every later run loads from disk. ([Loading Lucent](Loading-Lucent#what-happens-on-each-run))
> 3. **An installed version of Lucent only updates when `Lucent.Version` changes.** The offline `readfile` variant never updates - delete `LucentLib` to reinstall. ([Loading Lucent](Loading-Lucent#updating-and-reinstalling))
> 4. **`shared.LucentDev` must be set before the `loadstring` call, and only while developing Lucent.** It loads your local Lucent files from the set folder instead of installing, and regenerates `manifest.json`. ([Loading Lucent](Loading-Lucent#developing-lucent))
> 5. **Cached icon downloads are never refreshed.** Delete `LucentLib/cache` to force a re-download. ([Icons and Assets](Icons-and-Assets#url-icons-and-the-cache))
> 6. **Re-running your script destroys the previous Lucent instance first.**

## The window

> [!IMPORTANT]
>
> 7. **One navigation window at a time.** `CreateNavigation` replaces the existing one and everything in it. ([Lucent API](Lucent-API#replacing-and-destroying))
> 8. **References to a destroyed window's tabs, sub-tabs and labels are dead.** Do not reuse them.
> 9. **Initial states fire no events** (initial visibility, `Open = true`, compact at creation, first sub-tab selection). Read state with `IsVisible()`, `IsOpen()`, `IsCompact()` and `GetSelectedSubTab()`. ([Events and Signals](Events-and-Signals#events-you-cannot-catch))
> 10. **`LogoSize` is clamped only by `SetLogoSize`** (16 to 96), not by the creation option.
> 11. **`SetLogo` does not remember tinting.** Pass `true` as its second argument or call `SetLogoTint(true)` afterward. ([Navigation Window](Navigation-Window#header))
> 12. **To restore the built-in logo with `SetLogo`, pass `Lucent.Icons.Logo`.**
> 13. **`SetWidth` is stored but not applied in compact mode**. Compact width is calculated from the logo size.
> 14. **`GetPosition` returns the current position**, which is mid-drag while animating.
> 15. **`Draggable` affects only the core window.** `DragSmoothing` affects all windows.

## Visibility, blur and cursor

> [!IMPORTANT]
>
> 16. **The toggle key ignores processed input** (e.g. typing in a TextBox) and supports a single key only. An invalid key name prints a warning and falls back to Right Shift. ([Menu Visibility](Menu-Visibility-Blur-and-Cursor#the-toggle-key))
> 17. **The blur effect is placed in `Lighting`** and can be seen by the game. The ScreenGui is protected as far as the executor allows.
> 18. **Blur and backdrop tint are independent.** Disable the tint with `BackdropTransparency = 1`. `Blur = "Native"` shows no blur until Roblox draws `UIBlur` in live games. ([Effects](Effects#uiblur-is-not-live-yet))
> 19. **While the menu is open, Lucent overrides the game's mouse settings each frame.** Use `UnlockCursor = false` if your script controls the mouse.
> 20. **A tab opened while the menu is hidden** is open but not created until the menu shows.

## Tabs and sub-tabs

> [!IMPORTANT]
>
> 21. **Use `window:RemoveTab(tab)`**, not `tab:Destroy()`, so `window.Tabs` and `TabRemoved` stay correct. ([Tabs](Tabs#destroying))
> 22. **Sub-tab names are not unique.** `GetSubTab` returns the first match.
> 23. **An empty tab opens as only a header.**
> 24. **Folding works only while a tab is open**, and re-opening always unfolds.
> 25. **`Order` is never reused**, and first-open placement uses it (not your opening order).
> 26. **Placement assumes the default panel width.** Pin widened panels with `tab.Panel:SetPosition(x, y)`.
> 27. **Elements shared by all pages go in `tab:GetContainer()`**, page-specific ones in `subTab:GetContainer()`. Keep your `LayoutOrder` between `0` and a few thousand.
> 28. **Removing a sub-tab destroys its page and everything on it.**
> 29. **`SelectSubTab` with an unknown name does nothing** (no warning).

## Elements and labels

> [!IMPORTANT]
>
> 30. **Panels are `CanvasGroup`s, so content is clipped** to the panel.
> 31. **Elements should be full width**: `UDim2.new(1, 0, 0, height)`.
> 32. **Glass owns the object's background.** Do not set `BackgroundColor3` or `BackgroundTransparency` on glass objects, and do not give them their own `UIListLayout`. ([Glass and Acrylic](Glass-and-Acrylic#glassapplyobject-options---handle))
> 33. **Set `AutoButtonColor = false`** on buttons you give glass.
> 34. **Label settings** are `Text`, `Wrap`, `Size` and `Visible`. The positional form `AddLabel(text, wrap, size, visible)` was removed in 0.8.0 - pass a table.
> 35. **Escape `<`, `>` and `&`** in text that is not yours before putting it in a label. ([Labels](Labels#richtext))
> 36. **`TextSize` in the theme does not change labels** - their size is the one you set.
> 37. **Hidden labels take no space.** `SetText` on a hidden label does not animate.
> 38. **Methods on destroyed labels silently do nothing.**

## Theme and icons

> [!IMPORTANT]
>
> 39. **Theme keys are not validated** - a typo creates a useless key. Use the type definitions to catch them in your editor. ([Theming](Theming#edge-cases-and-reminders))
> 40. **`Theme.Reset()` restores library defaults**, not the `Theme` you passed to `CreateNavigation`.
> 41. **The theme outlives the window** while the library stays loaded.
> 42. **Your `Theme.Changed` connections are yours to disconnect.**
> 43. **`Theme.Layout` values are not updated automatically.** Set them before creating the window.
> 44. **A transparency of `1` turns off** `TintTransparency`, `SpecularTransparency`, `BackdropTransparency`, `ShadowTransparency` and `GlowTransparency`.
> 45. **Use Image asset ids, not Decal ids.** Decals show the lettered badge.
> 46. **A registered icon takes priority over a file path** with the same text.
> 47. **Name your own icon files uniquely** (for example `prism_logo.png`). ([Icons and Assets](Icons-and-Assets#naming-your-own-icon-files))
> 48. **Tinting multiplies colors**: use `IconTint = false` for colored artwork.

## Animation and events

> [!IMPORTANT]
>
> 49. **A property assignment can be overwritten by a running tween.** Use `Animation.Snap`. ([Animation](Animation#animationsnapinstance-properties))
> 50. **`animate = false` snaps** - anything else animates.
> 51. **Signals have no `:Wait()`.** Use `Once`.
> 52. **Callbacks run in separate threads**, so an error in one does not stop the others.
> 53. **Signals only fire on real changes.**

## Environment

> [!IMPORTANT]
>
> 54. **Without `getcustomasset`**, file/URL icons show badges and shadows and glows are not displayed. ([Executor Compatibility](Executor-Compatibility))
> 55. **Use forward slashes and consistent capitalization** in workspace paths.

## Dividers

> [!IMPORTANT]
>
> 56. **Divider settings** are `Text`, `Margin`, `MarginTop` and `MarginBottom`. The positional form `AddDivider(text, margin, marginTop, marginBottom)` was removed in 0.8.0 - pass a table. ([Dividers](Dividers#settings))
> 57. **`marginTop` / `marginBottom` of `nil` fall back to `margin` and `0` overrides it.**
> 58. **Margins add to the container's 4 px gap**, so a divider with the default margin still has 4 px above and below.
> 59. **Dividers have no state**: only `Destroy()`.
