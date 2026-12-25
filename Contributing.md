# Contributing

Thank you for considering a contribution to Lucent. This page combines the repository's guidelines with the conventions the codebase follows.

## Guidelines

- Keep modules **independent and focused**.
- Follow the existing **naming conventions**.
- Avoid unnecessary dependencies.
- **Preserve existing public functionality.**
- **Test your changes** before submitting them.

## Pull requests

Please include:

- A clear description of the change.
- The reason for the change.
- Relevant screenshots or demonstrations for visual changes.
- Any testing performed.

Keep each pull request focused on **one feature or fix** whenever possible.

## Design principles

| Principle | Meaning |
| --------- | ------- |
| **Modularity** | Each system has a clear responsibility. See [how Lucent follows the Rule of Modularity](Inspirations#how-lucent-follows-the-rule-of-modularity). |
| **Consistency** | Components share styling, animation and behavior conventions. |
| **Maintainability** | No needless duplication or tightly coupled components. |
| **Extensibility** | Adding components and systems is straightforward. |
| **Performance** | Avoid unnecessary connections, instances and repeated calculations. |

## Project structure

| Path | Responsibility |
| ---- | -------------- |
| `src/init.lua` | Entry point and module loader |
| `src/Core` | Window, tabs, panels, sub-tabs, chevron |
| `src/Elements` | Components (`Label`, `Divider`, `Toggle`, `Slider`, `Dropdowns`, etc.) |
| `src/Systems/Effects` | Native effects: blur, particles and inset shadows. Elements use these and never create `UIBlur`, `ParticleEmitter2D` or `UIShadow` themselves |
| `src/Systems` | Animation, acrylic, glass, shadow, theme, signals, cleanup, dragging, cursor, config, services, container |
| `src/Assets` | Icon resolution, executor file helpers, textures |
| `assets` | Bundled images |
| `Example.lua` | Runnable example of the current API |
| `Lucent.d.luau` | Luau LSP type definitions |
| `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `docs/` | Documentation |

## Code conventions

These are visible throughout the source:

- **Tabs** for indentation; **[PascalCase](https://pascal-case.com/#definition)** for modules, classes, methods and public fields.
- Each file starts with a short comment explaining its job, then `local import = ...`, and returns its table or class.
- Classes use `Class.new(...)` with a metatable (`Class.__index = Class`).
- **`import`, not `require`.** Shared systems are loaded with `import("Systems/Theme")`. Never create circular imports.
- Cleanup goes through a **Janitor** (`Janitor.new()`, `:Add(...)`, `:Cleanup()`), and events use the internal **Signal** class instead of `BindableEvent`.
- Visual changes use `Animation.To` / `Animation.Snap` (never assign a property a tween may be using) and accept an **`animate`** argument where it makes sense.
- Colors, fonts and sizes come from **`Theme`**, and components listen to `Theme.Changed` so they update automatically.
- Protect against use after destruction (`_destroyed` flags and tokens that cancel stale animations).
- Executor-only functions are checked with `typeof(fn) == "function"` and given a fallback.

## Adding a new element

`Label` is the reference. A new element normally touches these places:

1. **`src/Elements/<Name>.lua`**: the class. Signature `<Name>.new(parent, ...)`, parented to a container passed in. Use a Janitor, read from `Theme`, animate with `Animation`, release itself when its instance is destroyed.
2. **`src/init.lua`**: import the module and expose it on the library table (for example `Label = Label`).
3. **`src/Core/Tab.lua` and `src/Core/SubTab.lua`**: add `Create<Name>` helpers that forward to `<Name>.new(self:GetContainer(), ...)`.
4. **`Lucent.d.luau`**: add the types (`Lucent<Name>`, `Lucent<Name>Class`) and the new helper signatures.
5. **`Example.lua`**: a tab or section that demonstrates every method.
6. **`CHANGELOG.md`**: an entry in the changelog.
7. **`README.md`** (and this wiki): usage and edge cases.

> [!IMPORTANT]
> Remember that **new files must be committed too**, and that `manifest.json` has to list them: it's regenerated whenever Lucent loads with `shared.LucentDev` on, so run your example once before committing. A file that is not in the manifest is never downloaded by users, so the library breaks for them even though it works for you.

## Running the example

```lua
loadstring(readfile("lucent/Example.lua"))()
```

`Example.lua` sets `shared.LucentDev` and loads your files when `lucent/src/init.lua` exists, and loads like a user (installing from GitHub) otherwise.

## Developing the loader

- Set `shared.LucentDev` **before** the `loadstring` call to load your files instead of an installed copy. It also regenerates `manifest.json` (see [Loading Lucent](Loading-Lucent#developing-lucent)).
- **Raise `VERSION` in `src/init.lua`** when users should get your changes. Installed copies are only replaced when it changes.
- Measure what `SetQuality("Low")` saves on your computer: `loadstring(readfile("lucent/tools/QualityBenchmark.lua"))()` builds a 400-element window, alternates High and Low and prints the FPS, frame, GPU and CPU time. See [Performance and Quality](Performance-and-Quality#how-much-does-it-save).
- Watch the loading panel without GitHub: `loadstring(readfile("lucent/tools/PreviewLoading.lua"))()` runs the real installer against your files into a throwaway folder.
- Everything the loading panel needs must be importable before the panel exists. The manifest generator marks those files `"boot"` automatically by following the panel's `import(...)` calls, so a new module the panel imports is downloaded first.

## License

Contributions are released under the repository's **MIT License**.
