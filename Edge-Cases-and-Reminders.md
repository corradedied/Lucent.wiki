# Edge Cases and Reminders

Everything that tends to surprise people, in one place. Each item links to the page with the full explanation.

## Loading

> [!IMPORTANT]
> 1. **Loading creates nothing.** Call `Lucent:CreateNavigation` to build the window. ([Loading Lucent](Loading-Lucent))
> 2. **Loader settings go to the loadstring call**, window options go to `CreateNavigation`. Window options in `LucentConfig` are ignored with a warning. ([Loading Lucent](Loading-Lucent#passing-a-table-versus-lucentconfig))
> 3. **A table passed to the loader replaces `LucentConfig`**; they are never merged.
> 4. **`BaseUrl` needs a trailing slash.** Without it, module URLs break.
> 5. **`AssetsPath` is derived by removing a trailing `src`.** A `LocalPath` that does not end in `src` gets `<LocalPath>/assets`. ([Loading Lucent](Loading-Lucent#how-assetspath-and-assetsurl-are-derived))
> 6. **Cached images are never refreshed.** Delete the cache folder to force a re-download. ([Icons and Assets](Icons-and-Assets#url-icons-and-the-cache))
> 7. **Re-running your script destroys the previous Lucent instance first.**

## The window

> [!IMPORTANT]
> 8. **One navigation window at a time.** `CreateNavigation` replaces the existing one and everything in it. ([Lucent API](Lucent-API#replacing-and-destroying))
> 9. **References to a destroyed window's tabs, sub-tabs and labels are dead.** Do not reuse them.
> 10. **Initial states fire no events** (initial visibility, `Open = true`, compact at creation, first sub-tab selection). Read state with `IsVisible()`, `IsOpen()`, `IsCompact()` and `GetSelectedSubTab()`. ([Events and Signals](Events-and-Signals#events-you-cannot-catch))
> 11. **`LogoSize` is clamped only by `SetLogoSize`** (16 to 96), not by the creation option.
> 12. **`SetLogo` does not remember tinting.** Pass `true` as its second argument or call `SetLogoTint(true)` afterward. ([Navigation Window](Navigation-Window#header))
> 13. **To restore the built-in logo with `SetLogo`, pass `Lucent.Icons.Logo`.**
> 14. **`SetWidth` is stored but not applied in compact mode**; compact width is calculated from the logo size.
> 15. **`SetPosition` is not clamped.** A window moved fully off-screen cannot be dragged back.
> 16. **`GetPosition` returns the current position**, which is mid-glide while animating.
> 17. **`Draggable` affects only the core window.** `DragSmoothing` affects all windows.

## Visibility, blur and cursor

> [!IMPORTANT]
> 18. **The toggle key ignores processed input** (typing in a TextBox, keys the game consumed) and supports a single key only. An invalid key name silently falls back to Right Shift. ([Menu Visibility](Menu-Visibility-Blur-and-Cursor#the-toggle-key))
> 19. **The blur effect lives in `Lighting`** and can be seen by the game. The ScreenGui is protected as far as the executor allows.
> 20. **Blur and backdrop tint are independent.** Disable the tint with `BackdropTransparency = 1`.
> 21. **While the menu is open, Lucent overrides the game's mouse settings each frame.** Use `UnlockCursor = false` if your script controls the mouse.
> 22. **A tab opened while the menu is hidden** is open but not drawn until the menu shows.

## Tabs and sub-tabs

> [!IMPORTANT]
> 23. **Use `window:RemoveTab(tab)`**, not `tab:Destroy()`, so `window.Tabs` and `TabRemoved` stay correct. ([Tabs](Tabs#destroying))
> 24. **Names are not unique.** `GetTab`, `GetSubTab` return the first match.
> 25. **Panels currently grow to fit their content and do not scroll.** Use sub-tabs or more tabs for long lists.
> 26. **An empty tab opens as only a header.**
> 27. **Folding works only while a tab is open**, and re-opening always unfolds.
> 28. **`Order` is never reused**, and first-open placement uses it (not your opening order).
> 29. **Placement assumes the default panel width.** Pin widened panels with `tab.Panel:SetPosition(x, y)`.
> 30. **Elements shared by all pages go in `tab:GetContainer()`**, page-specific ones in `subTab:GetContainer()`. Keep your `LayoutOrder` between `0` and a few thousand.
> 31. **Removing a sub-tab destroys its page and everything on it.**
> 32. **`SelectSubTab` with an unknown name does nothing** (no warning).

## Elements and labels

> [!IMPORTANT]
> 33. **Panels are `CanvasGroup`s, so content is clipped** to the panel.
> 34. **Elements should be full width**: `UDim2.new(1, 0, 0, height)`.
> 35. **Glass owns the object's background.** Do not set `BackgroundColor3` or `BackgroundTransparency` on glass objects, and do not give them their own `UIListLayout`. ([Glass and Acrylic](Glass-and-Acrylic#glassapplyobject-options---handle))
> 36. **Set `AutoButtonColor = false`** on buttons you give glass.
> 37. **Label arguments are positional**: `CreateLabel(text, wrap, size, visible)`.
> 38. **Escape `<`, `>` and `&`** in text that is not yours before putting it in a label. ([Labels](Labels#richtext))
> 39. **`TextSize` in the theme does not change labels**; their size is the one you give them.
> 40. **Hidden labels take no space.** `SetText` on a hidden label does not animate.
> 41. **Methods on destroyed labels silently do nothing.**

## Theme and icons

> [!IMPORTANT]
> 42. **Theme keys are not validated**; a typo creates a useless key. Use the type definitions to catch them in your editor. ([Theming](Theming#edge-cases-and-reminders))
> 43. **`Theme.Reset()` restores library defaults**, not the `Theme` you passed to `CreateNavigation`.
> 44. **The theme outlives the window** while the library stays loaded.
> 45. **Your `Theme.Changed` connections are yours to disconnect.**
> 46. **`Theme.Layout` values are not live.** Change them before creating the window.
> 47. **A transparency of `1` turns off** `TintTransparency`, `SpecularTransparency`, `BackdropTransparency`, `ShadowTransparency` and `GlowTransparency`.
> 48. **Use Image asset ids, not Decal ids.** Decals show the lettered badge.
> 49. **A registered icon name beats a file path** with the same text.
> 50. **Name your own icon files uniquely** (for example `prism_logo.png`). ([Icons and Assets](Icons-and-Assets#naming-your-own-icon-files))
> 51. **Tinting multiplies colors**: use `IconTint = false` for colored artwork.

## Animation and events

> [!IMPORTANT]
> 52. **A property assignment can be overwritten by a running tween.** Use `Animation.Snap`. ([Animation](Animation#animationsnapinstance-properties))
> 53. **`animate = false` snaps**; anything else animates.
> 54. **Signals have no `:Wait()`.** Use `Once`.
> 55. **Callbacks run in separate threads**, so an error in one does not stop the others.
> 56. **Signals only fire on real changes.**

## Environment

> [!IMPORTANT]
> 57. **Without `getcustomasset`**, file/URL icons show badges and shadows and glows are not displayed. ([Executor Compatibility](Executor-Compatibility))
> 58. **Use forward slashes and consistent capitalization** in workspace paths.
> 59. **Unreleased features** (currently `Label`) are not on GitHub until pushed. A local copy can have them while the GitHub copy does not.
