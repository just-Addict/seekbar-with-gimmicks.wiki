#Grid

The waveform can optionally be overlayed with a grid. There are several settings and directives that influence the grid drawing in different ways. There are 3 settings to control size, weight and color instensity, and 6 directives to control appearance.
 ---
The settings are *gridSize*, *gridWeight* and *gridGamma*.
 
 - [gridSize](settings_gridSize.md) accepts values in the range 2.0 to as far apart as you like
 - [gridWeight](settings_gridWeight.md) accepts values in the range 1.0 to the value of gridSize minus 1
 - [gridGamma](settings_gridGamma.md) accepts values from 0.0 to as high as needed to make the line colorless.

 ---  
The directives that alter the appearance are:  

 - [GRID_VERTICAL](directives_grid.md)  - only draws the horizontal lines, creating a top-to-bottom grid
 - [GRID_HORIZONTAL](directives_grid.md) - only draws the vertical lines, creating a left-to-right grid
 - [ABOVE_WAVE](directives_grid.md) - only draws lines above and outside of the waveform
 - [BELOW_WAVE](directives_grid.md) - only draws lines below and outside of the waveform
 - [INSIDE_WAVE](directives_grid.md) - only draws lines inside of the waveform
 - [OUTSIDE_WAVE](directives_grid.md) - only draws lines outside of the waveform

 ---
Together these 6 directives allow to create a total of 15 difference appearances and this is even without taking the different settings into account. However, when changing the values of settings, please be aware that not every combination gives a different result. 

For instance:  
A grid using gridSize of 4, a gridWeight of 1 and a gridGamma of 0.8 will look almost identical to a grid using a gridSize of 4, a gridWeight of 3 and a gridGamma of 1.2 depending on the color shades used.
