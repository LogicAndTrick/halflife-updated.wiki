# Spirit Level

Spirit Level (working title) is a fork of Spirit 1.8 with the following goals:

- Fix bugs and issues
- Remove or complete unfinished features
- Clean up code and fix it for modern tools

## Current changes

- General
    - Merged the halflife-updated changes into the code base (modern SDK, works on VS2019)
- Bug fixes
    - Fixes for game_player_equip from TWHL Tower 2
        - Works properly after loading a save game
        - Works for snarks and other weapon types
        - Fixed indexing so all weapons work correctly
    - env_particle now works when it's not one of the first 256 entities in the map
    - Removed dependency on CG dlls (these are required but not used by SOHL 1.8)
    - Move to position for scripted sequences causing NPCs to snap to the angle of the sequence entity, rather than turning around
    - Monstermaker entities, when triggered, match the player's speed and direction, causing monsters to spawn away from their intended location
- New features for mappers
    - The game title doesn't re-display after loading a save game (this is "show half-life title" worldspawn setting)
    - env_weather_precipitation and env_weather_wind - new rain effects made with the Steam particle code from HLEnhanced, which replicates the look of the rain and snow in CS 1.6
- New features for programmers:
    - `CGameStateManager` class with event hooks for when the player pauses/unpauses the game, disconnects from the server, or the server changes levels
- Code cleanup:
    - Split each class into its own .h/.cpp files
    - Formatting code on each file
    - Try to remove the requirement for specific headers to be included before others
    - Merged shared vector/math code into a single shared library (with backwards-compatible wrapper for client and PM code)
    - Code for player_weaponstrip rewritten to be easier to read and use, more extensible to new ammo types and weapons
    - Removed debugger/generic weapons, restored weapon indexes to their original values from the HL SDK
    - Still a work in progress
- Removed functionality:
    - env_rain, replaced with env_weather_precipitation and env_weather_wind which look much nicer
    - Graphical effects that don't work in Steam: func_shine, env_mirror
    - "Inventory" functionality, that was very specific to one mod and not useful
    - "Custom menu" vgui panel, which doesn't appear to be useful

## TODO

- Support for Linux compiles
- Review messy/bug-prone code
    - Review/revise trigger_inout - linked list and extra entities not needed?
- Fix fog - mirrors and shiny surfaces are fine to remove, but fog is a much-demanded feature, so implement it properly instead of removing it. Use this code: https://twhl.info/wiki/page/Tutorial%3A_Coding_Fog
- Replace the fmod MP3 player with the Steam one (?) - put the mp3 path into the `netname` (for example), and then run `mp3 play <path>` using `CLIENT_COMMAND`
    - Alternative (make this optional?) - include FMOD (update to latest), and add proper support for it to play/stop/pause when the player pauses, changes level, or disconnects, and obey the mp3 volume setting
- Crash on (on save?) when trigger_inout entities are killed
- Crash on save when entities are parented to themselves (loop in parent hierarchy)

## Ideas

- Save function for a `std::vector`
- Try to implement [point_message](https://developer.valvesoftware.com/wiki/Point_message) from Source

## Possible todo? (need more info)

- Possible bugs?
    - The "kill" option in "trigger to send" on multi_managers not working in 1.8
        - Tested this in a simple map and it works - need more details on how to reproduce