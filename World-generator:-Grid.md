# World generator: Grid
[grid.lua](https://github.com/IBlackI/factoriommoscenarios/blob/master/grid.lua)
## Function
This world generator divides the world into a grid, each square is separated by a trench of void.
## Configuration
This module has 5 configuration options:  
`global.grid.size = 64`  
`global.grid.x_border_width = 5`  
`global.grid.y_border_width = 5`  
`global.grid.x_bridge_width = 3`  
`global.grid.y_bridge_width = 3`  
The size is the size of the square (including the bottom and right border)  
The x border width is the width of the vertical border  
The y border width is the width of the horizontal border  
The x/y bridge width are the widths of the bridges connecting the squares