# Inspirations

Lucent is its own project, with its own design and its own code. The work below inspired it, but Lucent is not a copy, fork, or port of any of it, and it isn't affiliated with or endorsed by the people and companies named here.

## Projects and ideas

- [Vape V4 for Roblox](https://7granddadpgn.github.io/) by @7granddad
- [Vape V4 for Minecraft](http://vape.gg/) by Manthe (Manthe Industries, LLC)
- [Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/liquid-glass) by [Apple Inc.](https://www.apple.com/), with design led by [Alan Dye](https://en.wikipedia.org/wiki/Alan_Dye)
- [Obsidian](https://github.com/deividcomsono/Obsidian) by [@deividcomsono](https://github.com/deividcomsono/) and [mstudio45](https://mstudio45.com/)
- [Cascade](https://cascadeui.github.io/Cascade/) by [@biggaboy212](https://github.com/biggaboy212)
- [Linoria](https://github.com/violin-suzutsuki/LinoriaLib/tree/main) by [@violin-suzutsuki](https://github.com/violin-suzutsuki/)
- The [Rule of Modularity](https://www.catb.org/~esr/writings/taoup/html/) from *The Art of Unix Programming* by Eric S. Raymond

## How Lucent follows the Rule of Modularity

The [Rule of Modularity](https://www.catb.org/~esr/writings/taoup/html/) says to build simple parts that connect through clean interfaces. In Lucent, that means:

- **One job per folder.** Window logic (`src/Core`), UI controls (`src/Elements`), visual and runtime helpers (`src/Systems`) and icon loading (`src/Assets`) are kept apart.
- **A small public interface.** Scripts create windows and tabs through `Lucent:CreateNavigation` and `window:CreateTab`, and never have to write the animation, blur or workspace installer code themselves.
- **Independent components.** `Toggle`, `Slider`, `Dropdown`, `Dialog`, `Notification` and the other elements are managed separately, which keeps Lucent from becoming one giant library script.

[Core Concepts](Core-Concepts) shows how the parts fit together, and [Contributing](Contributing#design-principles) lists the principles new code should follow.
