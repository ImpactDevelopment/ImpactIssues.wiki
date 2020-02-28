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

## Crystal Aura

Automatically destroys (and/or places them before) End Crystals next to the player (crystal PvP).

Option       | default   |type     | description
:---         | :---      | :---    | :---
APS          | `12`      | slider  | Amount of attacks inflicted each second
Placement    | `off`     | toggle  | Enables switching to, placing and subsequently destroying Crystals automatically when a target is in range
Range        | `4.5`     | slider  | Distance targets will be attacked from
FOV          | `360`     | slider  | 'Field of View' (angle) that entities must be in to be targeted. (eg. `180` and entities behind the player will not be targeted)
Suicide      | `Avoid`   | menutog | How Crystals that could kill you will be handled, `Avoid` will not do anything that could kill you, `Place` will place dangerous Crystals but not explode them, `Commit will place and destroy Crystals that can kill you.
Draw Outline | `on`      | droptog | `Place color` determines the color shown as wireframe around block a Crystal will be placed on. `Trigger color` determines color of Crystals that will be set off.
Anti Weakness| `off`     | toggle  | Uses sword to set off Crystals if the player has the "weakness" debuff
Visible      | `on`      | toggle | Show in the HUD array list when enabled
Keybind      | `NONE`    | key    | The key to toggle Crystal Aura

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

## Killaura

Auto-attacks entities withing melee range.

Option        | default   |type    | description
 :---         | :---      | :---   | :---
Mode          | `Single`  | menutog| Mode the KA operates in (five choices). `Single` just spams fast, single attacks to a single close entity (APS). `Switch` will switch between mutliple entities, if there is more than one in range(also APS, has extra drop down menu option `Switch Timer` to change frequency of target switching). `Multi` will attack multiple entities in range at the same time (still APS). `Tick` synchronizes hits with the tickrate. `Delay` uses 1.9+ combat functionality and swings at the perfect time for maximum damage.
Priority      | `Distance`| menutog| Decides how targets are prioritized when within range (four choices). `Distance` will prioritize the closest target. `Health` will prioritize the target with the lowest HP. `Crosshair` prioritizes the entity closest to the crosshair. `Smart` picks the most practical target.
Walls         | `on`      | toggle | Enables attacking entities through walls
RayTrace      | `on`      | toggle | Ray Traces to the entity to see if they collide
Immune        | `off`     | toggle | Checks if the target is immune to damage
TPS Sync      | `off`     | toggle | Synchronizes hit delay with TPS of the server
Block         | `on`      | toggle | Automatically blocks between swings to reduce damage taken
Safe          | `on`      | toggle | Automatically disables KA when you respawn
NoSwing       | `off`     | toggle | Disables hand/sword swing-animation client side
Lock View     | `off`     | toggle | Syncs client-side view angle to the server angle. Can help with certain anticheat.
Teammates     | `off`     | toggle | Whether or not to target teammates
Invisible     | `off`     | toggle | Whether or not to target invisible entities
Sleeping      | `off`     | toggle | Whether or not to target sleeping entities
Friends       | `off`     | toggle | Whether or not to target friend tagged entities
Player        | `on`      | toggle | Whether or not to target players
Hostile       | `on`      | toggle | Whether or not to target hostile entities
Passive       | `on`      | toggle | Whether or not to target passive entities
APS           | `12.0`    | slider | Attacks inflicted each second in APS modes
APS Deviation | `0.0`     | slider | Adds deviation to the base APS
Range         | `4.25`    | slider | Distance targets will be attacked from
FOV           | `360`     | slider | 'Field of View' (angle) that entities must be in to be targeted. (eg. `180` and entities behind the player will not be targeted)
Random Yaw    | `0.0`     | slider | Random yaw value added onto the regular angles
Random Pitch  | `0.0`     | slider | Random pitch value added onto the regular angles
Alive Ticks   | `0`       | slider | Sets value for how many ticks an entity has to be alive for ( after spawning, not being in melee-range) until it gets targetable by KA.
Hit Chance    | `1`       | slider | Sets the chance of swings being successfully hit (as a decimal)
Visible       | `on`      | toggle | Show in the HUD array list when enabled
Keybind       | `NONE`    | Key    | Set a key to toggle KA

## Pot

Swaps to a potion in your hotbar and throws it.

Option        | default   |type    | description
 :---         | :---      | :---   | :---
Speed         | `50`      | slider | The speed at which items are swapped
Random        | `20`      | slider | Random value added to switch delay
Visible       | `on`      | toggle | Show in the HUD array list when enabled
Keybind       | `NONE`    | Key    | Set a key to toggle Pot

##SmoothAim

More "legit" form of Aimbot, making crosshair travel to target less snappy and instant.

Option        | default   |type    | description
 :---         | :---      | :---   | :---
Teammates     | `off`     | toggle | Whether or not to target teammates
Safe          | `on`      | toggle | Automatically disables SA when you respawn
Invisible     | `off`     | toggle | Whether or not to target invisible entities
Sleeping      | `off`     | toggle | Whether or not to target sleeping entities
Friends       | `off`     | toggle | Whether or not to target friend tagged entities
Player        | `on`      | toggle | Whether or not to target players
Hostile       | `on`      | toggle | Whether or not to target hostile entities
Passive       | `on`      | toggle | Whether or not to target passive entities
SideButton    | `on`      | toggle | Only activates when mouse's side button is held down
Range         | `5.0`     | slider | Range at which SA starts aiming at
FOV           | `125`     | slider | "Field of view" in which SA will start aiming at entities
Random speed  | `400`     | slider | Cycle time for new position calculation
Width Random  | `1.25`    | slider | Values `>1` will aim outside the hitbox, the higher the value the less legit it looks.
Height Random | `2.0`     | slider | Values `>1` will aim outside the hitbox, the higher the value the less legit it looks.
Speed         | `1.5`     | slider | Speed at which the crosshair moves onto targets
Visible       | `on`      | toggle | Show in the HUD array list when enabled
Keybind       | `NONE`    | Key    | Set a key to toggle SA

## Soup

Swaps to a Soup in the hotbar and drinks it.

Option        | default   |type    | description
 :---         | :---      | :---   | :---
Health        | `8.0`     | slider | Health required for soup to be enableable
Speed         | `60`      | slider | The speed at which items are swapped
Random        | `20`      | slider | Random value added to switch delay
Visible       | `on`      | toggle | Show in the HUD array list when enabled
Keybind       | `NONE`    | Key    | Set a key to toggle Soup
