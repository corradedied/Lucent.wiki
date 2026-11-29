# Labels

> [!NOTE]
> **(Unreleased)** The `Label` component is in the changelog's *Unreleased* section and in `src/Elements/Label.lua`. It becomes available on GitHub once that file and the matching changes are pushed.

A **Label** is a piece of text for a tab or a page. It is Lucent's first component. **Roblox RichText is on by default**, so any label can use markup such as `<b>`, `<i>` or `<font color="...">`.

## Creating labels

```lua
-- Arguments: text (default nil), wrap (default true), size (default 14), visible (default true)
local intro = tab:CreateLabel('[<font color="rgb(73, 230, 133)">Lucent</font>] every text component supports <b>Rich Text</b> by default!')
local page = subTab:CreateLabel("Only shown on this page", true, 13)
local custom = Lucent.Label.new(someFrame, "Any parent works too", false, 12, true)
```

| Where | What you get |
| ----- | ------------ |
| `tab:CreateLabel(...)` | A label in the tab's container: shown on **every** page. |
| `subTab:CreateLabel(...)` | A label on one sub-tab's page. |
| `Lucent.Label.new(parent, ...)` | A label in **any** Instance you choose. |

### Arguments

The arguments are **positional**, not a table.

| # | Name | Default | Description |
| - | ---- | ------- | ----------- |
| 1 | `text` | `nil` (empty) | The text. RichText markup allowed. Non-strings are converted with `tostring`. |
| 2 | `wrap` | `true` | `true` wraps long text onto more lines. `false` keeps one line and cuts it off with an ellipsis (`...`). |
| 3 | `size` | `14` | Text size in pixels. Rounded and clamped to **1 to 100**. Must be a number or an error is raised. |
| 4 | `visible` | `true` | Whether the label starts shown. |

`Label.new` raises an error if `parent` is not an `Instance`.

## Fields

| Field | Description |
| ----- | ----------- |
| `Root` | The underlying `TextLabel` (named `Label`). It is full width and its height follows the text. |
| `Text` | The current text, markup included (`""` when cleared). |
| `Wrapped` | Whether wrapping is on. |
| `Size` | The current text size. |
| `Visible` | Whether the label is shown. |

## Methods

Every method that changes visuals **animates by default**. Pass `false` as the last argument to snap instead.

| Method | Description |
| ------ | ----------- |
| `SetText(text, animate?)` | Changes the text. The old text fades out and the new one fades in. `nil` clears it. |
| `SetSize(size, animate?)` | Changes the text size (1 to 100). |
| `SetWrap(wrap, animate?)` | Turns wrapping on or off with a typing animation (see below). |
| `SetVisible(visible, animate?)` | Fades the label in or out. Hiding releases its space in the layout once the fade finishes. |
| `Destroy()` | Removes the label and releases its connections. |

```lua
intro:SetText("New <b>text</b>")
intro:SetSize(18)
intro:SetWrap(false)            -- types the overflow backwards, then shows "..."
intro:SetWrap(not intro.Wrapped) -- toggle
intro:SetVisible(false)         -- fades out, then stops taking space
intro:SetVisible(true, false)   -- snaps back
intro:Destroy()
```

## RichText

Labels use Roblox's RichText. Commonly used tags:

| Markup | Result |
| ------ | ------ |
| `<b>bold</b>`, `<i>italic</i>`, `<u>underline</u>`, `<s>strike</s>` | Text styles |
| `<font color="rgb(255,120,160)">text</font>` or `<font color="#FF78A0">` | Color |
| `<font size="20">text</font>` | Size for part of the text |
| `<br />` | Line break |
| `<stroke color="#000000" thickness="1">text</stroke>` | Outline |

A label's overall color follows the theme's `Text` key; use `<font color>` for accents.

> [!WARNING]
> Text you did not write (player names, server data, user input) can contain `<`, `>` or `&`, which RichText treats as markup. Escape them before putting them in a label:
>
> ```lua
> local function escape(text)
> 	return (tostring(text):gsub("&", "&amp;"):gsub("<", "&lt;"):gsub(">", "&gt;"))
> end
> label:SetText("Player: " .. escape(player.Name))
> ```

## Wrapping and the typing animation

With `wrap = false` the label stays on one line and the end is replaced by `...`. Switching between the two modes is animated:

- **Wrapping off**: characters that no longer fit are deleted **backwards**, like backspacing, while the label shrinks one line at a time. Then the ellipsis appears.
- **Wrapping on**: the ellipsis is removed and the hidden characters are **typed back in** while the label grows.

The animation lasts between about 0.22 and 0.9 seconds depending on how many characters move. The label's height follows the characters currently on screen, so the elements below it move with it.

### When there is no animation

`SetWrap` switches instantly (no typing) when:

- you pass `animate = false`,
- the label is hidden,
- the text fits on **one line** either way (nothing to animate),
- the label cannot be measured yet (for example, it has no width).

## Theme behavior

| Theme key | Effect on labels |
| --------- | ---------------- |
| `Text` | Label color (animated change) |
| `Font` | Label font |
| `TextSize` | **No effect.** A label's size is the one you give it (default 14). |

## Edge cases and reminders

> [!IMPORTANT]
> - **Hidden labels take no space** and rest fully transparent, so showing them later fades them in.
> - **`SetText` on a hidden label** swaps the text without any animation and keeps it hidden.
> - **Setting the same text again** just fades the existing text back in.
> - **Any later call cancels a running `SetWrap` animation** and lands the label in its final layout first. Calling `SetText`, `SetSize` or `SetWrap` mid-animation is safe.
> - **After `Destroy()`** (or after the tab, sub-tab or window that owns the label is destroyed) every method does nothing, and no error is raised. A destroyed parent releases its labels automatically.
> - **`SetWrap(nil)` means on**, the same as passing `true`.
> - **Measuring is asynchronous.** The old layout stays visible for a few milliseconds while the text is measured; do not rely on the label's height immediately after `SetWrap`.
> - **Labels sit in the container's vertical list** with the same 4 pixel spacing as everything else, and they are top-left aligned.
> - **Instance names are not unique.** Every label's `Root` is named `Label`.
