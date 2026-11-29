# Roadmap

> [!WARNING]
> Everything on this page is **planned and not implemented**, unless it is listed as available. It is here so you know what is coming and what the current API is leaving room for. The live board is on [Trello](https://trello.com/b/gkyggKTa/lucent-glassmorphic-ui-library).

## Vision

A modern acrylic / glass Roblox UI library, inspired by the vertical tab navigation of tools like Vape V4 but unrelated to it. Maximum flexibility: developers decide which elements to use, which tabs to create and which icon each tab uses. For performance and maintenance, **each element lives in its own class file**.

## Components

| Component | Status |
| --------- | ------ |
| Core navigation window, tabs, panels, sub-tabs | Available (0.3.0) |
| Labels | Available in unreleased work |
| Buttons | Planned |
| Toggles | Planned |
| Inputs (text) | Planned |
| Sliders | Planned |
| Dropdowns | Planned |
| Color pickers | Planned |
| Keybinds | Planned |
| Dividers | Planned |
| Notifications | Planned: errors, module feedback, and enable/disable notices |
| Dialogs | Planned |
| Overlays | Planned |
| Settings | Planned |

## Core window features still to come

- **Settings page.** A settings icon in the core window will open a page that covers the window contents, with items such as text size, an interface **color slider** (a spectrum) with a small **rainbow** toggle next to its label, and the menu keybind. A button to **auto-sort** the panels is planned too: panels line up horizontally in **creation order** using each tab's internal `Order` number, treating the core window as a no-go area.
- **Overlays.** An overlays icon at the bottom right of the core window will open a window above it (about a quarter of the core window) with toggles for overlays such as an arraylist or session info. Each overlay opens a **draggable bar** with its content below, and overlays stay visible **even when the menu is closed**.

## What is already prepared

- `Tab.Order` records creation order for the future auto-sort.
- The animation system, glass surfaces and theme keys were built to be shared by every upcoming component.
- `Glass`, `Theme`, `Animation` and `Icons` are public so custom elements look native today ([Building Custom Elements](Building-Custom-Elements)).

## Have an idea?

Open an issue or a pull request. Guidelines are on [Contributing](Contributing).
