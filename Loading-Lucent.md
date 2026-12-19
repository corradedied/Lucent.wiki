# Loading Lucent

Lucent installs itself. The first time it loads, it downloads its modules and images into your executor workspace and shows a loading panel while it does. Every later load reads those local files, so the roughly 30 HTTP requests (and the compile of a script fetched over the network) are gone from every run after the first.

There is nothing to configure. This is the whole setup:

```lua
local Lucent = loadstring(game:HttpGet("https://raw.githubusercontent.com/corradedied/Lucent/main/src/init.lua"), "=Lucent")()
```

## What happens on each run

| Situation | What Lucent does | HTTP requests |
| --------- | ---------------- | ------------- |
| **First run** (no `LucentLib` folder) | Downloads every file with a loading panel on screen, then loads from disk. | `init.lua`, the installer, `manifest.json`, then each file (about 33 requests, around 175 KB) |
| **Later runs** | Checks the installed files and loads from disk. No panel. | Only `init.lua` (none if you [read the installed files yourself](#loading-with-no-network-at-all)) |
| **A new version** | Downloads the files again with a panel that says *Updating*, removes files the new version no longer has. | Same as a first run |
| **An incomplete install** (a file was deleted, a download was interrupted) | Treated like a first run. | Same as a first run |
| **[`shared.LucentDev`](#developing-lucent) is on** | Reads your local Lucent files. Nothing is downloaded or installed. | None |

The installed files counts as current when the version stored in `LucentLib/manifest.json` equals `Lucent.Version` **and** every file listed in it still exists. Checking that costs one `isfile` call per installed file.

## The loading panel

While Lucent installs, a glass panel appears at the **top-middle of the screen**. It uses the same acrylic surface, theme colors, logo and glow as every Lucent window, and displays:

- **The percentage** of the download that is finished (weighted by file size, so the larger files count for more) and a progress bar that fills with it.
- **A status line**: *First-time setup* or *Updating to 0.6.0*, and how many files are done (for example `12/29`).
- **The file being downloaded** right now, at the bottom left.
- **The estimated time left**, at the bottom right. It appears after a few files have arrived, from the average speed so far.

The panel cannot show anything until the files it's made of exist, so those (the *boot* files: the theme, the acrylic surface, the animation system, the logo and glow images and the panel itself) are downloaded first. On a normal connection, that takes a moment and the panel then appears part-way through.

When the last file arrives, the panel shows **Ready**, counts up to 100% and fades out by itself while your script carries on.

If a file cannot be downloaded (three attempts), the panel turns red, shows **Setup failed** and the reason, and removes itself after a few seconds. Lucent then raises the same message as an error. Nothing is marked as installed in that case, so the next run tries again from the start.

> [!NOTE]
> Every downloaded file is checked before it's kept: it has to match the SHA-256 listed for it in `manifest.json`, a `.lua` file has to compile and a `.png` has to be have a correct image binary. An error page, a half-finished or a swapped download is retried instead of being installed.
>
> On every later load, Lucent checks the installed files against the manifest before running any of them: each one has to exist and have the listed size, and, on executors with a native `crypt.hash`, the listed SHA-256 too. A file that doesn't match makes the installer run again and replace it. (The manifest and `init.lua` come from the same repository, so this prevents damaged, cut-off and mixed-up files. To also prevent changes to the repository itself, load `init.lua` from a commit URL instead of `main`.)

Modules are loaded when they're first needed: the Dropdown, Slider, Input, Image, KeyPicker, Colorpicker, Dependency Box elements, and Dialogs are only compiled by the first call that uses them, so a script that only has toggles and buttons starts faster. The search jump effect (`Spotlight`) is loaded the first time a result is used. The glass, panel and blur modules are always loaded because every window needs them. On low-end devices [`SetQuality("Low")`](Performance-and-Quality) makes them draw less.

## Where the files go

```text
<executor workspace>/
└── LucentLib/
    ├── manifest.json     what was installed - written last, so its presence means the install finished
    ├── src/              init.lua and every module (Core/, Systems/, Assets/, Elements/)
    ├── assets/           lucent_logo.png, lucent_glow.png, lucent_transparency.png
    └── cache/            images downloaded from https:// icon URLs - only created when needed
```

## Loading with no network at all

The one-liner still fetches `init.lua` each time (a single small request) because that's how Lucent identifies which version is current. To skip even that, read the installed files and fall back to GitHub only when it's missing:

```lua
local Lucent = loadstring(
	isfile("LucentLib/src/init.lua") and readfile("LucentLib/src/init.lua")
		or game:HttpGet("https://raw.githubusercontent.com/corradedied/Lucent/main/src/init.lua"),
	"=Lucent"
)()
```

> [!IMPORTANT]
> This copy **never updates by itself**, because the `init.lua` it runs is the installed one. Delete the `LucentLib` folder to install the latest version on the next run.

## Updating and reinstalling

- **Updating** happens by itself with the one-liner: when the `init.lua` fetched from GitHub has a different version than the installed files, Lucent installs the new files.
- **Reinstalling** (a clean slate, or you suspect a broken file): delete the `LucentLib` folder. The next run is a first run.
- **Cached icon downloads** get saved in `LucentLib/cache` and don't get removed on updates. They're never refreshed on their own - see [Icons and Assets](Icons-and-Assets#url-icons-and-the-cache).

## Developing Lucent

If you are working on Lucent itself, you don't want to load installed copy. You want your edits to be used. Set `shared.LucentDev` **before** the `loadstring` call:

```lua
shared.LucentDev = true            -- the "Lucent" folder of the workspace contains all the Lucent library files
-- or point it at another folder that has Lucent's files:
shared.LucentDev = "projects/lucent"

local Lucent = loadstring(readfile("lucent/src/init.lua"), "=Lucent")()
```

With it on:

- Modules and images are read from the local files with `readfile`. Nothing is downloaded, nothing is installed, and there is no loading panel.
- `LucentLib` isn't touched.
- `manifest.json` in the files is regenerated on every load (requres needs `listfiles`. The file is only rewritten when something changed). Commit it together with your changes: **a file that isn't listed in the manifest is never downloaded by users.** `tools/Manifest.lua` is the generator, and you can run it manually: `loadstring(readfile("lucent/tools/Manifest.lua"))("lucent")`.
- The bundled images are read from the local files `assets/` folder and a missing file is simply missing. Nothing of the library is downloaded. (`https://` icons that your own script asks for are still downloaded and cached in `LucentLib/cache`.)

A few more rules for contributors:

- **Bump `VERSION` in `src/init.lua`** whenever users should receive your changes. Installed files are only replaced when the version changes, and `manifest.json` has to be set to that same version.
- **`tools/QualityBenchmark.lua`** measures [`SetQuality("Low")`](Performance-and-Quality#how-much-does-it-save) saves on your computer: `loadstring(readfile("lucent/tools/QualityBenchmark.lua"))()`.
- **`tools/PreviewLoading.lua`** runs the real installer against your local files, into a throwaway/temporary folder and with every download slowed down, so you can watch the loading panel without GitHub: `loadstring(readfile("lucent/tools/PreviewLoading.lua"))()`. The optional arguments are is the folder and the seconds each download takes.
- Leave `shared.LucentDev` **unset** (`nil`) in anything you hand to other people. It's a developer toggle, not a setting.

## Executors without file functions

Installing needs `readfile`, `isfile`, `writefile`, `makefolder`, and `isfolder`. Without them, Lucent prints a warning and falls back to downloading from GitHub on every load, nothing is saved, and the bundled images are unavailable (the logo shows as a dot, and shadows and glows are not drawn). See [Executor Compatibility](Executor-Compatibility).

## Re-executing your script

Loading Lucent always checks `getgenv().Lucent` first. If a previous instance exists, Lucent calls its `Destroy()` before doing anything else, so running your script twice does not stack two windows.

The library registers itself as `getgenv().Lucent` (or `_G.Lucent` when `getgenv` is unavailable). `Lucent:Destroy()` clears that entry.

## What loading does and does not do

- **Does:** install or update the files when needed (with the loading panel), compile the modules, register `getgenv().Lucent`, return the library table.
- **Does not:** create any window, blur or cursor change. That only happens when you call `Lucent:CreateNavigation`. (The loading panel is the only thing that can appear during a load, and only while installing.)

## Errors you may see while loading

| Message | Usual cause |
| ------- | ----------- |
| `Lucent: could not download manifest.json from ...` | No internet access in the executor, the URL is blocked, or the repository hasn't been updated yet. |
| `Lucent: manifest.json is for version X but this loader is Y` | GitHub is still set to load an older or newer copy of one of the two files (a push in progress, or a cached response). Try again in a minute. |
| `Lucent: <file> no response` | The file couldn't be downloaded in three attempts. It's usually a network problem or the file is missing from the repository. |
| `Lucent: <file> not valid Luau: ...` or `not a PNG image` | The download was an error page or was cut short. Try again. |
| `Lucent: <file> could not be saved: ...` | The workspace is read-only or full. |
| `Lucent: failed to compile <module>: ...` | An installed file is damaged. Delete the `LucentLib` folder. |
| `Lucent: shared.LucentDev is on but <folder>/src/init.lua does not exist` | Dev mode is on but the Lucent files are not at that folder of the workspace. Check the folder name or set `shared.LucentDev = nil`. |
