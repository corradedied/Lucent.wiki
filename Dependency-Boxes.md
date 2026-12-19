# Dependency Boxes

<img width="300" height="400" alt="nested dependencies 1" src="https://github.com/user-attachments/assets/0b9a110b-5744-488f-861e-540db9375bde" />
<img width="300" height="400" alt="nested dependencies 2" src="https://github.com/user-attachments/assets/2f71a9e1-7934-4857-b902-6ec7687bd195" />

A **dependency box** is an invisible container that shows or hides the elements inside it depending on the state of other elements. It has no visible appearance of its own: when its dependencies are met, the elements inside fade in and the space they take grows; when they aren't met, the elements fade out and the space collapses.

Tabs/sub-tabs and boxes all make boxes with `AddDependencyBox`, so boxes can nest. Everything a tab can add works on a box.

```lua
local autoFarm = tab:AddToggle({ Name = "Auto farm" })
local mode = tab:AddDropdown({ Name = "Mode", Values = { "Easy", "Hard", "Insane" }, Default = "Easy" })

local box = tab:AddDependencyBox({
	Dependencies = {
		{ autoFarm, true },             -- the toggle is on ...
		{ mode, { "Hard", "Insane" } }, -- ... and Hard or Insane is selected
	},
	Require = "All", -- "All" (default): every dependency must be met | "Any": one dependency being met is enough
})

box:AddToggle({ Name = "Farm bosses" })
box:AddSlider({ Name = "Farm speed", Min = 1, Max = 10 })
```

## DependsOn: one element, one condition

Every element takes `DependsOn`. It wraps just that element in its own box, which goes away with the element:

```lua
tab:AddButton({ Text = "Reset", DependsOn = { autoFarm, true } })
tab:AddToggle({ Name = "Boss mode", DependsOn = { { autoFarm, true }, { mode, "Hard" } } }) -- a list: all of them
tab:AddLabel({ Text = "Typed it!", DependsOn = { input, "open", Match = "IgnoreCase" } })
```

The positional forms of `AddLabel` and `AddDivider` cannot use it. Use the table form (`AddLabel({ Text = "...", DependsOn = ... })`). The element returned has a `DependencyBox` field with its box.

## Dependencies

A dependency is `{ element, condition }` (or `{ Element = element, Condition = condition }`) with two optional fields: `Match` (how the condition is compared) and `Invert` (`true`: it holds when the condition does **not**).

| Source | Condition | Holds when |
| --- | --- | --- |
| `Toggle` | `true` (default) / `false` | the toggle is on / off |
| `Dropdown` | a value or a list of values | single-select: one of them is selected. Multi: all of them are. `Match = "Any"` requires just one, `"Exact"` for exactly those |
| `Dropdown` | `false` | nothing is selected |
| `Input` | a string or a list of strings | the text equals one of them. `Match = "IgnoreCase"`, `"Contains"` or `"Pattern"` |
| `Slider` | a number | the slider is exactly there/has that exact value |
| `Slider` | `{ Min = 10, Max = 50 }` | the value is in the range (either end optional) |
| `Slider` | `{ 10, 20, 30 }` | the value is one of them |
| `KeyPicker` | `"Hold"` (a mode) or `"F"` (a key) | the mode / key matches |
| `KeyPicker` | `true` / `false` | the keybind is active / not |
| `KeyPicker` | `{ Key = "F", Mode = "Hold", State = true }` | every field you give matches (each can be a list) |
| any | `function(value, element) -> boolean` | the function returns `true` |

`Button`, `Divider` and `Label` have no state; using one as a source raises an error.

## Methods

| Method | Description |
| --- | --- |
| `box:SetupDependencies(dependencies, require?)` | Replaces the dependencies (a list, or one dependency). |
| `box:AddDependency(element, condition, options?)` | Adds one dependency. `options` is `{ Match, Invert }`. |
| `box:ClearDependencies()` | Removes all dependencies: the box is always shown. |
| `box:SetRequire("All" or "Any")` | Changes how many dependencies must be met. |
| `box:Refresh()` | Checks immediately instead of at the next poll. |
| `box:IsRevealed()` | Whether the content is shown. |
| `box:OnRevealed(callback)` | Calls `callback(revealed)` when it's shown or hidden and returns a connection. |
| `box:GetContainer()` | The Frame the elements are parented to. |
| `box:Destroy()` | Destroys the box and every element in it. |

`Lucent.DependencyBox.new(parent, config)` craetes a box on any Frame. `box.Revealed` is whether the conditions hold and `box.Visible` whether the content is shown (a box inside a hidden box is not).

## Notes

- Conditions are checked 20 times a second, so changes made from scripts or with `{ Callback = false }` also count.
- Elements keep running while hidden: callbacks, keybinds and `SetValue` still run.
- An element you hid yourself with `SetVisible(false)` stays hidden when the box is showing its content. Calling `SetVisible(true)` on an element of a hidden box shows it anyway.
- A `Divider` has no fade. It appears and disappears with the box.
- A source that is destroyed counts as not holding.
