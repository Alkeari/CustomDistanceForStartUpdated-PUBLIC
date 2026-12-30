# Custom Distance for Start - Updated

An update of Jerzat's Custom Distance for Start mod, adding four Advanced Setup options that set the minimum starting distance between civilizations, city-states and the map edge.

## Availability

- [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3427012096)
- [Nexus Mods](https://www.nexusmods.com/civilisationvi/mods/303)

## AI Disclosure

Custom Distance for Start - Updated is made by Alkeari.

AI is solely used for the following items:

- Minimal assistance with code: bug fixes and updates
- Restructuring code for organization and clarity
- README
- Changelog
- Translations

## What It Does

- Adds four minimum-distance options to the Advanced Setup screen's map settings: between players, between city-states, between players and city-states, and between players and the map edge.
- Enforces those distances at map generation by fully overriding the base game's `AssignStartingPlots.lua`.
- Its hardcoded placement checks use your values instead, for player-to-player, city-state-to-player and city-state-to-city-state placement.
- Civilizations that start at sea, such as the Māori, are placed by the game itself, so these distances do not apply to them.
- The values apply only when a map is generated, so enabling the mod changes nothing in a game already started.

The option names, the tooltips and the mod's description in Additional Content are in English plus German, Spanish, French, Italian, Japanese, Korean, Polish, Brazilian Portuguese, Russian and Chinese (Simplified and Traditional). Every translation except English is machine-written, so some wording may be off. The machine-written translations ship inside the mod, and corrections are welcome.

## Requirements

Civilization VI with the Standard, Rise and Fall or Gathering Storm ruleset. Tested on Windows; on macOS and Linux it has not been tested, and a manual install goes in that system's own Civilization VI Mods folder instead of the Windows folder named below.

## Installation

- **Manual:** copy the `Custom Distance for Start - Updated` folder into `%USERPROFILE%\Documents\My Games\Sid Meier's Civilization VI\Mods\`, then enable it under Additional Content.

## Configuration

The four options appear on the Advanced Setup screen once the mod is enabled:

- Min. starting distance between players (default 9). High values, or many players on a small or water-heavy map, may leave some players closer together than that.
- Min. distance between city-states (default 5). Values above 10 may leave some city-states closer together than that on certain maps.
- Min. distance between players and city-states (default 7). Values above 10 may leave some city-states closer to a player than that on certain maps.
- Min. distance from map edge for players (default 0, the base game's placement). Counts top and bottom edges, plus left and right on non-wrapping maps. On smaller maps, high values may leave some players nearer the edge.

## Compatibility

- Fully overrides `AssignStartingPlots.lua`, so it conflicts with any other mod or map generator that also overrides that file.
- Incompatible with Yet (not) Another Maps Pack (YnAMP): it replaces the same file and takes priority, so the distance options do nothing while it is enabled.
- Tested beside Sukritact's Oceans, Terra Mirabilis and BD - Wetlands on Gathering Storm: the distance options work with each.
- Does not affect saved games, so it can be enabled or disabled between games without breaking existing saves.

## License

License terms are in the [Alkeari License Agreement](https://alkeari.com/license/).
