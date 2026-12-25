# Effects

Lucent uses three of Roblox's native UI effects. `Lucent.Effects` is the small layer in front of them, so themes, fading, [quality](Performance-and-Quality), and limits are handled in one place. You can use it on your own custom frames too.

| Effect | Roblox class | Where Lucent uses it |
| ------ | ------------ | -------------------- |
| [Blur](#blur) | `UIBlur` | Core window, tab panels, Keybind Menu, the background of a dialog |
| [Particles](#particles) | `ParticleEmitter2D` | Notifications, dialogs, and the loading panel |
| [Depth](#depth) | `UIShadow` (inset) | Toggles, checkboxes, the knobs of toggles and sliders, buttons, dropdown lists, the KeyPicker menu, the Colorpicker, the Settings menu, and the card of a dialog. Lighter in the core window, tab/sub-tab buttons, the search list, and its results |

`Lucent.Effects.Supported()` returns which classes the client has: `{ Blur, Particles, Depth }`.

## UIBlur is not live yet

> [!IMPORTANT]
> `UIBlur` is in **Roblox Studio beta** (announced on [December 9, 2026](https://devforum.roblox.com/t/studio-beta-uiblur/5025072)). Live clients can already create the class but **don't draw it**, so you'll see no difference in games yet. A script can't detect this.

That's why the default blur mode, `"Auto"`, keeps the full-screen `BlurEffect` on next to it. When Roblox releases `UIBlur`, turn the fallback off:

```lua
Lucent.Effects.Blur.Released = true -- before CreateNavigation: "Auto" now only uses UIBlur
-- or for one window
window:SetBlur("Native")
```

The look of `UIBlur` in Lucent couldn't be tested in a live game for the same reason. If it's too strong or too weak once it's out, change `BlurStrength`, `BlurColor` and `BlurTransparency` in the [theme](Theming#blur-and-backdrop).

## Blur

```lua
local blur = Lucent.Effects.Blur.Attach(frame, { Priority = 1 })
blur:Destroy()
```

- The frame needs a translucent background and must not be inside a `CanvasGroup`. It can be one itself and the blur then fades with it.
- Roblox draws at most 10 blurs that cover 1.5 times the screen together. Lucent creates 9: the highest `Priority` first, then the highest `ZIndex`. Panels that don't get one keep the rest of their glass look.
- For a frame that isn't a `CanvasGroup`, `blur:SetLevel(0 to 1)` fades it.
- The blurs follow the window's `Blur` option.

## Particles

```lua
local dust = Lucent.Effects.Particles.Ambient(frame, { Color = Color3.fromRGB(104, 196, 255), Rate = 4 })
dust:SetEnabled(false)
```

| Option | Default | Description |
| ------ | ------- | ----------- |
| `Color` | the accent | Color of the particles. |
| `Rate` | `4` | New particles per second. |
| `Size` | `5` | Size in pixels. |
| `Speed` | `7` | Pixels per second. |
| `Lifetime` | `4` | Seconds, plus or minus 30%. |
| `ZIndex` | `0` | Behind the content. |

At most, **4 emitters** run at once. The next one starts when one stops. Lucent only uses them on things that are shown for a short time, never on buttons, or rows, and it's best to do the same. Use a `CanvasGroup` or a frame with `ClipsDescendants` to keep them inside.

## Depth

An inset shadow, drawn **inside** an element, that makes it look carved in or raised.

```lua
Lucent.Effects.Depth.Apply(button, "Button") -- the button needs its own UICorner
```

| Kind | Looks like | Used for |
| ---- | ---------- | -------- |
| `"Well"` | Carved in: dark under the top edge | Toggles, checkboxes |
| `"Knob"` | Round: shaded at the bottom | Knobs of toggles and sliders |
| `"Button"` | Raised: shaded at the bottom and the sides | Buttons, the footer buttons of a dialog, tab/sub-tab buttons, search results |
| `"Surface"` | Wide and soft along the inside | Menus, the search list, the core window, and the card of a dialog |

A third argument makes it lighter: `Depth.Apply(row, "Button", 0.6)` is 60% as dark. It returns the `UIShadow`, which is removed together with the object. The [theme](Theming#shadows-glow-and-particles) key `InsetShadowTransparency` sets how dark all of them are.

> [!TIP]
> Don't put it on a `CanvasGroup` that fades: `UIShadow` ignores the group's transparency. `Depth.Inside(group, "Surface")` puts it on a frame inside of the group for you.

The drop shadow behind a panel isn't one of these. It's an image, see [Glass and Acrylic](Glass-and-Acrylic#acrylic-panels).

## Turning effects off

```lua
window:SetBlur(false)                           -- the blurs
Lucent.Theme.Set("ParticleTransparency", 1)     -- the particles
Lucent.Theme.Set("InsetShadowTransparency", 1)  -- the inset shadows
Lucent:SetQuality("Low")                        -- all of them, and everything else that costs frame time
```
