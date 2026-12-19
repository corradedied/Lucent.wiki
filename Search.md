# Search

<img width="800" height="429" alt="search bar" src="https://github.com/user-attachments/assets/4b04b186-fa7a-4018-a7c7-35a07e956171" />

The **global search bar** finds any option of a window by its name and takes you to it. It's built by `Lucent:CreateNavigation` and is at `window.Search`. It's enabled by default. Pass `Search = false` to disable it.

```lua
local window = Lucent:CreateNavigation({
	Title = "My Script",
	Search = { Position = "Window", Placeholder = "Search options..." },
})

local tab = window:CreateTab({ Name = "Combat" })
tab:AddToggle({ Name = "Aimbot", Keywords = { "aim assist", "lock on" } })
```

Press `/` or `Ctrl+F` while the menu is open to jump into the bar, type, and the results open below it.

## What is searched

- Every named element added to a tab/sub-tab or [dependency box](Dependency-Boxes). Only 60 characters of a Label is accounted for.
- Every tab/sub-tab, so you can type `visuals` and open the page.
- The path of an element (`Combat > Aimbot`) matches too, with less weight than the name, so `aimbot` lists everything on that sub-tab.
- Extra words from `Keywords`.

- Your own rows: any custom-made GuiObject inside a tab, once you pass it to [`window:AddToSearch`](#rows-you-built-yourself).

Not indexed: Images, elements with no `Name` or `Text`, anything inside a [Dialog](Dialogs) or [Settings](Settings) box, KeyPickers and Colorpickers chained onto a toggle, and options that're hidden by an unmet `DependsOn` (they appear as soon as the dependency is met).

## Fuzzy matching

Every word you type has to match, in any order. Matches rank from best to worst:

1. the whole name (exact)
2. the start of the name
3. the start of a word in the name
4. anywhere in the name
5. the letters in order (`aimbt` finds *Aimbot*)
6. a typo: one wrong, missing, extra, or swapped letter (two for words of 7+ letters)

Tabs/sub-tabs get a small boost so `combat` lists the tab before the options on it. The matching letters are highlighted in the results.

## Using the results

| Action | Result |
| ------ | ------ |
| Click a result (left or right button) | Clears and resets the search, jumps to the option. |
| `Enter` | The same as a click on the selected result. |
| `Up` / `Down` | Moves the selection. |
| `Escape` | Closes the list. |
| Click anywhere else | Closes the list. The click doesn't reach the option under it. |

Jumping opens the tab/sub-tab (and slides the panel on screen if it would be off it) and then plays the **spotlight** on the option: a neon flicker, a pulsing glow, a sweeping gradient and a ripple, for `HighlightDuration` seconds. The spotlight is clipped to the panel and only shows while the option is visible.

## Options

`Search` is a key of `CreateNavigation`: `true` / `nil` (defaults), `false` (no search bar), or a table.

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| `Enabled` | `boolean` | `true` | `false` builds the bar without showing it. `search:SetEnabled(true)` shows it. |
| `Position` | `"Window"`, `"Top"`, `Vector2` or `UDim2` | `"Window"` | `"Window"` docks the bar at the top of the core window and the tabs slide down to make room. `"Top"` is a floating pill at the top of the screen. A `Vector2` / `UDim2` is the top-left corner of a floating bar. |
| `AnchorPoint` | `Vector2` | `(0, 0)` | Which point of a floating bar `Position` names. |
| `Offset` | `Vector2` | `(0, 0)` | Moves a floating bar from its `Position`. |
| `Width` | `number` | `340` | Width of a floating bar. |
| `Placeholder` | `string` | `"Search..."` | The hint in the empty bar. |
| `MaxResults` | `number` | `30` | How many matches are listed. |
| `Draggable` | `boolean` | `true` | A floating bar can be moved by its magnifier. |
| `HighlightDuration` | `number` | `3.2` | Seconds the option stays lit. |
| `FocusKey` | `Enum.KeyCode`, `string`, `false` | `"Slash"` | The key that focuses the bar. `Ctrl+F` always works. |

A floating bar and its list are created above the window, so the results appear over the tabs, options, and boxes, never beneath them. While the bar is docked and the window is in compact mode, the bar shows only the magnifier. Focusing it (or using the focus key) opens it as a floating bar until you're done.

### Element options

Every element config that takes a `Name` accepts two more keys:

| Option | Type | Description |
| ------ | ---- | ----------- |
| `Keywords` | `{ string }` or `string` | Extra words that find the element. |
| `GlobalSearch` | `boolean` | `false` keeps the element out of the search. (This is not the Dropdown `Searchable` option, which adds a search box inside that dropdown's own list.) |

## Rows you built yourself

A button, a label, or a whole row that you custom-built with `Instance.new` (the Builder never notices) is not indexed on its own. Put it in a tab/sub-tab's content (`tab:GetContainer()`) and register it:

```lua
local row = Instance.new("TextButton")
row.Text = "Reset theme"
row.Size = UDim2.new(1, 0, 0, 34)
row.Parent = tab:GetContainer()

local entry = window:AddToSearch(row, { Kind = "Button", Keywords = { "default", "restore" } })
-- entry.Remove() takes it out of the search again
```

| Setting | Type | Description |
| ------- | ---- | ----------- |
| `Name` | `string` | The text it's found by. Default: the `Text` of the object (RichText tags removed), read again at every search, so a row whose text changes is found by its current text. |
| `Keywords` | `{ string }` or `string` | Extra words that find it. |
| `Kind` | `string` | The tag shown on the result (`"Button"`, `"Toggle"`, any text). Default `"Custom"`. |
| `GlobalSearch` | `boolean` | `false` disables it. |

You can also pass a string, `window:AddToSearch(row, "Reset theme")`. A result takes the user to the row's tab/sub-tab and lights the row up like any other option. A row that's destroyed or hidden (`Visible = false`) leaves the results by itself. It returns `nil` (and warns when the row is outside the tabs) if the row cannot be added, or when the window has `Search = false`. Adding the same row twice returns the first entry.

## `window.Search`

| Member | Description |
| ------ | ----------- |
| `search:Focus()` / `search:Blur()` | Focus or leave the bar. |
| `search:SetQuery(text)` / `search:GetQuery()` | Type into the bar / read it. |
| `search:Clear()` | Empties the bar and closes the list. |
| `search:Find(query, limit?)` | The matches as data, without any interface: `{ { Name, Kind, Element, Tab, SubTab, Score }, ... }`. |
| `search:Add(instance, config?)` | Same as `window:AddToSearch`. makes a custom-made row findable. Returns `{ Instance, Remove }`. |
| `search:Jump(target)` | Opens and highlights an element or a tab/sub-tab. Returns `false` if it's not known. |
| `search:SetPosition(position, animate?)` / `GetPosition()` | Moves the bar between `"Window"`, `"Top"`, and floating positions. |
| `search:SetEnabled(enabled)` / `IsEnabled()` | Shows or hides the bar. |
| `search:SetPlaceholder(text)`, `SetWidth(width)`, `SetMaxResults(count)`, `SetDraggable(enabled)` | Change the options after creation. |
| `search.Jumped` | Signal `(result)`: a result was opened. |
| `search.Changed` | Signal `(query, count)`: the query changed. |
| `search:Destroy()` | Removes the bar. The window does this itself. |

```lua
window.Search.Jumped:Connect(function(result)
	print("Went to", result.Name, result.Kind)
end)

window.Search:SetPosition("Top")
window.Search:SetPosition(Vector2.new(400, 120), true)
```

## Notes

- The index follows your interface: elements added later, renamed with `SetName`, or removed are picked up the next time you type.
- The built-in magnifier is `Lucent.Icons.Builtin` `"lucent:search"`.
- The search is built into the window, so it follows its visibility, and is destroyed with it.
