Find your symptom, check the likely causes.

## Nothing appears

- **Did you call `CreateNavigation`?** Simply loading the library creates nothing.
- **Is the menu visible?** `print(window:IsVisible())`. It is hidden if you passed `Visible = false` or pressed the toggle key.
- **Does the toggle key work?** The key is ignored when typing in a TextBox or when the game processed it. Try `window:Toggle()` or pick another key. An invalid key *name* prints a warning and becomes Right Shift.
- **Are the panels open?** A tab row only shows its panel after you click it or call `tab:Open()`.
- **Did a second `CreateNavigation` replace your window?** There is only one at a time.
- **Look in the output** for warnings starting with `Lucent:` and for errors naming a module such as `Lucent/Core/Window`.

## "Lucent: failed to compile ..."

An installed file is damaged (a half-finished download or an edited file). Lucent checks the installed files against `manifest.json` on every load and installs again by itself when one doesn't match. If it keeps failing, delete the `LucentLib` folder in your executor workspace and run again.

## The loading panel says "Setup failed", or loading errors with `Lucent: <file> no response`

A file couldn't be downloaded in three attempts. Check that the executor can reach `raw.githubusercontent.com`, then run again: nothing is marked as installed after a failure, so the next run starts the install over. The full list of messages is on [Loading Lucent](Loading-Lucent#errors-you-may-see-while-loading).

## Lucent downloads everything on every run

Either the executor has no `readfile`, `writefile`, `isfile`, `makefolder`, or `isfolder` (Lucent warns about it), or the install never finished. Look for a `LucentLib/manifest.json` file in your workspace. It's written last, so without it the install is incomplete.

## My changes to a Lucent file do nothing

Installed files are only replaced when `Lucent.Version` changes. If you're developing Lucent, set `shared.LucentDev` before loading so your local Lucent files is used. See [Loading Lucent](Loading-Lucent#developing-lucent).

## `CreateNavigation ignored unknown option`

A typo in an option name. Compare it with the [options tables](Navigation-Window#options).

## Icons show a letter instead of an image

- The id is not an **Image** asset (Decal ids fail), is private, or is moderated.
- The file path is wrong or capitalized differently than the real file.
- The executor has no `getcustomasset` (file and URL icons need it).
- A URL icon also needs `writefile` and a working HTTP method, and the URL must return an actual image.
- Delete stale cache files if the picture changed upstream. See [Icons and Assets](Icons-and-Assets#url-icons-and-the-cache).
- Your file is named something generic (for example `logo.png`). Use a unique prefix.

## The window has no logo, shadows, or glows

Those images are installed with the library (`LucentLib/assets`) and need `getcustomasset` to be shown. Check the [Executor Compatibility](Executor-Compatibility) table. If `LucentLib/assets` is missing a file, Lucent downloads it again in the background and it appears a moment after the menu. Deleting `LucentLib` reinstalls everything.

## No blur

- `Blur = "Native"`: Roblox [doesn't draw `UIBlur` in live games yet](Effects#uiblur-is-not-live-yet). Use `true` or `"Screen"`.
- Quality is `"Low"`.
- `Blur = false`, `SetBlur(false)` or a blur size of `0`.
- The game removed the effect (Lucent recreates it the next time the menu toggles).
- Remember the dark tint is a separate setting (`BackdropTransparency`).

## The mouse or camera behaves strangely while the menu is open

Lucent unlocks the mouse while the menu is open. Set `UnlockCursor = false` (or `window:SetUnlockCursor(false)`) if your script manages the cursor.

## A panel is empty or only shows a header

Nothing is parented to its container yet. Add elements to `tab:GetContainer()` or `subTab:GetContainer()`. See [Building Custom Elements](Building-Custom-Elements).

## My element is cut off

Panels are `CanvasGroup`s and clip their content. Keep elements inside the panel's width and use full-width rows.

## My element looks wrong or ignores my background color

If it has glass on it, Glass owns `BackgroundColor3` and `BackgroundTransparency`. Remove the glass or change the look via the theme's `Glass*` keys.

## My property change does not stick

A running tween may overwrite it. Use `Lucent.Animation.Snap(instance, { Property = value })`.

## A panel appears on top of another or off to the side

First-open placement lays panels out in creation order to the right of the core window and uses the default panel width. Position the panel yourself with `tab.Panel:SetPosition(x, y)`.

## `window.VisibleChanged:Wait()` errors

Signals have no `Wait`. Use `Once(callback)`.

## A `Label` method does nothing

The label was destroyed (directly or because its tab, sub-tab or window was), so its methods are no-ops. Also check that `SetWrap` has text that actually needs wrapping; if it fits on one line there is no animation.

## `SetWrap` does not animate

It switches instantly when `animate` is `false`, when the label is hidden, when the text fits on a single line either way, or when it cannot be measured yet.

## My window is gone after I called `CreateNavigation` again

That is expected: one navigation window at a time. Keep using the new return value.

## Old data keeps showing after I changed an image

Cached icon downloads aren't refreshed. Delete the files in `LucentLib/cache`.

## Still stuck?

Open an issue on the [repository](https://github.com/corradedied/Lucent/issues) with your executor name, the full error response, and the script that shows the problem. Screenshots help for visual problems.
