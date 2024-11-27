## Class And Skills Changes
Classes will no longer be changeable via the /class command outside of the waiting phase.
Classes will be changeable using [Greater Attunement Gems](https://github.com/Drathonix/capturetheflag/wiki/attunement-gems#greater-attunement-gem) which must be crafted. These are considerably expensive.

## Passive abilities/skills
First of all, "Passive Abilities" are now renamed to "Skills". [Skills](https://github.com/Drathonix/capturetheflag/wiki/skills) are special permanent boosts that are accessible to all classes. During the waiting period, players can use /skills to open the skill selection screen. Here, you must select 
a 2 skills of your choosing. One skill must be of your class, and all others can be class in-specific. Do note that certain skills will be buffed by specific classes. Increasing the number of skills you have available is impossible? You can change skills at any point by crafting and using [Lesser Attunement Gems](https://github.com/Drathonix/capturetheflag/wiki/attunement-gems#lesser-attunement-gem).

### New Skills
1. [Sniffer's Blessing](https://github.com/Drathonix/capturetheflag/wiki/skills)
2. [Fortunate](https://github.com/Drathonix/capturetheflag/wiki/skills)
3. [Fortifier](https://github.com/Drathonix/capturetheflag/wiki/skills)
4. [Bulwark](https://github.com/Drathonix/capturetheflag/wiki/skills)
5. [Sixth Snese](https://github.com/Drathonix/capturetheflag/wiki/skills)

### Removed Skills
1. Smelter, previously a miner passive ability that tripled furnace speed, now applied passively to everyone.

## The Parkour Chambers
A new way of getting resources! A total of 36 Parkour Chambers will generate each game!

Each neutral quadrant receives 2 chambers of any difficulty on the surface. Team quadrants will receive 2 easy-medium chambers.
Every quadrant also receives 3 medium-champion chambers from y48 to y0 and 4 hard-champion chambers between y-1 and y-48.

Chambers are weighted, meaning that some are more or less likely to spawn.
| Difficulty | Weight | Neutral Surface | Territory Surface | Underground | Deep Underground |
|------------|--------|-----------------|-------------------|-------------|------------------|
| Easy       | 20     | 20%             | 31.25%            | 0%          | 0%               |
| Medium     | 44     | 44%             | 68.75%            | 55%         | 0%               |
| Hard       | 30     | 30%             | 0%                | 37.5%       | 83.3%            |
| Brutal     | 5      | 5%              | 0%                | 6.25%       | 13.9%            |
| Champion   | 1      | 1%              | 0%                | 1.125%      | 2.37%            |

Each chamber has some number of variants:
* Easy: 5
* Medium: 6
* Hard: 7
* Brutal: 4
* Champion: 1

### Rewards
Rewards for beating a chamber scales with difficulty. Decimal values indicate chance behavior.
| Item                   | #Easy  | #Medium | #Hard  | #Brutal | #Champion |
|------------------------|--------|---------|--------|---------|-----------|
| Copper Ingot           | 8-32   | 0       | 0      | 0       | 0         |
| Copper Block           | 0-3    | 1-4     | 0      | 0       | 0         |
| Iron Ingot             | 2-16   | 4-24    | 8-36   | 16-48   | 32-64     |
| Lapis                  | 1-8    | 2-20    | 6-28   | 20-40   | 32-64     |
| Diamond                | 0-1    | 1-4     | 2-8    | 4-16    | 8-20      |
| XP Bottle              | 0      | 0       | 1-4    | 4-12    | 8-14      |
| Random Class Item      | 0      | ~0.2    | 1      | ~1.2    | ~2.4      |
| Lesser Attumement Gem  | 0      | 0       | ~0.2   | ~0.4    | ~1.5      |
| Greater Attunement Gem | 0      | 0       | 0      | ~0.2    | ~0.4      |
| ???-?????? ????        | ~0.003 | ~0.006  | ~0.009 | ~0.012  | ~0.015    |

# Misc Changes
1. Ranger arrow damage bonus removed entirely.
2. Blast pickaxe no longer depends on gunpowder. It has also received a minor nerf to diamond cost in exchange for gold cost.
3. Soulbound unnerfed.

# Patches
1. Explosions no longer damage protected structures. (This was never actually used but it did exist)
2. Bricklayer logic improved. It also no longer has the ability to bypass structure protections.

# Pre-development Planning
Below is the planning I did before starting this update, I've left it in tact for anyone interested.

# Problems with the last game
CTW really loses quality with a smaller player group, especially when one of them is more experienced than the rest.

Here are the problems I noticed:
1. Skill issue with resource collection is much more strained with a smaller group. In a larger group one person not pulling their weight was significantly less consequential. In groups of 2 it is much more noticeable. Optimally, the idea is that both groups have back-up materials to restock their equipment before getting back into the battle, but this just wasn't the case here.
2. Death is too consequential. Death can mean losing all your armor and basic equipment. In this case once one player died the game very quickly devolved into an unwinnable battle for one team.
3. Water Bucket abuse? To be fair this item was used exactly as I thought it would be its just questionable if this actually makes for good gameplay.
4. Defensive classes are at a massive disadvantage during the combat stage. This makes sense of course, but honestly why even fight if you simply don't have the power to? Strategically teams should switch their classes to offensive ones before combat begins but this isn't necessarily going to happen.
5. Mining into the flag zone is over-used. I'll be honest, when I developed the mod I envisioned very different base defenses than the ones we have now, the biggest issue is that the ground exists. This game there was an obvious dichotomy: Red team mined a giant hole beneath their flag while Blue did not. Red team attacked with the underground strat, Blue attacked head on. The consequence of Red focusing on digging a massive hole was a lack of resources for use in the combat stage which put them at a massive disadvantage. Defense construction is currently too slow.
6. Changes to the game are not informed to the players sufficiently.

# Objectives
1. Reduce consequence of death (apply non-vanishing soul bound on enchant), re-increase soulbound values.
2. Improve efficacy of resource collection during the prep and recovery phases.
3. Speed up defense construction significantly.
4. Add some method of obtaining resources on the surface.
5. Improve class system to allow for more variation in abilities.
6. Better inform players of changes automatically. Implement a tips system.

## Class System Problems
Class swapping is an easily abusable feature during the prep and recovery stages, it allows changing your play style completely. Last game I went Miner > Builder > Ranger. I didn't die once. This needs to be consequential.

### Changes
1. Class swapping will now require crafting a Greater Attunement Gem item. This can be done at any point in the game but will be very costly. The idea behind this is to discourage class swapping for combat boosts.
2. When selecting your class you'll also have the ability to select one ability specific to your class and another regardless of class. Each ability will be buffed by its own class.

## New Passive Abilities
In an effort to grant the game more balance, I'm proposing adding the ability to select abilities even if they are not a part of your class. Switching abilities will require using a Lesser Attunement Gem.

### Dynaminer
1. Classification: Breaker
2. Grants access to renewable dynamite, regenerates at the cost of coal which must be present in the inventory.
3. Throws a modified TNT entity that blows up blocks on contact. Does reduced damage to entities.
4. Ability has no effect in enemy territory.
### Fortunate
1. Classification: Breaker
2. Permanently grants chance to temporarily increase tool fortune level when breaking a block.
3. Below y-20 the chance is 1 (*0.5).
4. The chance diminishes above y-20, eventually reaching 0 at y64.
### Bullwark
1. Classification: Slayer
2. Upon blocking an attack with your shield gain 5 (*3) seconds of resistance I (20%) damage reduction.
3. This effect's duration gains 1 (*0.5) seconds if the shield was "broken" with an axe.
4. Intended strategy is to use this in close combat.
### 6th Sense
1. Classification: Ranger
2. Nearby players and mobs are given glowing for 5 seconds. Sneaking players will not have the effect applied.
3. Useful for finding caves or detecting players near you while they are behind walls.
4. Range of 8 (*6) blocks.
### Fortifier
1. Classification: Architect
2. All items have a 40% (*30%) chance to not take any damage.
3. Applies after unbreaking.
4. The "Cobbler" ability generates nether brick instead. Nether brick is immune to the blast pickaxe's AOE.
5. This may seem significantly powerful but keep in mind it requires sacrificing another potentially powerful ability and the nether brick will only be available to architects.

## Other Changes
1. The "Smelter" passive ability granted to miners will become a permanent buff for all classes.
2. The "Cobbler" passive ability will have its production increased from 1 to 2 for Architects.

# Adding Other Ways to Get Gear
The second major change needs to be giving people new ways to get resources without needing to go mining.

## Ore Crystals
Ore crystals are large structures that will spawn on the surface of the world. They can contain Iron, Copper, or Diamonds.
### Iron Crystals
Has tuff blocks at its top. Generates more iron ore at the top than the bottom.
### Copper Crystals
Has granite blocks at the top, more angular than iron. Generates more copper ore at the top than the bottom.
### Diamond Crystals
Much smaller than the other crystals. Made out of Deepslate, generates more at the top. Diamond crystals only spawn in neutral quadrants.