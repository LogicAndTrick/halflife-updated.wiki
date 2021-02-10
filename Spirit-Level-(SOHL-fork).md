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
- New features
    - The game title doesn't re-display after loading a save game (this is "show half-life title" worldspawn setting)
    - env_weather_precipitation and env_weather_wind - new rain effects made with the Steam particle code from HLEnhanced, which replicates the look of the rain and snow in CS 1.6
- Code cleanup:
    - Split each class into its own .h/.cpp files
    - Formatting code on each file
    - Try to remove the requirement for specific headers to be included before others
    - Still a work in progress
- Removed functionality:
    - env_rain, replaced with env_weather_precipitation and env_weather_wind which look much nicer
    - Graphical effects that don't work in Steam: func_shine, env_mirror
    - "Inventory" functionality, that was very specific to one mod and not useful
    - "Custom menu" vgui panel, which doesn't appear to be useful

## TODO

- Support for Linux compiles
- Reported issues to be investigated:
    - Move to position for scripted sequences often causes NPCs to snap to the angle of the sequence entity, rather than turning around
    - Monstermaker entities, when triggered, appear to match the player's speed and direction, causing monsters to spawn away from their intended location, sometimes embedded in walls
- Review messy/bug-prone code
    - game_player_equip
    - remove dumb debug weapon and restore weapon indexes to their original values
    - ...and others...
- Fix fog - mirrors and shiny surfaces are fine to remove, but fog is a much-demanded feature, so implement it properly instead of removing it. Use this code: https://twhl.info/wiki/page/Tutorial%3A_Coding_Fog
- Replace the fmod MP3 player with the Steam one (?) - put the mp3 path into the `netname` (for example), and then run `mp3 play <path>` using `CLIENT_COMMAND`
- Crash on (on save?) when trigger_inout entities are killed
- Crash on save when entities are parented to themselves (loop in parent hierarchy)