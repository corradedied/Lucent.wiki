# Dropdowns

<img width="300" height="400" alt="dropdowns" src="https://github.com/user-attachments/assets/6522a051-d325-4b53-b1b2-b4f719b72bf2" />

A **Dropdown** presents a list of values to pick from. It's a glass row with an optional name and a field showing the current selection. Clicking the field (the box with the arrow) opens a floating list under it (or above it when there is no room). The list is created above everything else, so it's never clipped by the panel.

## Creating dropdowns

```lua
local dropdown = tab:AddDropdown({
	Name = "A dropdown",
	Values = { "This", "is", "a", "dropdown" },
	Default = 1,
})

dropdown:OnChanged(function(value)
	print("Selected value:", value)
end)

dropdown:SetValue("This")
```

`tab:AddDropdown`, `subTab:AddDropdown` and `Lucent.Dropdown.new(parent, config)` all return the dropdown. `Text` is accepted as another name for `Name`.

## Settings

| Setting | Default | What it does |
| ------- | ------- | ------------ |
| `Name` | `nil` | The label above the field. Without it, the row is shorter and has no label. |
| `Values` | `{}` | The entries to choose from. See [Values](#values). |
| `Default` | `nil` | The starting selection: an array index, an identity, or a table of identities. For dictionary, `Values` use a key (or a table of keys), not the display label. It doesn't run any callback. |
| `Multi` | `false` | Allows several values to be selected. `Value` is then a map of identities to `true`. |
| `DragSelect` | `false` | Press on a row and drag over others to select (or unselect) all of them at once. The list scrolls when you drag past its edge. Only works on `Multi` dropdowns. |
| `AllowNone` | `true` | Whether the selection may be empty. When `false`, the dropdown always keeps a selection: a missing `Default` selects the first value that can be selected, and the last selected value cannot be unselected. |
| `Searchable` | `false` | Adds a search box at the top of the list that filters the labels as you type. (Not the same as the window's global [Search](Search).) |
| `MaxVisible` | `8` | How many rows the list shows before it scrolls. Long lists are virtualized: only a fixed pool of rows exists (`MaxVisible + 2`), so a list with thousands of values costs the same as a short one. |
| `SpecialType` | `nil` | `"Player"` or `"Team"`: the values come from the game and stay up to date. See [Players and teams](#players-and-teams). |
| `ExcludeLocalPlayer` | `false` | With `"Player"`: leaves the local player out of the list. |
| `PlayerImages` | `false` | With `"Player"`: shows each player's avatar headshot on the left of their row. |
| `DisabledValues` | `{}` | Identities that cannot be selected. For a dictionary, entries may be keys or display labels. They're listed after the enabled values of their section. |
| `KeepDisabledPosition` | `false` | When `true`, disabled values stay where they are in the `Values` order instead of moving to the end. |
| `AutoWidth` | `true` | The list is widened past the dropdown's width so every value is fully visible. When `false`, it matches the field and long texts are cut off with an ellipsis. |
| `ValueImages` | `{}` | Maps identities (or dictionary labels) to images, shown on the left of the row. An image is an asset id (number or string), an `rbxassetid://` link or a file in your workspace. |
| `Tooltip` | `nil` | Text shown next to the cursor after hovering for a moment. |
| `DisabledTooltip` | `nil` | Shown instead of `Tooltip` while the dropdown is disabled. |
| `Callback` | `function() end` | Called with the new value when the selection changes. Prefer `OnChanged`, which can be added any number of times. |
| `Disabled` | `false` | Ignores input and dims the dropdown (and closes it if the list is open). |
| `Visible` | `true` | Whether the dropdown is shown. |

## Values

`Values` can be a list or a dictionary. A table whose keys are all numbers is a list, even a sparse one.

**List.** Each entry is both what you select and what the user sees:

```lua
Values = { "Sword", "Shield" } -- selecting Sword gives Value = "Sword"
```

**Dictionary.** The key is what your script receives. The value is what the user sees. Entries are sorted by their text.

```lua
Values = { item01 = "Excalibur", item05 = "Aegis Shield" } -- selecting Excalibur gives Value = "item01"
```

Use a dictionary when the UI needs friendly names but your code needs stable ids. Look the text up with `dropdown.Values[selectedKey]`.

For `Multi` dropdowns, `Value` is always a map of selected identities to `true`, for example `{ item01 = true }`. `Default`, `SetValue` and `OnChanged` use the identity (the key for dictionaries), never the label. A number that isn't an identity is an array index, and indexes skip dividers.

### Dividers

<img width="194" height="164" alt="image" src="https://github.com/user-attachments/assets/f6b921c5-38a3-46cc-a7c3-b00b0037b110" />

Split a list into sections with `Lucent:DropdownDivider()` (a plain line) or `Lucent:DropdownDivider(title)` (a line with a title):

```lua
tab:AddDropdown({
	Name = "Items",
	Values = {
		"Sword", "Axe",
		Lucent:DropdownDivider(),
		"Bow",
		Lucent:DropdownDivider("Rare items"),
		"Dragon Blade", "Void Staff",
	},
})
```

Dividers cannot be selected and are never part of `Value`. Disabled values get pushed to the end of their own section. While searching, a divider is only shown when a match follows it in its section. Dividers only work in a list and are ignored in a dictionary (`Lucent.Dropdown.Divider(title)` does the same).

### Players and teams

<img width="229" height="89" alt="image" src="https://github.com/user-attachments/assets/0f7e2b5b-f629-4f31-aa5a-2d36425f078a" />

With `SpecialType = "Player"`, the list shows all players in the server (sorted by display name) and follows players joining and leaving. The identity is the player's `Name` (the text is the display name, with `(@Name)` added when it differs). With `SpecialType = "Team"`, the list shows all teams in the game, each with a dot in its team color, and the identity is the team's name. `Values` is ignored and `SetValues` / `AddValues` do nothing.

```lua
tab:AddDropdown({ Name = "Target", SpecialType = "Player", ExcludeLocalPlayer = true, PlayerImages = true })
```

## Methods

| Method | What it does |
| ------ | ------------ |
| `SetValue(value, options?)` | Sets the selected value or values (identities, never labels. An array index also works). Pass `{ Callback = false }` to change it without running the callbacks. A value you disable stays selectable from code, but the user cannot pick it. |
| `SetValues(values)` | Replaces all values (list or dictionary). Selections that no longer exist are removed. |
| `AddValues(values)` | Adds values. A list appends entries. A dictionary merges `{ key = label }` pairs, and list-style tables become `key = label` pairs (`{ "X" }` becomes `Values.X = "X"`). |
| `SetDisabledValues(values)` | Sets which values are disabled (dictionary: keys or labels). |
| `AddDisabledValues(values)` | Adds to the disabled values. |
| `SetValueImages(images)` | Replaces the value-to-image mapping. |
| `AddValueImages(images)` | Merges more images into the existing mapping. |
| `SetName(name)` | Updates the label (`nil` removes it and the row shrinks). |
| `SetDisabled(disabled)` | Enables or disables the dropdown. |
| `SetVisible(visible)` | Fades the dropdown in or out. The space it takes shrinks and grows with it. |
| `SetDragSelect(enabled)` | Turns drag selection on or off. |
| `GetActiveValues()` | Returns the selected identities as an array, in list order. |
| `OnChanged(callback)` | Adds a callback that receives the new `Value`. Returns a connection. |
| `Destroy()` | Removes the dropdown from the interface. |

`dropdown.Value` is the current selection and `dropdown.Values` the current values.

## Example

```lua
local Dropdown = Tab:AddDropdown({
	Text = "A dropdown",
	Values = { "This", "is", "a", "dropdown" },
	Default = 1,
})

Dropdown:OnChanged(function()
	print("Selected value:", Dropdown.Value)
end)

Dropdown:SetValue("This")

-- Dictionary Values: key = identity, value = label
local MyDictionaryDropdown = Tab:AddDropdown({
	Values = {
		item01 = "Excalibur",
		item05 = "Aegis Shield",
	},
	Default = "item01",
	Multi = true,
	Text = "A dictionary dropdown",
})

MyDictionaryDropdown:OnChanged(function(Value)
	for Key in Value do
		print(Key, "->", MyDictionaryDropdown.Values[Key])
	end
end)
```

## Theme behavior

Dropdowns follow `Glass*`, `GlassInset*`, `Surface`, `Accent`, `Highlight`, `Text`, `TextMuted`, `Font` and `TextSize`.

`Dropdowns` can have a gear that opens a box of more elements: chain `:AddSettings({ Width = 220 })` onto it. See [Settings](Settings).
<img width="234" height="59" alt="image" src="https://github.com/user-attachments/assets/39ce8d2d-4f46-48c7-bcbe-a55a80c45021" />
<img width="233" height="90" alt="image" src="https://github.com/user-attachments/assets/303fab8a-0a66-4f7d-90a1-00281e7e4402" />
