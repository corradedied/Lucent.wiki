# Events and Signals

Lucent uses its own small event class instead of `BindableEvent`, so nothing extra is parented to the game.

## Using a signal

```lua
local connection = window.VisibleChanged:Connect(function(visible)
	print("visible:", visible)
end)

window.Destroyed:Once(function()
	print("window gone")
end)

connection:Disconnect()
print(connection.Connected) --> false
```

| Member | Description |
| ------ | ----------- |
| `signal:Connect(callback) -> connection` | Calls `callback` every time the signal fires. |
| `signal:Once(callback) -> connection` | Calls `callback` the first time only, then disconnects. |
| `connection:Disconnect()` | Stops listening. Safe to call repeatedly. |
| `connection.Connected` | `true` until disconnected. |

Lucent also uses `signal:Fire(...)` and `signal:Destroy()` internally. Treat signals owned by Lucent objects as **read-only**.

### How callbacks run

- Each callback runs in its **own thread** (`task.spawn`) as soon as the signal fires, so a callback that errors or yields does not stop other listeners.
- Disconnecting during a fire is safe.
- Arguments are passed through exactly as listed below.

> [!WARNING]
> **Signals have no `:Wait()`.** `window.VisibleChanged:Wait()` errors. Use `Once` with a callback instead.

## All signals

### Window

| Signal | Arguments | Fires when |
| ------ | --------- | ---------- |
| `TabAdded` | `tab` | A tab is created |
| `TabRemoved` | `tab` | `window:RemoveTab(tab)` removes a tab |
| `VisibleChanged` | `visible` | The menu is shown or hidden |
| `CollapsedChanged` | `collapsed` | The core window's tab list folds or unfolds |
| `CompactChanged` | `compact` | Compact mode turns on or off |
| `Destroyed` | none | The window is destroyed (just before its signals are cleared) |

### Tab

| Signal | Arguments | Fires when |
| ------ | --------- | ---------- |
| `Opened` | none | The tab opens |
| `Closed` | none | The tab closes |
| `SubTabChanged` | `subTab` | A different sub-tab becomes selected |

### Panel, sub-tab, row

| Signal | Arguments | Fires when |
| ------ | --------- | ---------- |
| `tab.Panel.CollapsedChanged` | `collapsed` | The panel folds or unfolds |
| `subTab.Selected` | none | This sub-tab becomes the selected one |
| `tab.Button.Clicked` | none | The tab row is clicked |

### Theme

| Signal | Arguments | Fires when |
| ------ | --------- | ---------- |
| `Lucent.Theme.Changed` | `key, value` | A theme key changes value |

## Signals only fire on real changes

`SetVisible(true)` while already visible, `SetCompact` to the same value, `Open()` on an open tab and `Theme.Set` with an unchanged value do nothing and fire nothing.

## Events you cannot catch

Some events happen **while an object is being constructed**, before you hold it:

| Situation | What to do |
| --------- | ---------- |
| Initial menu visibility in `CreateNavigation` | Read `window:IsVisible()` |
| `Open = true` in `CreateTab` | Read `tab:IsOpen()` |
| Automatic selection of the first sub-tab | Connect `tab.SubTabChanged` first, or read `tab:GetSelectedSubTab()` |
| `Compact = true` in `CreateNavigation` | Read `window:IsCompact()` |

## Cleanup rules

- Signals owned by a window or tab are **destroyed with it**. You do not need to disconnect those.
- **`Lucent.Theme.Changed` is global.** Your connections to it survive window destruction. Disconnect them yourself.
- Connect to `window.Destroyed` to run your own cleanup once, for example:

```lua
local themeConnection = Lucent.Theme.Changed:Connect(function(key) end)
window.Destroyed:Once(function()
	themeConnection:Disconnect()
end)
```

## Example: an automatic status line

```lua
local status = tab:CreateLabel("Menu: shown") -- (Unreleased) Label

window.VisibleChanged:Connect(function(visible)
	status:SetText("Menu: " .. (visible and "shown" or "hidden"))
end)

window.TabAdded:Connect(function(newTab)
	status:SetText("Tab added: " .. newTab.Name)
end)
```
