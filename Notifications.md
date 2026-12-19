# Notifications

<img width="300" height="400" alt="notifications" src="https://github.com/user-attachments/assets/01f89b41-c2d1-4485-91fe-d919c54a2af2" />

**Notifications** are toasts for quick, non-blocking feedback: timed popups that go away on their own, persistent messages you can update or close, optional sounds and a callback for your own logic when they dismiss.

They do **not** need the menu. A notification has a screen gui of its own, so it shows while the menu is closed. Its surface is translucent, like the panels of the menu (it follows the theme's `SurfaceTransparency`), so the game stays visible through it. They can be sent before `CreateNavigation` as well.

```lua
local notification = Lucent:Notify({
    Title = "New Message",
    Subtitle = "You received a new message from a friend.",
    Icon = "rbxassetid://132228700346004",
    Duration = 10,
    Priority = "Low",
})
task.wait(10)
notification:Close()
```

## Sending

| Call | What it does |
| ---- | ------------ |
| `Lucent:Notify(config)` | Sends a notification and returns it (`Lucent.Notify(config)` also works). A plain string is the title. |
| `Lucent.Notification.new(Lucent.Notifier, config)` | The class behind it, for custom managers. You rarely need it. |

### Settings

| Setting | Default | Description |
| ------- | ------- | ----------- |
| `Title` | `"Untitled"` | The title. RichText markup allowed. |
| `TitleColor` | `nil` | `Color3` of the title. `nil` = the theme's `Text`. |
| `Subtitle` | `"No Content"` | The description. It wraps, so the notification grows with it. |
| `SubtitleColor` | `nil` | `Color3` of the description. `nil` = the theme's `TextMuted`. |
| `Duration` | `5` | Seconds the notification stays. The time starts when it's **shown** (not while it waits in the queue), pauses while the mouse is over it, and a thin progress bar at the bottom. |
| `Persist` | `false` | `true`: no duration, the notification stays until it's closed. |
| `Priority` | the least important one | A name or a number of the [priorities](#priorities). Decides the color and the place in the queue. |
| `SoundId` | `nil` | Played once when the notification is shown. Takes an asset id, a link or the path `getcustomasset()` returned, like [icons](Icons-and-Assets). |
| `Volume` | `3` | Volume of that sound. |
| `Icon` | `nil` | An icon or image in front of the title. Any [icon source](Icons-and-Assets). |
| `IconColor` | `nil` | `Color3` that tints the icon. `nil` = the image keeps its own colors. |
| `Source` | `"Lucent"` | Small text that says what sent the notification. Always shown **uppercased**. `false` or `""` hides it. |
| `Closable` | `false` | The user can close it, with a close button (the Lucide `x` icon, `Notification.CloseIcon`) or a click, as the [`CloseMethod`](#closing) says. Always on for `Persist` notifications, as there is no other way to dismiss them. |
| `Callback` | `function() end` | Called **once, when the notification closes**, with the reason: `"Expired"` (the time ran out), `"Closed"` (the close button, a click or `:Close()`), `"Dismissed"` (`:Dismiss()` or `:Destroy()`), or `"Cleared"` (`Lucent:ClearNotifications()`). Use it for process-style work. |

## Methods

| Method | Description |
| ------ | ----------- |
| `SetTitle(text)` | Changes the title. The change is [animated](#animations). |
| `SetSubtitle(text)` | Changes the description. The change is [animated](#animations) and the notification (and the ones around it) reposition to the new height. |
| `Close(animate)` | Closes the notification like one whose time ran out: it slides and fades out and the others take its place. The callback gets `"Closed"`. |
| `Dismiss(instant)` / `Destroy(instant)` | Closes it **the same way** (slide, fade, the others glide) and frees its resources. The callback gets `"Dismissed"`. `Dismiss(true)` removes it at once, without the animation. |

All of them work while the notification still waits in the queue, and do nothing once it's closed. The fields `Title`, `Subtitle`, `Duration`, `Persist`, `Closable`, `Priority` (the number), `PriorityName`, `Source`, `State` (`"Queued"`, `"Shown"`, `"Closed"`), and `Closed` are readable.

```lua
local download = Lucent:Notify({ Title = "Downloading", Subtitle = "0%", Persist = true })
for percent = 25, 100, 25 do
    task.wait(1)
    download:SetSubtitle(percent .. "%")
end
download:SetTitle("Done")
task.wait(1)
download:Close()
```

## Animations

- **In:** the toast slides in from its edge and fades in, then the title, the description and the small line at the bottom appear one after the other.
- **Updating text:** `SetTitle` and `SetSubtitle` fade the old text out and the new text in. The new text starts in the priority's color and settles into its own, and the toast flashes: its tint lights up and the stripe widens for a moment. The notification grows or shrinks to the new text while the others move with it. Updates that come quickly one after the other (a progress percentage) show only the latest text.
- **Hovering:** the time stops while the cursor is on a notification, and it shows: the tint gets stronger and the time bar dims. The close button turns a quarter when the cursor is on it.
- **Out:** every way of closing is the same animation: the toast slides out and fades, then the space closes up and the next one in the queue comes in. A priority change (`SetNotifyPriority`, a theme color) fades the colors to the new ones.

## Priorities

A priority is a **name with a number**. The **lower** the number, the more attention it needs. Define them in `CreateNavigation` (or later with `Lucent:SetNotifyPriority`):

```lua
Lucent:CreateNavigation({
    Notifications = {
        Priority = {
            Urgent = 0,  -- e.g. errors
            Warning = 1, -- e.g. warnings
            Low = 2,     -- e.g. info / debug notifications
        },
    },
})
```

That table is also the default. A notification takes one with `Priority = "Warning"` (case doesn't matter) or `Priority = 1`. Without a priority, it gets the **least important** one. A number that isn't in the table is accepted too (it just has no name).

A priority is easy to tell apart on screen:

- the **stripe** on the left edge, a **wash** of its color across the toast, the **time bar** and the priority's **name** (bottom right) all take its color
- **urgent is red, warning is orange, low is blue**. The color comes from the name when it says what it is (`Urgent`, `Critical`, `Error` = red, `Warning`, `Warn` = orange, `Low`, `Info`, `Debug` = blue). Any other name is colored by where its number sits between the most and the least important one, fading red to orange to blue. The three colors are the theme keys `NotifyUrgent`, `NotifyWarning` and `NotifyLow`
- more important notifications leave the queue first

## The queue and the cap

At most, **`Cap`** notifications (default `5`) are on screen at once. The rest wait in a queue and are shown as places free up, **the most important first**, then in the order they were sent. **Nothing is ever cut or dropped**. A waiting notification keeps all its settings and its `Duration` only starts when it's shown. Lowering the cap never removes a notification that is already on screen. `0` (or `false`) means no cap.

Persistent notifications keep their place until they're closed, so a few of them can hold back the queue.

## The side

Notifications stack in one corner of the screen: `"TopLeft"`, `"TopRight"`, `"BottomLeft"` or `"BottomRight"` (default). The newest one is closest to the screen edge and slides in from it. The top corners start below Roblox's own top bar.

| Function | Description |
| -------- | ----------- |
| `Lucent:SetNotifySide(side)` | Moves the notifications, those already on screen included. Case and separators don't matter (`"top right"` works). |
| `Lucent:GetNotifySide()` | The current side. |
| `Lucent:SetNotifyCap(cap)` / `GetNotifyCap()` | The cap. |
| `Lucent:SetNotifyPriority(table)` / `GetNotifyPriority()` | The priorities. Notifications that're on screen or waiting follow. |
| `Lucent:SetNotifyCloseMethod(method)` / `GetNotifyCloseMethod()` | `"Button"` or `"Click"`, see [Closing](#closing). Notifications that're on screen follow. |
| `Lucent:ClearNotifications(instant)` | Closes every notification, the waiting ones too (callback reason `"Cleared"`). |

## Closing

A notification the user can close is **`Closable`** (always the case for `Persist`). How it's closed is the `CloseMethod`:

| `CloseMethod` | What it does |
| ------------- | ------------ |
| `"Button"` (default) | A close button is shown in the corner of every `Closable` notification. |
| `"Click"` | **No close button.** A click anywhere on a `Closable` notification closes it. The text then uses the whole width. |

A notification that isn't `Closable` has neither: it goes away when its time runs out. While the pointer is over a notification the time stops, in both methods. The `Callback` gets `"Closed"` either way. Change it while the script runs with `Lucent:SetNotifyCloseMethod("Click")`; notifications on screen follow at once.

## CreateNavigation: the Notifications table

All notification options are in one table, `Notifications`:

```lua
Lucent:CreateNavigation({
    Notifications = {
        Side = "TopRight",
        Cap = 3,
        Priority = { Urgent = 0, Warning = 1, Low = 2 },
        CloseMethod = "Click",
        OnError = true,
    },
})
```

| Key | Default | Description |
| --- | ------- | ----------- |
| `Side` | `"BottomRight"` | The corner. `"TopLeft"`, `"TopRight"`, `"BottomLeft"` or `"BottomRight"`. |
| `Cap` | `5` | The most notifications on screen at once. The rest wait in a queue and none is cut (`0` = no cap). |
| `Priority` | `{ Urgent = 0, Warning = 1, Low = 2 }` | The priorities. Names with numbers, lower = more important. |
| `CloseMethod` | `"Button"` | `"Button"` or `"Click"`, see [Closing](#closing). |
| `OnError` | `false` | **Notifications for problems.** Script errors and Lucent errors show an **Urgent** notification that stays until it's closed, and when Lucent warns, it shows a **Warning** one. |

Invalid values (an unknown side, a priority that is not a number...) are reported with a warning and ignored.

### Reporting errors

With `Notifications = { OnError = true }`:

- an error in your script (and any other executor script) shows an Urgent notification titled **Script error**. An error that comes from Lucent shows **Lucent error**
- every `warn` of Lucent (a callback that errored, an unknown option...) shows a Warning notification titled **Lucent warning**
- failing to build the window in `CreateNavigation` shows an Urgent notification as well
- the same message is only shown once every three seconds, and at most four problem notifications appear per two seconds, so a script that errors every frame cannot cover the screen

**Loading problems** are always shown, whatever the flag says (it cannot be read while Lucent is still loading): a module of Lucent that cannot be read, compiled, or run shows an Urgent notification titled **Lucent failed to load** before the error is thrown, since without Lucent there is no window to tell you.
