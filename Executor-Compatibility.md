# Executor Compatibility

Lucent targets **supported Roblox executor environments**. It relies on some executor-only functions and falls back when they are missing. This page lists what it uses, in what order, and what happens without each function.

> [!NOTE]
> Lucent is developed on **[Potassium](https://www.potassium.pro/)** so availability varies between executors. Lucent uses fallbacks wherever it can instead of assuming every executor offers the same functions.

## Where the interface is parented

The `ScreenGui` is placed in the safest spot the executor offers, tried in this order:

1. `gethui()`
2. `protect_gui` / `protectgui` (whichever exists) followed by `CoreGui`
3. `CoreGui`
4. The local player's `PlayerGui`

The GUI is created with a random 12-letter name, `ResetOnSpawn = false`, `IgnoreGuiInset = true`, the highest possible `DisplayOrder`, and no screen insets, so it covers the whole screen on top of everything.

> [!WARNING]
> This is as close to protection as an executor allows, but it is not complete protection. The blur effect is in `Lighting`, which the game can see.

Roblox services are fetched through `cloneref` when available (and used directly otherwise).

## Functions Lucent uses

| Function | Used for | If missing |
| -------- | -------- | ---------- |
| `loadstring` | Loading Lucent and its modules | Nothing works |
| `game:HttpGet` | Downloading the files (first run and updates), and `init.lua` on every run | Nothing can be installed |
| `readfile`, `isfile` | Loading the installed modules, and checking the install is complete | Modules are downloaded on every load (see below) |
| `writefile`, `makefolder`, `isfolder` | Installing the files, and saving downloaded icons into the cache | Modules are downloaded on every load; URL icons are skipped |
| `delfile` | Removing files an older version left behind | Old files stay (harmless) |
| `listfiles` | Regenerating `manifest.json` in `shared.LucentDev` mode | The manifest is not regenerated |
| `getgenv` | Registering `getgenv().Lucent` | `_G` is used instead |
| `gethui`, `protect_gui`, `protectgui` | Safe GUI parenting | Falls back as described above |
| `cloneref` | Wrapping services | Services are used directly |
| `getcustomasset` | Showing local, cached and downloaded images | See below |
| `request` / `http_request` | Backup HTTP method for the installer and image downloads | Only `HttpGet` is tried |

## What is affected without `getcustomasset`

| Feature | Result |
| ------- | ------ |
| Icons from files, URLs or the cache | Lettered badge |
| Built-in Lucent logo | Window logo shows a dot instead |
| Drop shadows and glows (`lucent_glow.png`) | Not displayed |
| Icons from asset ids (`rbxassetid://`, numbers) | Work normally |
| Chevron arrows | Work normally (asset id) |
| Everything else (blur, glass layers, tabs, animation) | Works normally |

## What is affected without file functions

Lucent installs itself with `readfile`, `isfile`, `writefile`, `makefolder` and `isfolder`. Without them, it prints a warning and every module is downloaded from GitHub on **every** load, nothing is saved, with no loading panel. The bundled images aren't available (the logo shows a dot, and shadows and glows are not created), and HTTPS icon URLs show the badge because they cannot be saved. See [Loading Lucent](Loading-Lucent#executors-without-file-functions).

## Downloading

The installer and the icon cache first try `game:HttpGet`. If the result is empty or looks wrong (it starts with `404` or `<`), they try `request` / `http_request` and accept only a `200` response with a valid body. The installer also checks what it got (a `.lua` file has to compile and a `.png` has to be an image) and retries each file up to three times.

## Workspace paths

- Use **forward slashes**. Backslashes are converted automatically.
- Paths are relative to the executor workspace.
- Case sensitivity follows the operating system, so keep your folder capitalization consistent.

## Environment checklist

- [ ] `loadstring` and `HttpGet` are available.
- [ ] `gethui` exists (recommended).
- [ ] `readfile`, `writefile`, `isfile`, `makefolder` and `isfolder` exist, so Lucent can install itself and load locally.
- [ ] `getcustomasset` exists if you want the logo, shadows, glows and file/URL icons.
- [ ] Your executor supports HTTP requests.
