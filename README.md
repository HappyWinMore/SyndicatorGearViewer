# Syndicator Gear Viewer

A lightweight World of Warcraft addon designed for WoW Forever that displays the equipped gear of your characters using Syndicator's existing data.

**Version:** 0.4.0 · **Author:** HappyWinMore

![Character equipment and information viewer](screenshots/character-viewer.webp)

## Features

- Character-sheet-style equipment viewer with item quality borders, empty-slot icons, tooltips and shift-click item links.
- Class-coloured character dropdown with character levels and automatic selection of the logged-in character.
- Race, class, dominant talent tree, talent point distribution, and profession skill levels.
- Small supplementary account-wide saved variables file; no duplicate equipment database.
- Branded minimap button, enabled by default, with configurable visibility.
- Dedicated settings window and configurable keyboard shortcut.
- Optional Ellesmere UI skin integration, minimap button collector support and DataBar launcher.
- Bundled libraries for minimap and Data Broker functionality.

## Requirements

- WoW Forever (interface version 16001).
- Syndicator installed and enabled.

Ellesmere UI and a compatible Data Broker display are optional. Other WoW clients have not been verified.

## Installation

1. Extract the addon into `Interface/AddOns/SyndicatorGearViewer/` inside your game installation.
2. Ensure `SyndicatorGearViewer.toc`, `SyndicatorGearViewer.lua` and `Bindings.xml` are directly inside that folder, alongside the `assets` and `libs` directories.
3. Enable Syndicator and Syndicator Gear Viewer in the game's addon list.
4. Log in and left-click the minimap button or type `/sgv` in chat.

## Usage

Click anywhere in the character dropdown to select an alt. The current character is selected automatically when the window opens. Hover over equipment for item tooltips; shift-click an item to insert its link into an active chat edit box. Drag the window to move it, or press Escape to close it.

![Class-coloured character dropdown](screenshots/character-dropdown.webp)

Log into each character at least once with the addon enabled to collect level, talents and professions. Equipment availability depends on Syndicator's saved snapshots. Specialisation is inferred from the dominant talent tree, not an explicitly selected role.

## Settings and quick access

Open settings using the cogwheel in the Gear Viewer window or by right-clicking the minimap button or DataBar launcher. Use the back button to return to the viewer.

- Left-click either launcher to toggle the Gear Viewer.
- Right-click either launcher to open settings.
- Use the minimap visibility setting to show or hide the minimap button.
- Assign, change or clear a keyboard shortcut in SGV settings or Blizzard's native Key Bindings menu. No shortcut is assigned by default.
- The SGV keybinding editor protects against conflicting assignments. Press Escape to cancel key capture.

## Ellesmere UI Integration

Syndicator Gear Viewer supports Ellesmere UI styling and provides a Data Broker launcher that can be added to an Ellesmere DataBar.

### Enabling Ellesmere window styling

In Ellesmere UI, open **Blizzard Skins+ → Window Skins**, scroll to **Third-Party Addons**, and enable **Skin Third-Party Addons** and **SyndicatorGearViewer**.

![Ellesmere third-party addon skin settings](screenshots/ellesmere-skin-setup.webp)

### Adding Syndicator Gear Viewer to a DataBar

See the [Ellesmere UI Integration Guide](ELLESMERE.md) for illustrated step-by-step instructions on adding the quick-access launcher.

The minimap button also supports the Ellesmere minimap button collector. Ellesmere UI is entirely optional. Syndicator Gear Viewer can be opened using `/sgv`, its minimap button or an assigned keyboard shortcut.

## Troubleshooting

Use `/sgvdebug` to print diagnostic information in chat. If reporting an issue, include the addon version, game client version, relevant error messages and steps to reproduce. Redact character names and other personal information before sharing diagnostics.

Talent definitions are based on a fixed WoWSims Forever revision; future game updates may require mapping updates. Previously saved talent or profession information may remain visible if a fresh lookup fails. Empty profession results are conservatively retained to avoid losing data during loading.

## Data and privacy

Equipment data is read from Syndicator. Supplementary metadata is stored locally by WoW in `SGV_DATA`. Minimap preferences are stored locally in `SGV_SETTINGS`; keyboard shortcuts use Blizzard’s native keybinding system. The addon does not modify Syndicator's database or transmit character data externally.

## Licence and credits

Original addon code: Copyright (c) 2026 HappyWinMore. All rights reserved. Free personal use is permitted under [LICENSE.txt](LICENSE.txt).

Talent definition mapping derived from [WoWSims Forever](https://github.com/wowsims/forever/tree/5f4c7691d250b2ad16e04bd00fa068a843f4c6da), Copyright (c) 2022 wowsims team, under the MIT licence. See [LICENSE-WoWSims.txt](LICENSE-WoWSims.txt). The mapping is excluded from the proprietary restrictions.

Bundled third-party libraries retain their respective upstream terms. See [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md).

Thanks to the Syndicator and Ellesmere UI developers for their respective addons. This is an independent project, not an official extension endorsed by those developers.
