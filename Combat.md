## Aimbot

Aimbot automatically moves your crosshair towards a targeted entity. Not to be confused with [[BowAimbot|Combat#bowaimbot]].

Option       | default   | type   | description
 :---        | :---      | :---   | :---
Walls        | `on`      | toggle | Whether or not to target entities through walls
Safe         | `on`      | toggle | Whether or not to disable aura when you respawn
Teammates    | `off`     | toggle | Whether or not to target teammates
Invisible    | `off`     | toggle | Whether or not to target invisible players
Sleeping     | `off`     | toggle | Whether or not to target sleeping players
Friends      | `off `    | toggle | Whether or not to target players on your friends list
Player       | `on `     | toggle | Whether or not to target players
Hostile      | `on`      | toggle | Whether or not to target hostile mobs
Passive      | `on`      | toggle | Whether or not to target passive mobs
Range        | `4.25`    | slider | Maximum distance from an entity to the player for ignite to target it
FOV          | `360.0`   | slider | How close an entity has to be to the crosshair to be targeted
Visible      | `on`      | toggle | Show in the HUD array list when enabled
Keybind      | `NONE`    | key    | The key to toggle Aimbot

## Auto Armor

Auto Armor will automatically equip armor in your inventory.

Option       | default   | type   | description
 :---        | :---      | :---   | :---
Delay        | `250`     | slider | Armor equip delay (in ticks, seconds??) Range: 0-1000
Auto Replace | `on`      | toggle | Whether or not to replace current armor with better armor
Visible      | `on`      | toggle | Show in the HUD array list when enabled
Keybind      | `NONE`    | key    | The key to toggle Auto Armor

## Anti Bot

Prevents targeting bots

Option        | default   |type    | description
 :---         | :---      | :---   | :---
Mode          | `AAC`     | toggle | The Anti-Cheat type
Visible       | `on`      | toggle | Show in the HUD array list when enabled
Keybind       | `NONE`    | key    | The key to toggle Anti Bot

## Auto Clicker

Automatically clicks for you

Option        | default   |type    | description
 :---         | :---      | :---   | :---
Sword         | `on`      | toggle | Only Auto-click while holding a sword
Jitter        | `off`     | toggle | Simulates jitter-clicking
Hold          | `off`     | toggle | Mouse must be held down for auto-clicking to happen
Item Use      | `on`      | toggle | Allows Auto-Click to work while using an item
Hit Delay     | `off`     | toggle | Use 1.9 style attack delay
TPS Sync      | `off`     | toggle | Sync the hit delay with the server TPS
TriggerBot    | `on`      |menutogg| AutoClick when looking at enemies
Keybind       | `NONE`    | key    | The key to toggle Autoclicker

## Auto Totem

Automatically put T.O.U.s in your offhand

Option        | default   |type    | description
 :---         | :---      | :---   | :---
Counter       | `on`      | toggle | Show number of totems in your module list
Smart         | `off`     | toggle | Equip totem when at risk of death (buggy)
Visible       | `on`      | toggle | Show in HUD array list when enabled
Keybind       | `NONE`    | key    | Key to activate Auto Totem

## Auto Weapon

Automatically sets the best weapon to your hand when you attack an entity

Option        | default   |type    | description
 :---         | :---      | :---   | :---
Visible       | `on`      | toggle | Show in HUD array list when enabled
Keybind       | `NONE`    | key    | Key to activate Auto Totem

## Bow Aimbot

Aims at target entity with a bow

Option       | default   |type    | description
:---         | :---      | :---   | :---
Teammates    | `off`     | toggle | Whether or not to target teammates
Invisible    | `off`     | toggle | Whether or not to target invisible players
Sleeping     | `off`     | toggle | Whether or not to target sleeping players
Friends      | `off `    | toggle | Whether or not to target players on your friends list
Player       | `on `     | toggle | Whether or not to target players
Hostile      | `on`      | toggle | Whether or not to target hostile mobs
Passive      | `on`      | toggle | Whether or not to target passive mobs
FOV          | `360.0`   | slider | How close an entity has to be to the crosshair to be targeted
Visible      | `on`      | toggle | Show in the HUD array list when enabled
Keybind      | `NONE`    | key    | The key to toggle Aimbot

## Criticals

Increases the chance of critical hits

Option       | default   |type     | description
:---         | :---      | :---    | :---
mode         | Packet    | menutog | Switches between `Packet`, `Jump` and `Mini jump` options. `Packet` sends the critical packet to the server to trick it into believing you, `Jump` makes you jump whenever you attack to naturally get a critical and `Mini jump` makes you only jump part of a block to get the same effect
Particles    | true      | toggle | toggles if it renders the critical particles or not
Visible      | `on`      | toggle | Show in the HUD array list when enabled
Keybind      | `NONE`    | key    | The key to toggle Aimbot

## HitBox

HitBox increases the size of the hitbox of all entities

Option        | default   |type    | description
 :---         | :---      | :---   | :---
Debug Boxes   | `on`      | toggle | Shows the expanded hitboxes with the F3 + B debug command
Size Increase | `0.35`    | slider | The amount to increase the size of the hitbox by (seperate toggle/slider for passives, hostiles and players)
Visible       | `on`      | toggle | Show in the HUD array list when enabled
Keybind       | `NONE`    | key    | The key to toggle HitBox

## Hunt

Uses baritone pathing to track and follow entities automatically, best with Killaura.

Option        | default   |type    | description
 :---         | :---      | :---   | :---
Teammates     | `off`     | toggle | Whether or not to target teammates
Invisible     | `off`     | toggle | Whether or not to target invisible entities
Sleeping      | `off`     | toggle | Whether or not to target sleeping entities
Friends       | `off`     | toggle | Whether or not to target players tagged as friends
Player        | `on`      | toggle | Whether or not to target players
Hostile       | `on`      | toggle | Whether or not to target hostile entities
Passive       | `on`      | toggle | Whether or not to target passive entities
Visible       | `on`      | toggle | Show in the HUD array list when enabled
Keybind       | `NONE`    | key    | Set a key to toggle Hunt