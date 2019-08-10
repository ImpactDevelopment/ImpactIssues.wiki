## Build

Build is a tool to help with construction by auto filling holes or making walls as you walk near the preselected area.
Once you activate the Build option you left click to select point 1 and right click to select point 2.
Fill will completely fill the square area selected and Wall will place a wall around the edge of the square area.

Option       | default   | type     | description
 :---        | :---      | :---     | :---
Mode         | `fill`    | menutogg | Switches between the modes 'fill' and 'wall'
Delay        | `50.0`    | slider   | Delay between placing of blocks
Visible      | `on`      | toggle   | Show in the HUD array list when enabled
Keybind      | `NONE`    | key      | The key to open the ClickGUI

## Nuker

Nuker is a destructive mod to help destroy massive areas around you

Option       | default     | type     | description
 :---        | :---        | :---     | :---
Origin       | `Proximity` | menutogg | Switches between breaking things within `Proximity` of you or within the Proximity of your `Mouse`
Target       | `Normal`    | mwnutogg | Switches between `Normal` which break block around you in all direction and `Flatten` which will only destroy blocks in front and on top of the target.
Filter       | `off`       | toggle   | Weather or not to use the blocks in the filter made with the `.nuker` command
Radius       | `4`         | slider   | This decides how far the reach of nuker is, ranges from 2-6
Auto Tool    | `off`       | toggle   | Same as the normal Auto Tool
ESP          | `on`        | toggle   | Draws a box around each block as it is in range of nuker. You can expand ESP to change the colors
Visible      | `on`        | toggle   | Show in the HUD array list when enabled
Keybind      | `NONE`      | key      | The key to open the ClickGUI

### `.nuker` command
`.nuker add <block>` will add a block to the list of breakable blocks
`.nuker list` lists the blocks within the filet
`.nuker del <block>` removed block from list

## Timer

Timer multiplies the TPS(Ticks Per Seccond) 

Option       | default   | type     | description
 :---        | :---      | :---     | :---
Multipler    | `2.0`     | slider   | Amount to multiply TPS
Visible      | `on`      | toggle   | Show in the HUD array list when enabled
Keybind      | `NONE`    | key      | The key to open the ClickGUI

## Weather

Changes visible weather to the selected weather or don't choose to remove weather

Option       | default   | type     | description
 :---        | :---      | :---     | :---
Rain         | `off`     | toggle   | Starts raining
Thunder      | 'off'     | toggle   | Starts thunder storming. Note that this will also cause rain
Visible      | `on`      | toggle   | Show in the HUD array list when enabled
Keybind      | `NONE`    | key      | The key to open the ClickGUI