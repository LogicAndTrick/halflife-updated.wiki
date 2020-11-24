Here's a list of major features (no bug fixes) added to each version of Spirit.

Versions that are not covered:
- 0.4 to 0.7 - pre-release versions
- 1.3 - didn't exist
- 1.6, 1.7, 1.9 - alternate forks, not used by many mods

# SOHL 1.8

- Features
    - **Removed**: "Tron 2.0 style glow" implementation (r_glow)
    - "Clamp view" functionality
- New entities
    - calc_posfroment
    - calc_numfromnum
    - calc_numfroment
    - calc_numfromvec
    - calc_fallback
    - calc_fromcvar
    - calc_vecfroment
    - calc_angles
    - calc_vecfrompos
    - calc_vecfromvec
    - watcher_number

# SOHL 1.5

- Features
    - Custom HUD / menu / map briefing / inventory system
    - Custom "death techniques"
    - Improved thirdperson camera
- New entities
    - rain_settings
    - rain_modify
    - item_medicalkit
    - item_antirad
    - item_flare
    - item_camera
- Removed entities
    - func_vehicle (because it didn't work)

# SOHL 1.4

- Features
    - FMOD functionality (startaudio, stopaudio)
    - "Tron 2.0 style glow" implementation (r_glow)
    - Flag to enable gauss jumping in single player
- New entities
    - ambient_fmodstream (aka trigger_mp3audio)
    - calc_angletransform
    - env_mirror
    - func_vehicle (doesn't work!)
    - trigger_viewset
    - weapon_debug
- Modified entities
    - doors: Options for acceleration
    - barney, hgrunt, mp5, python, shotgun, glock: Dynamic lights when shooting
    - monster_generic: Added some more options
    - monstermaker: Something about dynamic angles/offsets for spawn location

# SOHL 1.2

- Features
    - Particle system
- New entities
    - env_particle
- Modified entities
    - barney: Custom bodies

# SOHL 1.1

- Mostly bug fixes, some new bugs
- New entities
    - func_shine
    - env_sky

# SOHL 1.0

- Features
    - Custom HUD colour (hud_color command)
    - "Reflection" render fx type for models
    - Adding light styles to many entities
    - A bunch of changes to effects and beams
    - Command to manually trigger entities ('fire')
    - Some fixes to allow more scripted sequences for many NPCs
    - "Direct use" on buttons and doors
    - A bunch of stuff with trains
    - A whole lot of changes to triggers
- Customisation
    - Custom models, health, player reactions, and relationship classifications for (almost) all NPC entities
    - Model scale options
    - Skill level flags for entities
    - Option to start a map with the HEV suit
    - More off/on style and timing options for lights
    - Custom sentences for all talking NPCs
- Logic
    - Locus system & related entities
    - Alias system & related entities
    - Move with (entity parenting)
    - Improved toggle/state tracking for entities and state watchers
- New entities
    - env_beamtrail
    - env_customize
    - env_decal
    - env_dlight
    - env_elight
    - env_fog (only works in WON)
    - env_footsteps
    - env_model
    - env_quakefx
    - env_rain
    - env_render
    - env_shockwave
    - env_state
    - env_warpball
    - hud_sprite
    - info_movewith
    - light_glow
    - lightfader
    - monster_generic_dead
    - monster_target
    - motion_manager
    - multi_watcher
    - player_freeze
    - scripted_trainsequence
    - trigger_bounce
    - trigger_changecvar
    - trigger_changevalue
    - trigger_hevcharge
    - trigger_inout
    - trigger_lightstyle
    - trigger_motion
    - trigger_onsight
    - trigger_sound
    - trigger_startpatrol
- Modified entities
    - func_tank: Custom crosshairs, laser spot, a bunch of miscellaneous features
    - func_breakable: Respawning, trigger on break
    - func_pushable: Option to not be pullable
    - monstermaker: Options to not fade corpses and not drop weapons, spawn delay time, custom class and player reactions for monsters
    - path_track, path_corner: Turn speed property
    - player_weaponstrip: Ability to pick which weapons to strip from the player
    - multi_manager: Different modes (loop, only once, debug, random delay/choice, simultaneous)
    - agrunt: Option to drop a hornetgun
    - barney: Option to carry a 357, option to not drop a gun
    - hgrunt: Option to not drop a gun
    - monster_generic: Custom gibs, custom blood colour, a few other things
    - scientist: Sitting scientist can exist post-disaster
    - crowbar: Fixed the "crowbar glitch" on corpses
    - battery: Custom armour value, custom pickup sound