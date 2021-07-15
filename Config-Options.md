**Option**|**Type**|**Default**|**Description**
-----:|:-----:|:-----:|:-----
minutes_until_soul_is_visible_to_all_players|Integer|-1 (disabled)|How many minutes until the soul is visible to everyone, not just the soul owner (aka releasing the soul)
minutes_until_soul_despawns|Integer|-1 (disabled)|How many minutes until the soul de-spawns and the soul is lost forever
percent_xp_lost_on_death|Integer (0-100)|0|When the player died, how much of the xp is totally lost.
percent_xp_dropped_on_death_after_loss|Integer (0-100)|0|How much of the xp after the loss from the config option above is dropped on the ground instead of stored in the soul
drop_reward_xp_when_killed_by_player|Boolean|true|When a player dies in vanilla minecraft, the player drops 7 x their_xp_level capped at 100. If this is enabled, this xp is dropped, and removed from the calculations done by the above two config options
allow_players_to_inspect_their_souls|Boolean|true|Allows players to see, but not edit, the contents of their souls
allow_players_to_teleport_to_their_soul|Boolean|true|Allows players to teleport to their souls
timezone_offset|utc offset or `system`|`system`|If you want to change the timezone used in the [Info] hover in commands, set this to the utc offset of the time zone you want. The format is `(-)XX:XX`For example, Eastern Standard Time (US) would be `-05:00` and Central European Time would be `01:00`
timezone_abbreviation|utc offset or `system`|`system`|Goes with the config option above, this is the suffix added to the timestamp so players know in what timezone the timestamp is in. For example, Eastern Standard Time (US) would be `EST` and Central European Time would be `CET`
captured_particles|Array of Particles| See default config page|The particles shown when the captured (opposite of released)
released_particles|Array of Particles| See default config page|The particles shown when the released (opposite of captured)
locked_particles|Array of Particles|See default config page|The particles shown when the soul is locked by an op, regardless of if it's released or captured
captured_sounds|Array of Sounds|See default config page|The sounds shown when the captured (opposite of released)
released_sounds|Array of Sounds|See default config page|The sounds shown when the released (opposite of captured)
locked_sounds|Array of Sounds|See default config page|The sounds shown when the soul is locked by an op, regardless of if it's released or captured