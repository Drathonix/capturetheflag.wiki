# Capture The Wool
The goal is simple: defend your wool block and capture your enemy's wool block. Do so using the special abilities and items available to your class.

# World generation
## Quadrants
The world is divided at the center into four equal quadrants, 2 of the quadrants are neutral and 2 of the quadrants are team territories.
It looks like this:

![map](https://github.com/user-attachments/assets/365b38b0-1df0-4e61-91bd-1166ab1f338f)

### [Holy Enchanter](https://github.com/Drathonix/capturetheflag/wiki/holy_enchanter)
Each quadrant generates 2 holy enchanters on the world surface.

### [Ore Crystals](https://github.com/Drathonix/capturetheflag/wiki/structures)
Ore crystals generate on the surface for an easy supply of copper, iron, and diamonds.

### [Parkour Chambers](https://github.com/Drathonix/capturetheflag/wiki/structures)
Parkour chambers generate at nearly all heights and provide significant rewards for completion.

### Flags
Flags are represented by wool are generated exactly opposite of each other. For a flag to be captured, a player must enter the glowstone zone surrounding the floating wool object and then return the stolen flag to their own. Players will glow when they are holding a flag. If the player dies the flag will be returned to its zone instantly.

A 30 second re-steal cooldown is applied any time the flag is returned either from death or capture.

By default teams have to capture 3 flags to win.

# Stages
The game is split into 4 stages:

### Preparation Stage:
Lasts 25 minutes, During this stage players must focus on resource gathering and defense construction. Players can enter the neutral territories and fight each other. Players cannot enter the enemy territory during this time (edges indicated by particles)

### Combat Stage:
Lasts 15 minutes, Players can now capture flags. If a flag is captured the remaining stage time will be reduced by 5 minutes.

### Recovery Stage:
Teams rebuild defenses and have one opportunity to switch their classes should it be necessary. Players cannot enter enemy territory.

### Final Combat Stage:
Lasts 30 minutes, players must capture the flags to win. If the win condition is not met the team with the most flags will win (unless tie)

# Disabled Recipes and Features
* Cannot sleep
* Always Daytime
* No weather
* Anvils, Grindstones, and enchanting tables cannot be crafted. Enchanting tables are replaced by the holy enchanter structure.