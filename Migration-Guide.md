# Migration Guide

## Upgrading from 0.2.x to 0.3.0

0.3.0 contains **breaking changes** to how the core window is created and reached.

### 1. The window is created by `CreateNavigation`

In 0.2.x, loading the library created the core window from `getgenv().LucentConfig`. In 0.3.0 loading creates **nothing**.

**Before (0.2.x)**

```lua
getgenv().LucentConfig = {
	LocalPath = "Lucent/src",
	Title = "Lucent",
	Subtitle = "My script",
	ToggleKey = Enum.KeyCode.RightShift,
	Theme = { Accent = Color3.fromRGB(104, 196, 255) },
}

local Lucent = loadstring(readfile("Lucent/src/init.lua"))()
local tab = Lucent:CreateTab({ Name = "Combat", Icon = "Lucent/assets/logo.png", IconTint = false })
```

**After (0.3.0)**

```lua
local Lucent = loadstring(readfile("Lucent/src/init.lua"), "=Lucent")({
	LocalPath = "Lucent/src", -- loader settings go here
})

local window = Lucent:CreateNavigation({ -- window options go here
	Title = "Lucent",
	Subtitle = "My script",
	ToggleKey = Enum.KeyCode.RightShift,
	Theme = { Accent = Color3.fromRGB(104, 196, 255) },
})

local tab = window:CreateTab({ Name = "Combat", Icon = "Lucent/assets/lucent_logo.png", IconTint = false })
```

### 2. Where things moved

| 0.2.x | 0.3.0 |
| ----- | ----- |
| `getgenv().LucentConfig` window options | `Lucent:CreateNavigation({ ... })` |
| `Lucent:CreateTab(...)` | `window:CreateTab(...)` |
| `Lucent:GetTab("Window").Panel` to reach window methods | The window itself: `window:Hide()`, `window:SetTitle(...)`, `window.VisibleChanged`, ... |
| `Lucent.Window` | `Lucent.Navigation` or `Lucent:GetNavigation()` |
| `Lucent.Gui` | `window.Gui` or `window:GetGui()` |
| Window methods and re-exported signals on the library | Only on the window returned by `CreateNavigation` |

### 3. Asset files were renamed

Bundled images now carry a `lucent_` prefix so they cannot collide with other scripts:

| Before | After |
| ------ | ----- |
| `assets/logo.png` | `assets/lucent_logo.png` |
| `assets/glow.png` | `assets/lucent_glow.png` |

Update any icon paths that point at the old names, refresh your local copy of the `assets/` folder, and clear your cache folder. Give **your own** icon files unique names too (for example `prism_logo.png`).

### 4. Titles are shown as given

The core window title is no longer forced to capital letters. Capitalize it yourself if you want it.

### 5. Things that are new and optional

- `Window:CreateTab`, `Window.Destroyed`, and a safe second call to `Window:Destroy`.
- Smooth dragging: `DragSmoothing`, `Window:SetDragSmoothing` / `GetDragSmoothing`.
- Cursor unlock: `UnlockCursor`, `Window:SetUnlockCursor` / `GetUnlockCursor`.
- Compact mode: `Compact`, `Window:SetCompact` / `ToggleCompact` / `IsCompact`, `CompactChanged`.

### Upgrade checklist

- [ ] Move window options from `LucentConfig` into `Lucent:CreateNavigation`.
- [ ] Keep only loader keys (`LocalPath`, `BaseUrl`, `AssetsPath`, `AssetsUrl`, `CacheFolder`) in the loadstring table.
- [ ] Create tabs with `window:CreateTab`.
- [ ] Replace `Lucent.Window` / `Lucent.Gui` / `Lucent:GetTab("Window").Panel` usages.
- [ ] Rename or update asset references (`logo.png` to `lucent_logo.png`) and clear the cache.
- [ ] Update your copy of `Lucent.d.luau`.
