# Sub-Tabs

<img width="400" height="400" alt="4" src="https://github.com/user-attachments/assets/091ec89f-83e7-453e-b8a1-58fd1c507dba" />

A tab can hold several **pages**. A strip of **sub-tab buttons** appears under the panel header; clicking one shows its page. The selected button gets a glowing underline that **grows from the center** outward.

```lua
local combat = window:CreateTab({ Name = "Combat" })

local aim = combat:AddSubTab({ Name = "Aim" })
local visuals = combat:AddSubTab({ Name = "Visuals", Icon = "lucent/assets/prism_eye.png", IconTint = false })

aim:GetContainer()             -- page-specific elements go here
combat:GetContainer()          -- elements here show on every page
combat:SelectSubTab("Visuals") -- or visuals:Select()
```

## Creating sub-tabs

`tab:AddSubTab(config) -> SubTab`

| Key | Type | Default | Description |
| --- | ---- | ------- | ----------- |
| `Name` | `string` | required | Button text. A missing or non-string name raises `Lucent: AddSubTab expects { Name = string, Icon = ... }`. |
| `Icon` | icon source | `nil` | Small (14 px) icon before the name. |
| `IconTint` | `boolean` | `true` | Tint the icon with the text color. |
| `Select` | `boolean` | `false` | Select this sub-tab immediately. The **first** sub-tab is always selected. |

The strip appears when the first sub-tab is added and disappears again when the last one is removed.

## Where elements go

| Container | Shown | Use for |
| --------- | ----- | ------- |
| `tab:GetContainer()` | on **every** page, between the strip and the page | shared rows such as a "Reset" button |
| `subTab:GetContainer()` | only while that page is selected | page-specific content |

Order inside a panel is: strip, then shared elements, then the selected page.

> [!IMPORTANT]
> The strip uses `LayoutOrder = -1` and pages use `LayoutOrder` values from **1,000,000** up. Leave the `LayoutOrder` of your own elements between those numbers (the default `0` is fine) so they stay between the strip and the pages.

## Tab methods

| Method | Description |
| ------ | ----------- |
| `AddSubTab(config)` | Creates a page and its button. |
| `GetSubTab(name) -> SubTab?` | First sub-tab with that name. |
| `GetSubTabs() -> { SubTab }` | All sub-tabs in order. |
| `GetSelectedSubTab() -> SubTab?` | The selected one. |
| `SelectSubTab(target)` | Select by `SubTab` or by name. Does nothing if the target is unknown, belongs to another tab or is already selected. |
| `RemoveSubTab(target)` | Remove by `SubTab` or name. If it was selected, a neighbor is selected instead. |

## SubTab fields and methods

| Member | Description |
| ------ | ----------- |
| `Tab`, `Name`, `Icon`, `IconTint`, `Order` | Basic info. |
| `Button` | The strip button (`TextButton`, named `SubTab_<Name>`). |
| `Label` | The button's `TextLabel`. |
| `Page` | The page `CanvasGroup` (named `Page_<Name>`). Same as `GetContainer()`. |
| `Selected` | Signal fired when this sub-tab becomes the selected one. |
| `GetContainer()` | The page frame to parent elements into. |
| `AddLabel(config?)` | Adds a [Label](Labels) to this page. |
| `AddDivider(config?)` | Adds a [Divider](Dividers) to this page. |
| `IsSelected()` | Whether it is the selected page. |
| `Select()` | Same as `tab:SelectSubTab(subTab)`. |
| `SetName(name)` | Renames the button and page. |
| `SetIcon(icon, tint?)` | Changes the icon. |

Tab-level signal: `tab.SubTabChanged` fires with the newly selected `SubTab`.

## How switching looks

1. The old page fades out quickly while its underline collapses back to the center.
2. After a short delay the new page fades in while its underline grows outward.
3. The panel eases to the new page's height.

The very first selection is instant (nothing to fade out).

## Edge cases and reminders

> [!IMPORTANT]
> - **Signals for the first sub-tab fire early.** The first `AddSubTab` selects itself inside the call, before you hold the `SubTab`. Connect `tab.SubTabChanged` **before** adding sub-tabs if you need to hear it, or read `tab:GetSelectedSubTab()`.
> - **The strip scrolls horizontally with no scrollbar.** Many sub-tabs simply scroll sideways. Keep the count and the names short.
> - **Removing a sub-tab destroys its page** and every element parented to it. Labels and dividers on that page release themselves automatically.
> - **`SelectSubTab("Name")` with an unknown name does nothing** and gives no warning.
> - **Names are not unique**, and `GetSubTab` returns the first match.
> - **A tab with no sub-tabs** works exactly as before; it has no strip and uses only its own container.
