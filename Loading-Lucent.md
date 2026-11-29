# Loading Lucent

Lucent is a folder of small Luau files. The entry file, `src/init.lua`, downloads or reads the others on demand. This page explains every way to load it and every loader setting.

## The three ways to load

### 1. From GitHub (default)

```lua
local Lucent = loadstring(game:HttpGet("https://raw.githubusercontent.com/corradedied/Lucent/main/src/init.lua"), "=Lucent")()
```

Every module is fetched from `https://raw.githubusercontent.com/corradedied/Lucent/main/src/`. Images are downloaded on first use into a cache folder in your executor workspace (needs `getcustomasset` and `writefile`).

### 2. From a local folder

Copy the repository into your executor workspace so you have `Lucent/src/init.lua`, then:

```lua
local Lucent = loadstring(readfile("Lucent/src/init.lua"), "=Lucent")({
	LocalPath = "Lucent/src", -- the folder that contains init.lua and Core/, Systems/, ...
})
```

### 3. Local first, GitHub as a fallback

This is the pattern `Example.lua` uses:

```lua
local isLocal = isfile("Lucent/src/init.lua")

local loader, loadError = loadstring(
	isLocal and readfile("Lucent/src/init.lua")
		or game:HttpGet("https://raw.githubusercontent.com/corradedied/Lucent/main/src/init.lua"),
	"=Lucent"
)
assert(loader, loadError) -- loadstring returns nil plus a message when the source does not compile

local Lucent = loader(isLocal and { LocalPath = "Lucent/src" } or nil)
```

> [!TIP]
> The second argument of `loadstring`, `"=Lucent"`, sets the chunk name. Lucent also names every module it loads (`=Lucent/Core/Window`, and so on), so errors show exactly which file they came from.

## Loader options

Where Lucent loads its own files from is decided **while the library loads, before any window exists**. That is why these settings are passed to the **loadstring call**, not to `CreateNavigation`. Every key is optional.

| Key           | Type   | Default                                         | Meaning |
| ------------- | ------ | ----------------------------------------------- | ------- |
| `LocalPath`   | string | `nil`                                           | Executor workspace folder that holds the modules (for example `"Lucent/src"`). When set, modules are read with `readfile` and nothing is downloaded. |
| `BaseUrl`     | string | `https://raw.githubusercontent.com/corradedied/Lucent/main/src/` | Raw URL the modules are downloaded from. **Must end with a slash.** Ignored when `LocalPath` is set. |
| `AssetsPath`  | string | derived from `LocalPath`                        | Workspace folder holding the repository's `assets/` images. |
| `AssetsUrl`   | string | derived from `BaseUrl`, else the GitHub `assets/` URL | Raw URL the bundled images are downloaded from. |
| `CacheFolder` | string | `"Lucent/cache"`                                | Workspace folder for downloaded icons and downloaded bundled images. |

### How `AssetsPath` and `AssetsUrl` are derived

- **`AssetsPath`**: take `LocalPath`, remove a trailing `src`, and append `assets`. So `"Lucent/src"` becomes `"Lucent/assets"`. If your `LocalPath` does **not** end in `src` (for example `"MyFolder/lib"`), the result is `"MyFolder/lib/assets"`, so pass `AssetsPath` yourself.
- **`AssetsUrl`**: if `BaseUrl` ends in `src/`, that part is swapped for `assets/`. Otherwise the default GitHub assets URL is used.

> [!IMPORTANT]
> `BaseUrl` is joined to module paths with plain concatenation, so a missing trailing slash produces broken URLs such as `.../srcSystems/Config.lua`.

### Passing a table versus `LucentConfig`

If you pass no table, Lucent falls back to `getgenv().LucentConfig` for these loader keys. If you pass a table, `LucentConfig` is **not** read at all (the two are never merged).

> [!WARNING]
> Window options such as `Title`, `Theme` or `ToggleKey` placed in `LucentConfig` (or in the loadstring table) are **no longer used** as of 0.3.0. Lucent prints a warning pointing you to `Lucent:CreateNavigation`. See the [Migration Guide](Migration-Guide).

## Where images come from

Lucent's own images (`lucent_logo.png`, `lucent_glow.png`, and so on) are resolved in this order:

1. `AssetsPath/<file>` in your workspace, if it exists.
2. `CacheFolder/<file>`, if it was downloaded earlier.
3. Downloaded from `AssetsUrl` into `CacheFolder/<file>`, then loaded with `getcustomasset`.

Step 3 yields in a background thread, so on a first run glows, shadows and the logo can appear a moment after the menu does.

> [!IMPORTANT]
> **Cached files are reused and never refreshed automatically.** If a bundled image changes upstream (or you want a clean slate), delete the files in your cache folder (default `Lucent/cache`).

## Re-executing your script

Loading Lucent always checks `getgenv().Lucent` first. If a previous instance exists, Lucent calls its `Destroy()` before doing anything else, so running your script twice does not stack two windows.

The library registers itself as `getgenv().Lucent` (or `_G.Lucent` when `getgenv` is unavailable). `Lucent:Destroy()` clears that entry.

## What loading does and does not do

- **Does:** fetch/compile modules, register `getgenv().Lucent`, return the library table.
- **Does not:** create any `ScreenGui`, window, blur or cursor change. That only happens when you call `Lucent:CreateNavigation`.

## Folder layout when running locally

```text
<executor workspace>/
└── Lucent/
    ├── src/
    │   ├── init.lua
    │   ├── Assets/    Files.lua, Icons.lua, Textures.lua
    │   ├── Core/      Window.lua, Tab.lua, TabButton.lua, TabPanel.lua, SubTab.lua, Chevron.lua
    │   ├── Elements/  Label.lua
    │   └── Systems/   Acrylic, Animation, Blur, Config, Container, Cursor, Draggable,
    │                  Glass, Janitor, Services, Shadow, Signal, Theme
    ├── assets/        lucent_logo.png, lucent_glow.png, ...
    └── cache/         created automatically for downloaded images
```

> [!TIP]
> Pick one capitalization for the folder (`Lucent` or `lucent`) and use it everywhere. Windows executors ignore case; others do not.

## Errors you may see while loading

| Message | Usual cause |
| ------- | ----------- |
| `Lucent: failed to compile <module>: ...` | The fetched text is not valid Luau, often a `404: Not Found` page from a wrong `BaseUrl`, or a half-updated local copy. |
| `readfile` error with a path | `LocalPath` is wrong or the file is missing from your workspace. |
| `HttpGet` failure | No internet access in the executor, or the URL is blocked. Use a local copy. |
