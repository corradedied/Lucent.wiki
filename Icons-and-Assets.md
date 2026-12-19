# Icons and Assets

Anywhere Lucent asks for an `Icon` (tab icons, sub-tab icons, the window `Logo`) you can pass many kinds of sources. This page lists them all, explains how they are resolved, and covers Lucent's bundled images and the cache.

## Accepted icon sources

| Source | Example |
| ------ | ------- |
| **Lucide icon name** | `"home"`, `"moon"`, `"chevron-right"`, `"lucide:settings"` (see [Lucide icons](#lucide-icons)) |
| Asset id (number) | `6031094678` |
| Asset id (numeric string) | `"6031094678"` |
| Content string | `"rbxassetid://6031094678"`, `"rbxasset://..."`, `"rbxthumb://..."`, `"rbxgameasset://..."` |
| Roblox asset URL | `"https://www.roblox.com/asset/?id=6031094678"` |
| `getcustomasset(...)` result | `getcustomasset("Prism/assets/prism_logo.png")` |
| Workspace file path | `"MyScript/assets/icon.png"`, or `Lucent.Assets.Path("lucent_logo.png")` for a bundled image |
| HTTPS URL | `"https://raw.githubusercontent.com/.../icon.png"` (downloaded once, then cached) |
| Registered name | `"gem"` after `Lucent.Icons.Register("gem", ...)` |
| Sprite sheet / options table | `{ Image = ..., RectOffset = Vector2, RectSize = Vector2, Tint = false }` |
| Built-in logo | `Lucent.Icons.Logo` (the string `"lucent:logo"`) |
| `nil` or unusable | shows a lettered badge |

```lua
window:CreateTab({ Name = "Home", Icon = "home" }) -- a Lucide icon, by name
window:CreateTab({ Name = "Combat", Icon = 6031094678 })
window:CreateTab({ Name = "Visuals", Icon = "Prism/assets/prism_eye.png", IconTint = false })
window:CreateTab({ Name = "Misc" }) -- lettered badge: "M"
```

## Lucide icons

Any string that is the name of a [**Lucide**](https://lucide.dev/icons) icon works as an icon source, so an icon is as easy as `Icon = "home"`. The icons come from [**Molto**](https://molto.pages.dev), an icon registry for Roblox executors:

- The first time an icon is needed, Lucent downloads Molto's loader (a copy is kept in the cache folder, in case the site is down later and to reduce requests) and the sprite sheet of the icon. Molto keeps the sprite sheets on disk (`molto-icons/`), so after the first run, nothing is downloaded again.
- **Nothing from the site runs unless Lucent knows its [checksum](https://en.wikipedia.org/wiki/Checksum).** Molto's loader and icon list (`providers/lucide.lua`, which Molto also runs) are pinned by SHA-256 inside Lucent. The loader copy in the cache folder is checked before it's used, the icon list is checked and put in place before Molto looks for it (so Molto never downloads and runs one of its own), and a file that doesn't match isn't ran: the icon shows its fallback and warns. Without `readfile`, `writefile`, `makefolder`, `isfile`, `isfolder` and `getcustomasset`, Lucide icons aren't available at all. A newer Molto is downloaded when Lucent updates the pinned checksums. The sprite sheets are only images.
- An icon is fetched the first time a tab, button or element uses. It appears a moment later without a placeholder, as soon as it's there. `Lucent.Icons.Prefetch({ "home", "moon" })` fetches names in the background in advance.
- Names are case-insensitive and ignore `_` and spaces (`"Chevron_Right"` is `"chevron-right"`). A `lucide:` prefix is allowed (`"lucide:moon"`) and aliases of Lucide work too (`"home"` is `"house"`).
- Lucide icons are also tinted with the icon color like any other icon.
- A registered name or a file in your workspace takes priority over a Lucide icon with the same name. A name Molto doesn't know, or an executor without `game:HttpGet`, falls back to the lettered badge like any unusable source.

```lua
window:CreateTab({ Name = "Home", Icon = "home", Open = true })
Lucent.Icons.Register("Look", "palette")  -- a registered name can point at a Lucide icon too
Lucent.Icons.Lucide.Fetch("moon")         -- (yields) the sprite spec of an icon, or nil
Lucent.Icons.Lucide.List()                -- (yields) every icon name Molto has
```

Lucent's own interface doesn't depend on Molto. Its icons are Lucide images hosted on Roblox, so they show on any executor, with no download and no `getcustomasset`:
- `x` (the close button of a notification)
- `settings` (the gear of an element's Settings)
- `chevron-right` (tab rows and panel headers)
- `square-plus` (an unbound KeyPicker)
- `search` (the magnifier of the [search bar](Search))
- `check` (the selection mark of a checkbox `Toggle` and a `Dropdown`).

They're `Lucent.Icons.Builtin`, and you can use them as sources of your own: `Icon = "lucent:check"`.

If Molto cannot be loaded (the site is down, no `game:HttpGet`, or its loader errors), a Lucide icon name shows the lettered badge instead. Waiting for the loader never blocks anything for more than 20 seconds.

### Examples

| Source | Looks like |
| ------ | ---------- |
| `rbxassetid` | ![rbxassetid](https://github.com/user-attachments/assets/cdc02ea2-e3c0-40bf-b755-ba8e79ff07c5) |
| `getcustomasset` | ![getcustomasset](https://github.com/user-attachments/assets/5c9dfbea-73aa-42cc-bd3c-0e9de7f7b80e) |
| workspace path | ![workspace path](https://github.com/user-attachments/assets/1f27d31c-46f1-4e95-b208-7d2335e169b4) |
| HTTPS URL | ![https](https://github.com/user-attachments/assets/13097019-4ee4-4f50-8d32-66271d764488) |
| Sprite sheet | ![spritesheet](https://github.com/user-attachments/assets/30f0f01d-8492-4e05-8caa-0035a5959a9d) |
| Lettered badge (fallback) | ![badge](https://github.com/user-attachments/assets/0214a54d-c58c-4ca3-9fd9-075ec85afbf6) |

## How a source is resolved

Lucent checks the source in this order and uses the first match:

1. **Number**: greater than 0 becomes `rbxassetid://<id>`; zero or negative is unusable.
2. **Table**: the image is taken from `Image`, `Id`, `Asset`, `Source` or the first array entry (resolved by these same rules), then `RectOffset`, `RectSize` and `Tint` are applied on top.
3. **String** (whitespace trimmed; empty is unusable):
   1. All digits: an asset id (`0` is unusable).
   2. `"lucent:logo"` (any case): the built-in logo from the bundled assets. `"lucent:<name>"` (`x`, `check`, `chevron-right`, `settings`, `square-plus`, `search`): the icons of Lucent's own interface.
   3. Starts with `rbxassetid://`, `rbxasset://`, `rbxthumb://` or `rbxgameasset://`: used as given.
   4. Starts with `http://` or `https://`: a `roblox.com/asset` link is used as given; any other URL is downloaded into the cache and loaded with `getcustomasset`.
   5. A **registered name** (case-insensitive): resolved again using whatever it was registered as.
   6. A **workspace file path**, loaded with `getcustomasset` if the file exists.
   7. Otherwise: a **Lucide icon name** (see [Lucide icons](#lucide-icons)), if Molto has such an icon.
4. Anything else is unusable and shows the lettered badge.

> [!IMPORTANT]
> A registered name is checked **before** a file path. If you register a name that is also a real file path, the registration takes priority.

## Registering names

```lua
local Icons = Lucent.Icons

Icons.Register("gem", Icons.Logo)                      -- any source works
Icons.Register("Look", "palette")                      -- a Lucide name works too

window:CreateTab({ Name = "Theme", Icon = "look" })    -- names are case-insensitive

Icons.Has("gem")        --> true
Icons.Unregister("gem")
```

- Names are stored lowercase, so `"Look"` and `"look"` are the same name.
- A registration can point at another registered name. Chains are followed a few levels deep and then give up (a loop ends safely as an unusable icon).
- `Register(name, source)` requires a non-empty string name and a source (a string, an asset id number, or an icon table). Anything else raises an error. It returns `true` when the name was successfully registered.
- A name that can't be reached is **not registered**: Lucent warns and returns `false`. That is a name made only of digits (always read as an asset id), one that starts with `lucent:` (Lucent's own icons) and one that looks like a link or asset path (`https://...`, `rbxassetid://...`).
- `Icons.Has` and `Icons.Unregister` ignore a name that isn't a string.

## Tinting

`IconTint` (on tabs and sub-tabs) or `Tint` (inside an icon table) controls whether the image is multiplied by the icon color:

| Setting | Result |
| ------- | ------ |
| `true` (default) | The icon takes the text color, and the accent color while its tab is open. Best for single-color white icons. |
| `false` | The icon keeps its own colors. Use for logos and colored artwork. |

A table's `Tint` overrides the tab's `IconTint` for that icon. The built-in logo is untinted by default. At runtime use `tab:SetIconTint(bool)` or `window:SetLogoTint(bool)` to animate between the two.

## Sprite sheets

```lua
window:CreateTab({
	Name = "Combat",
	Icon = {
		Image = "Prism/assets/prism_sheet.png",
		RectOffset = Vector2.new(0, 0),
		RectSize = Vector2.new(160, 160),
		Tint = false,
	},
})
```

`RectOffset` and `RectSize` choose the part of the image to show (Roblox's `ImageRectOffset` and `ImageRectSize`). Icons are scaled to fit their square slot.

## Loading, fallbacks and failures

- The **previous icon stays visible** until the new image has finished loading, then they cross-fade.
- Lucent asks the engine to preload each image. If it **fails or times out** (wrong id, a **Decal** id instead of an **Image** id, missing file, moderated asset), the lettered badge is shown instead of an empty slot.
- The badge shows the first letter of the tab or sub-tab name inside a rounded outline.
- **URL images** need a download first. A badge is shown immediately and swaps to the image when it's ready. If the download fails, the badge stays. (The bundled logo doesn't: it was installed with the library and loads from disk.)
- The **window logo** and the **chevron arrow** use a small dot as their fallback instead of a letter.

> [!IMPORTANT]
> Use an **Image** asset id. A **Decal** id will not load; it shows the badge.

## Naming your own icon files

> [!IMPORTANT]
> Give your own image files **unique, prefixed names** (for example `prism_logo.png`, not `logo.png`). Lucent's bundled images were renamed with a `lucent_` prefix in 0.3.0 so they cannot collide with other scripts' files, and the same rule protects yours. Generic names can end up showing another script's image.

## URL icons and the cache

An `https://` icon is downloaded **once**:

- Saved as `LucentLib/cache/<hash>.<ext>`, where the hash is derived from the full URL and the extension from the URL path (`png` if it cannot tell). (`LucentLib/cache` also while `shared.LucentDev` is on.)
- The download must return an actual image. Responses that start with `404` or with `<` (an HTML page) are rejected.
- It then loads with `getcustomasset`.
- On later runs, the cached file is used immediately. The cache is never touched by Lucent updates and is safe to delete.

Requires `getcustomasset`, `writefile` and an HTTP method (`HttpGet`, or `request` / `http_request` as a backup). Missing any of them gives the lettered badge. See [Executor Compatibility](Executor-Compatibility).

> [!WARNING]
> Cached files are **not refreshed**. If the image behind a URL changes, delete the cached file (or the cache folder) to download it again.

## Bundled images

Lucent's own images come from the repository's `assets/` folder. The ones the library actually uses are downloaded **together with the modules** when Lucent installs itself, so they're on disk from the first moment and nothing is fetched while you use the library (see [Loading Lucent](Loading-Lucent)):

| File | Used for |
| ---- | -------- |
| `lucent_logo.png` | The built-in logo (`Lucent.Icons.Logo`) and the logo of the loading panel |
| `lucent_glow.png` | Soft glows and drop shadows (a blurred rounded rectangle that is 9-sliced and tinted) |
| `lucent_transparency.png` | The checkerboard tile behind color previews and the transparency bar of the [Colorpicker](Colorpickers#images) |

The repository's `assets/` folder also holds presentation art (`lucent_banner_bg.png`, `lucent_banner_nbg.png`, `lucent_bg.png`, `lucent_shadow.png`). The library doesn't use those, so they're not installed.

`Lucent.Assets` gives you access to the installed images:

```lua
Lucent.Assets.Path("lucent_logo.png")   --> "LucentLib/assets/lucent_logo.png" (the checkout's assets/ in dev mode)

-- as an icon source (a workspace file path is a valid source):
window:CreateTab({ Name = "About", Icon = Lucent.Assets.Path("lucent_logo.png"), IconTint = false })

local content, pending = Lucent.Assets.Get("lucent_logo.png") -- a content id for an ImageLabel
```

`Get` returns `nil, nil` without `getcustomasset`. `pending` only exists when the file has gone missing from the local files. It downloads the file again (yields) and returns the content id. In dev mode, a missing file is simply missing and not downloaded.

Without `getcustomasset`, the glow and shadow images aren't shown and the built-in logo falls back to a dot.

## Using icons in your own elements

`Lucent.Icons.new(parent, properties)` creates the same icon object the tabs use:

```lua
local icon = Lucent.Icons.new(someFrame, {
	Icon = "gem",                 -- any source
	Name = "Gem",                 -- fallback letter
	Size = 18,
	Color = Lucent.Theme.Get("Text"),
	Tint = true,
	Fallback = "letter",          -- "dot", or "none" for nothing while the icon is missing
	Position = UDim2.fromOffset(10, 6),
})

icon:Set("Prism/assets/prism_logo.png", "Prism", false) -- icon, fallback name, tint
icon:SetColor(Color3.new(1, 0.5, 0.5), "Smooth")
icon:SetTint(false)
icon:SetSize(24)           -- animates; icon:SetSize(24, false) snaps
print(icon:IsFallback())   --> true while a badge is showing
icon:Destroy()
```

| Property | Default | Description |
| -------- | ------- | ----------- |
| `Icon` | `nil` | Any icon source. |
| `Name` | `nil` | Used for the fallback letter (`"?"` if missing). |
| `Size` | `18` | Square size in pixels. |
| `Color` | theme `Text` | Tint color while tinting is on. |
| `Tint` | `true` | Whether to tint. |
| `Fallback` | `"letter"` | `"letter"` badge, `"dot"`, or `"none"` (nothing is created when the icon is missing). |
| `Position`, `AnchorPoint` | top-left | Placement of the icon frame. |

The object exposes `Root` (a `Frame` you can position or parent) and the methods `Set`, `SetColor`, `SetTransparency`, `SetName`, `SetTint`, `SetSize`, `IsFallback` and `Destroy`. `Lucent.Icons.Resolve(source)` returns the resolved spec (`Image`, `Pending`, `Quiet`, `RectOffset`, `RectSize`, `Tint`) if you only need the lookup. `Pending` is a function that **yields** while it downloads (for a Lucide icon it also returns the sprite rectangle as a second value), and `Quiet` is true for a source that should show nothing while it waits.
