# Performance and Quality

Lucent's glass look is built from many thin layers, a real background blur and a few animated effects. That is fine on a normal computer and costs frame time on a low-end one. **`Lucent:SetQuality`** disables the expensive part off.

```lua
Lucent:SetQuality("Low")   -- flatter and cheaper
Lucent:SetQuality("High")  -- everything (the default)
print(Lucent:GetQuality()) --> "High" or "Low"

-- or from the start
local window = Lucent:CreateNavigation({ Title = "My script", Quality = "Low" })
```

The name is not case-sensitive (`"low"` works). Any other name is an error that lists the two levels.

## What each level does

| | High (default) | Low |
| - | -------------- | --- |
| Background blur | A `UIBlur` on the panels in front and a `BlurEffect` while the menu is open | **Off.** No `BlurEffect` is created, the dark backdrop still fades in |
| Panels (window, tab panels, notifications, dialogs, keybind menu) | Sheen, tint and specular layers on top of the fill | **Left out**, fill and rim only |
| Rows and chips (buttons, toggles, inputs, tabs and so on) | Sheen layer and gradient rim, hover and press are animated | **No sheen and no rim**, hover and press change at once |
| Shadows | Soft drop shadows, and inset shadows inside elements | **Off** |
| Particles | Faint dust in notifications, dialogs and the loading panel | **Off** |
| Search jump effect | Glow, ring, light band, ripples and a spinning gradient | **Ring and one glow only**, nothing spins |

Everything works the same no matter the quality - only the look changes. Low is flatter.

## How much does it save?

Measured with version 0.8.0 in a real Roblox client with `tools/QualityBenchmark.lua`: one window, 400 elements (toggles, sliders, buttons and inputs), a 2560x1369 window, High and Low taken in turns (6 rounds of 3.5 seconds each) so that drift cancels out. The test evironment is a fast desktop that runs the empty game at about 290 FPS.

| | High | Low | Change |
| - | ---: | ---: | ---: |
| **Visible UI objects** (a count, not a measurement) | 3856 | 3444 | **-10.7%** |
| **GPU time** per frame | 1.82 ms | 1.70 ms | **-6.8%** |
| Frame time | 3.47 ms | 3.25 ms | -6.4% |
| FPS | 290.3 | 307.8 | +6.0% |
| CPU time per frame | 3.78 ms | 3.69 ms | -2.4% |

A second, separate run gave the same picture with different numbers:
- GPU time 1.85 ms to 1.59 ms (**-14%**)
- FPS 285.8 to 288.9 (+1%, less than the run-to-run spread of about 16 FPS)
- CPU time unchanged within noise.

What to take from it:

- **What is certain is the work removed:** about 11% fewer GuiObjects are created, and the real blur, every shadow, every sheen, and rim layer are gone. Those counts don't depend on the computer.
- **GPU time goes down by roughly 7% to 14%** here. Run to run it moves by a few percent, so read it as "a bit less than a tenth", not as an exact figure.
- **The frame rate barely changes in this environment**, because at about 290 FPS, the frame is limited by the CPU and the engine, not by drawing Lucent. If the frame is not waiting for the GPU, drawing less cannot make it faster. A different or low-end computer, especially one with an integrated GPU, a high resolution or a game that is already heavy on the GPU, spends a bigger share of the frame on the blur and the layers, so it's where Low helps most. **No figure for a low-end device was measured**, so none is promised here.
- Low is not free of cost either: nothing is added, but the switch itself touches every layer once.

> [!NOTE]
> These numbers are from before 0.9.0 added particles, inset shadows and `UIBlur`. The cost of `UIBlur` can't be measured until [Roblox draws it in live games](Effects#uiblur-is-not-live-yet).

### Measure it on your own system and environment

```lua
loadstring(readfile("lucent/tools/QualityBenchmark.lua"))()
-- or with your own size: shared.LucentBench = { Rounds = 6, Seconds = 3.5, Elements = 100 } before the call
```

It builds the window, alternates High and Low, prints a table like the one above, and destroys the window. Run it with the game window in front and nothing else changing on the screen. Run it twice and compare. `Elements` is how many of each kind are added (100 builds 400). The numbers come from `RunService.RenderStepped` and `Stats.PerformanceStats` (GPU and CPU).

## Changing it at any time

- **Every window follows it**, also the ones that exist already, and the effects fade back in when you go back to `"High"`.
- Elements made while it's Low are born without the layers.
- The setting is global, not per window. `window:SetBlur(true)` still means "I want the blur", but on Low there is no blur to show.
- `Lucent:Destroy()` puts it back to `"High"`, so a reload starts clean. `CreateNavigation` called again keeps it.

> [!TIP]
> To choose it for the player, put it on a toggle: `Lucent:SetQuality(state and "Low" or "High")`. `Example.lua` has a button for it in Window > Menu.

## Loading only what's used

Quality is about drawing less. Lucent also **loads less**: the elements you don't use and the search jump effect (`Spotlight`) are only loaded the first time something needs them. See [Loading Lucent](Loading-Lucent#what-happens-on-each-run).

## Cleaning up

Everything an element creates is owned by a Janitor and released with it, so **destroying a window leaves nothing behind** - no connection to `UserInputService`, `RunService` or the theme, no running tween and no delayed call that can still fire. The Janitor also cancels the tweens of an instance it destroys, and the tooltip, notifications and dialogs release their own tweens when they go away. See [Core Concepts](Core-Concepts#ownership-and-cleanup).
