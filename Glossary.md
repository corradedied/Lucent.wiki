# Glossary

| Term | Meaning |
| ---- | ------- |
| **Navigation / core window** | The always-present main window returned by `CreateNavigation`. Lists the tabs and controls menu visibility. Class name: `Window`. |
| **Menu** | Everything Lucent draws: the core window, the open panels, the blur and the backdrop. |
| **Tab** | A core-window row plus its floating panel. |
| **Tab row / `TabButton`** | The clickable row in the core window. |
| **Panel / `TabPanel`** | The floating, draggable surface a tab opens. |
| **Sub-tab** | A page inside a panel, chosen from a strip under the panel header. |
| **Page** | The frame holding a sub-tab's elements. |
| **Strip** | The row of sub-tab buttons. |
| **Container** | The frame you parent elements into (`GetContainer()`). |
| **Element / component** | Anything you place inside a container: a label, a divider, your own button, etc. |
| **Open / closed** | Whether a tab's panel is logically shown. |
| **Folded / collapsed (panel)** | A panel whose body is folded into its header. |
| **Collapsed (window)** | The core window's tab list folded into its header. |
| **Compact** | Icons-only layout of the core window. |
| **Glass** | The layered translucent look (fill, sheen, rim) used on panes. |
| **Acrylic** | The panel surface plus the blurred backdrop. |
| **Sheen / rim / specular** | Light-effect layers: top-lit gradient, fading border, bright top line. |
| **Chip** | A small inset badge, for example a keybind label. |
| **Accent** | The highlight color (`Theme` key `Accent`). |
| **Backdrop** | The dark tint laid over the game while the menu is open. |
| **Janitor** | Internal helper that collects connections, instances, threads and callbacks and cleans them up together. |
| **Quality** | `Lucent:SetQuality("High")` or `("Low")`: Low disables the expensive effects. See [Performance and Quality](Performance-and-Quality#how-much-does-it-save) for what it saves. |
| **Signal** | Lucent's event class (`Connect`, `Once`, `Disconnect`). |
| **Snap** | Apply a change instantly (the `animate = false` behavior). |
| **Preset** | A named `TweenInfo` in `Lucent.Animation.Presets`. |
| **Icon source** | Anything accepted by an `Icon` option (see [Icons and Assets](Icons-and-Assets)). |
| **Lettered badge** | The fallback icon: the first letter of the name in a rounded outline. |
| **Executor** | The environment that runs the script, providing functions such as `gethui` and `getcustomasset`. |
| **Workspace** | The executor's file folder used by `readfile`, `writefile` and `getcustomasset`. |
| **LucentLib** | The workspace folder Lucent installs itself into: modules, bundled images and the cache. |
| **Cache folder** | `LucentLib/cache`: where images downloaded from `https://` icon URLs are kept. |
| **Manifest** | `manifest.json`: the list of files the installer downloads, with their sizes. |
| **Dev mode** | `shared.LucentDev`: load the local Lucent files with `readfile` instead of installing. |
