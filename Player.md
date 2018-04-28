## Anti AFK

Prevents you from being kicked by AFK plugins. Works by performing various actions (jumping, spinning, walking and arm swinging) constantly

Option           | default   | type   | description
 :---            | :---      | :---   | :---
Jump             | `on`      | toggle | Whether or not to jump
Spin             | `on`      | toggle | Whether or not to spin around
Walk             | `on`      | toggle | Whether or not to walk
Swing            | `on`      | toggle | Whether or not to swing you arm
Spin Speed       | `10.0`    | slider | The speed that you spin
Swing Speed      | `1.0`     | slider | The speed that you swing your arm
Visible          | `on`      | toggle | Show in the HUD array list when enabled
Keybind          | `NONE`    | key    | The key to toggle Auto Eat

## Auto Eat

Automatically eats food when you reach a certain hunger level

Option           | default     | type   | description
 :---            | :---        | :---   | :---
Priority         | `Saturation`| select | Saturation will choose the most saturating food. <br> Slot will take the food from the first slot available (0-8, then offhand)
Hunger           | `6.0`       | slider | The hunger level autoeat activates
Speed            | `60`        | slider | The speed at which items are swapped
Random           | `20`        | slider | Random value added onto the switch delay
Visible          | `on`        | toggle | Show in the HUD array list when enabled
Keybind          | `NONE`      | key    | The key to toggle Anti AFK