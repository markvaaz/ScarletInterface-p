# ScarletInterface

A client-side mod for **V Rising** that powers rich, interactive UIs delivered by server-side plugins.

---

## What It Does

ScarletInterface runs silently on your game client. When you join a server that uses compatible plugins, it receives UI instructions and renders custom windows directly inside V Rising — no external apps, no overlays, no alt-tabbing.

Think of it as the rendering engine for server-authored interfaces: shops, stat panels, menus, confirmations, anything the server wants to show you appears as a polished, native-feeling window inside the game.

---

## Features

### Custom Windows

Servers can open floating windows anywhere on your screen. Windows can contain text, buttons, images, dropdowns, progress bars, input fields, and more — all styled to fit the game's aesthetic.

### Interactive Elements

- **Buttons** — click to trigger server actions
- **Input fields** — type and submit text or numbers
- **Dropdowns** — select from a list of options
- **Progress bars** — animated, color-coded status indicators
- **Images** — remote or game-native sprites, with animated sheets
- **Accordions** — collapsible sections to keep things organized

### Chat History Navigation

Press **↑ / ↓** in the chat box to cycle through your previous messages, just like a terminal. Optionally persists history across sessions.

### Emoji Support

A built-in emoji atlas lets server plugins display inline emoji inside any text element.

### Font Bundles

Servers can ship custom fonts that load automatically on your client, no manual file installation needed.

### Image Caching

Downloaded images are cached to disk per server, so repeated visits are instant and bandwidth-friendly.

### Native UI Tweaks

Servers can subtly adjust or extend existing game UI elements — repositioning labels, replacing icons, adding bonus-stat indicators next to your character attributes.

### Stat Overlay

When a server mod applies stat buffs to your character, ScarletInterface can surface the exact numbers (flat bonus, percentage, or multiplier) right inside the attribute panel.

---

## Requirements

| Requirement                | Notes                             |
| -------------------------- | --------------------------------- |
| **V Rising**         | Current release version           |
| **BepInEx** (IL2CPP) | Must be installed before this mod |

---

## Installation

1. Make sure **BepInEx** is installed and working in your V Rising folder.
2. Drop the `ScarletInterface.dll` into your `BepInEx/plugins` folder.
3. Launch the game — the mod loads automatically.

That's it. There's nothing to configure on your end. Server plugins handle everything else.

---

## For Server Owners

ScarletInterface is the **client half** of the Scarlet UI system. To build UIs for your server, use the **ScarletCore Interface** library, which provides the server-side API for defining windows and sending them to players.

Players without ScarletInterface installed simply won't see any custom UI — the server detects the mod automatically and skips sending packets to clients that don't have it.

---

## Compatibility

- **Client-only** — safe to install even on vanilla servers, it does nothing if no compatible plugin is detected.
- Skips loading entirely when running on a dedicated server binary.

---

## License

ScarletInterface is **not** covered by the same license as ScarletCore. Use, distribution, and modification of this mod are entirely at the discretion of its creator. All rights reserved.
