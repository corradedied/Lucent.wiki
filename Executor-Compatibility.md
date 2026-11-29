# Executor Compatibility

Lucent targets **supported Roblox executor environments**. It relies on some executor-only functions and degrades gracefully when they are missing. This page lists what it uses, in what order, and what happens without each function.

> [!NOTE]
> Availability varies between executors. Lucent uses fallbacks wherever it can instead of assuming every executor offers the same functions.

## Where the interface is parented

The `ScreenGui` is placed in the safest spot the executor offers, tried in this order:

1. `gethui()`
2. `protect_gui` / `protectgui` (whichever exists) followed by `CoreGui`
3. `CoreGui`
4. The local player's `PlayerGui`

The GUI is created with a random 12-letter name, `ResetOnSpawn = false`, `IgnoreGuiInset = true`, the highest possible `DisplayOrder`, and no screen insets, so it covers the whole screen on top of everything.

> [!WARNING]
> This is as close to protection as an executor allows, but it is not complete protection. The blur effect also lives in `Lighting`, which the game can see.

Roblox services are fetched through `cloneref` when available (and used directly otherwise).

## Functions Lucent uses

| Function | Used for | If missing |
| -------- | -------- | ---------- |
| `loadstring` | Loading Lucent and its modules | Nothing works |
| `game:HttpGet` | Downloading modules from GitHub | Load from a local folder with `LocalPath` |
| `readfile` | Reading modules in `LocalPath` mode | Local loading is impossible; use GitHub |
| `getgenv` | Registering `getgenv().Lucent` and reading `LucentConfig` | `_G` is used instead |
| `gethui`, `protect_gui`, `protectgui` | Safe GUI parenting | Falls back as described above |
| `cloneref` | Wrapping services | Services are used directly |
| `isfile` | Checking whether a workspace file exists | Local files are treated as missing |
| `getcustomasset` | Showing local, cached and downloaded images | See below |
| `writefile`, `makefolder`, `isfolder` | Saving downloaded images into the cache | Downloads are skipped |
| `request` / `http_request` | Backup HTTP method for image downloads | Only `HttpGet` is tried |

## What is affected without `getcustomasset`

| Feature | Result |
| ------- | ------ |
| Icons from files, URLs or the cache | Lettered badge |
| Built-in Lucent logo | Window logo shows a dot instead |
| Drop shadows and glows (`lucent_glow.png`) | Not displayed |
| Icons from asset ids (`rbxassetid://`, numbers) | Work normally |
| Chevron arrows | Work normally (asset id) |
| Everything else (blur, glass layers, tabs, animation) | Works normally |

## What is affected without `writefile`

- HTTPS icon URLs show the badge (they need to be saved first).
- Bundled images are not downloaded; use `LocalPath` (or `AssetsPath`) so they can be read straight from your workspace.

## Downloading images

Lucent first tries `game:HttpGet`. If the result is empty or looks wrong (it starts with `404` or `<`), it tries `request` / `http_request` and accepts only a `200` response with a valid-looking body. Then it creates the cache folders as needed and writes the file.

## Workspace paths

- Use **forward slashes**. Backslashes are converted automatically.
- Paths are relative to the executor workspace.
- Case sensitivity follows the operating system, so keep your folder capitalization consistent.

## Environment checklist

- [ ] `loadstring` and either `HttpGet` or `readfile` are available.
- [ ] `gethui` exists (recommended).
- [ ] `getcustomasset` + `writefile` exist if you want file/URL icons and the shadows and glows.
- [ ] Your executor allows HTTP requests to `raw.githubusercontent.com` (or you run from a local folder).
