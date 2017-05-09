# Module: Trusted
[trusted.lua](../blob/master/locale/utils/trusted.lua)
## Function
This module gives all the players in the trusted table access to additional permissions that are prone to griefing.  Permissions are granted in [`permissions.lua`](Module:-Permissions), this module controls membership to the group.  This module also adds commands for adding and removing people from this list during the game.

## Configuration
`global.trusted.list = {"Borga", "SockPuppet"}`
The table `trusted.list` contains a list of known trusted users.