# Icons and Assets

Anywhere Lucent asks for an `Icon` (tab icons, sub-tab icons, the window `Logo`) you can pass many kinds of sources. This page lists them all, explains how they are resolved, and covers Lucent's bundled images and the cache.

## Accepted icon sources

| Source | Example |
| ------ | ------- |
| Asset id (number) | `6031094678` |
| Asset id (numeric string) | `"6031094678"` |
| Content string | `"rbxassetid://6031094678"`, `"rbxasset://..."`, `"rbxthumb://..."`, `"rbxgameasset://..."` |
| Roblox asset URL | `"https://www.roblox.com/asset/?id=6031094678"` |
| `getcustomasset(...)` result | `getcustomasset("Prism/assets/prism_logo.png")` |
| Workspace file path | `"Lucent/assets/lucent_logo.png"` |
| HTTPS URL | `"https://raw.githubusercontent.com/.../icon.png"` (downloaded once, then cached) |
| Registered name | `"gem"` after `Lucent.Icons.Register("gem", ...)` |
| Sprite sheet / options table | `{ Image = ..., RectOffset = Vector2, RectSize = Vector2, Tint = false }` |
| Built-in logo | `Lucent.Icons.Logo` (the string `"lucent:logo"`) |
| `nil` or unusable | shows a lettered badge |

```lua
window:CreateTab({ Name = "Combat", Icon = 6031094678 })
window:CreateTab({ Name = "Visuals", Icon = "Prism/assets/prism_eye.png", IconTint = false })
window:CreateTab({ Name = "Misc" }) -- lettered badge: "M"
```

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
   2. `"lucent:logo"` (any case): the built-in logo from the bundled assets.
   3. Starts with `rbxassetid://`, `rbxasset://`, `rbxthumb://` or `rbxgameasset://`: used as given.
   4. Starts with `http://` or `https://`: a `roblox.com/asset` link is used as given; any other URL is downloaded into the cache and loaded with `getcustomasset`.
   5. A **registered name** (case-insensitive): resolved again using whatever it was registered as.
   6. Otherwise: a **workspace file path**, loaded with `getcustomasset` if the file exists.
4. Anything else is unusable and shows the lettered badge.

> [!IMPORTANT]
> A registered name is checked **before** a file path. If you register a name that is also a real file path, the registration takes priority.

## Registering names

```lua
local Icons = Lucent.Icons

Icons.Register("gem", Icons.Logo)                      -- any source works
Icons.Register("Palette", "rbxassetid://10734910430")

window:CreateTab({ Name = "Theme", Icon = "palette" }) -- names are case-insensitive

Icons.Has("gem")        --> true
Icons.Unregister("gem")
```

- Names are stored lowercase, so `"Palette"` and `"palette"` are the same name.
- A registration can point at another registered name. Chains are followed a few levels deep and then give up (a loop ends safely as an unusable icon).
- A name made only of digits cannot be registered, because digits are always read as asset ids.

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
- **URL and bundled images** need a download first. A badge is shown right away and swapped for the image when it arrives. If the download fails, the badge stays.
- The **window logo** and the **chevron arrow** use a small dot as their fallback instead of a letter.

> [!IMPORTANT]
> Use an **Image** asset id. A **Decal** id will not load; it shows the badge.

## Naming your own icon files

> [!IMPORTANT]
> Give your own image files **unique, prefixed names** (for example `prism_logo.png`, not `logo.png`). Lucent's bundled images were renamed with a `lucent_` prefix in 0.3.0 so they cannot collide with other scripts' files, and the same rule protects yours. Generic names can end up showing another script's image.

## URL icons and the cache

An `https://` icon is downloaded **once**:

- Saved as `<CacheFolder>/<hash>.<ext>`, where the hash is derived from the full URL and the extension from the URL path (`png` if it cannot tell).
- The download must return an actual image. Responses that start with `404` or with `<` (an HTML page) are rejected.
- It then loads with `getcustomasset`.
- On later runs the cached file is used immediately.

Requires `getcustomasset`, `writefile` and an HTTP method (`HttpGet`, or `request` / `http_request` as a backup). Missing any of them gives the lettered badge. The cache location is the `CacheFolder` loader option (default `Lucent/cache`); see [Loading Lucent](Loading-Lucent).

> [!WARNING]
> Cached files are **not refreshed**. If the image behind a URL changes, delete the cached file (or the cache folder) to download it again.

## Bundled images

Lucent's own images are in the repository's `assets/` folder:

| File | Used for |
| ---- | -------- |
| `lucent_logo.png` | The built-in logo (`Lucent.Icons.Logo`) |
| `lucent_glow.png` | Soft glows and drop shadows (a blurred rounded rectangle that is 9-sliced and tinted) |
| `lucent_banner_bg.png`, `lucent_banner_nbg.png`, `lucent_bg.png` | Repository banner and presentation art |
| `lucent_shadow.png` | Shadow art kept in the assets folder (the library's drop shadows are drawn from `lucent_glow.png`) |

Resolution order for these files is described under [Where images come from](Loading-Lucent#where-images-come-from). Without `getcustomasset`, the glow and shadow images are not shown and the built-in logo falls back to a dot, while everything else keeps working.

## Using icons in your own elements

`Lucent.Icons.new(parent, properties)` creates the same icon object the tabs use:

```lua
local icon = Lucent.Icons.new(someFrame, {
	Icon = "gem",                 -- any source
	Name = "Gem",                 -- fallback letter
	Size = 18,
	Color = Lucent.Theme.Get("Text"),
	Tint = true,
	Fallback = "letter",          -- or "dot"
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
| `Fallback` | `"letter"` | `"letter"` badge or `"dot"`. |
| `Position`, `AnchorPoint` | top-left | Placement of the icon frame. |

The object exposes `Root` (a `Frame` you can position or parent) and the methods `Set`, `SetColor`, `SetName`, `SetTint`, `SetSize`, `IsFallback` and `Destroy`. `Lucent.Icons.Resolve(source)` returns the resolved spec (`Image`, `Pending`, `RectOffset`, `RectSize`, `Tint`) if you only need the lookup; `Pending` is a function that **yields** while it downloads.
