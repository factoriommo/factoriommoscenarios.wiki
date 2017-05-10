# Module: Permissions
[permissions.lua](../blob/master/permissions.lua)
## Function
This module sets permissions for various groups of people, and provides functions other files can use to add and remove people from permission groups.

## Configuration
```
global.permissions.groups.<group_name> = {name = "<group_name>", permissions = {
    {action = defines.input_action.<action>, value = <true|false>},
    ...
}
```
This table defines the various permissions for each group to be initialized at the start of the game.