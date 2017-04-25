# Module: Statistics
[stats.lua](https://github.com/IBlackI/factoriommoscenarios/blob/master/stats.lua)

## Function
This module records point in time production, kill, and build statistics for the `player` force, as well as death information for all players.  This information can be recorded to the game log, or to the disk.

## Configuration
`global.stats_save_to_file` is used to determine whether files are saved each time statistics are recorded.  All files will be written to the `script-output` directory. Production, kill, and build statistics will be saved using the filename `stats_<game.tick>.json` in JSON format.  Death information will be saved using the filename `death_<player_index>_<game.tick>.json` in JSON format.

`global.stats_save_to_log` is used to determine whether statistics are printed out to the main log.  This is best used with an active log reader. Production, kill, and build statistics will be printed in JSON format prefaced with `##FMC STATS PROD`.  Deaths will be printed in JSON format prefaced with `##FMC STATS DEATH`.  

`global.stats_save_every_x_seconds` is used to set the time between recording production, kill, and build statistics.  Default is currently 10 seconds between updates. `global.stats_remaining_until_update` is used to track time until the next expected update. `global.stats_remaining_until_update` may be updated to 0 to force a statistics dump, or to a large number to prevent future stats recording. Death statistics will still be recorded upon death regardless of `global.stats_remaining_until_update`. Use the other variables to prevent saving death information.  