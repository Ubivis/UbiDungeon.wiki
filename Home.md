# AI Dungeon Generator Wiki

## Overview

AI Dungeon Generator is an advanced Minecraft plugin that uses AI algorithms to create unique, procedurally-generated dungeons throughout your Minecraft world. Each dungeon is intelligently designed with theme-appropriate structures, monsters, traps, and quests.

## Features

- **AI-Generated Dungeons**: Unique dungeons created using cellular automata, Markov chains, and genetic algorithms
- **Biome Integration**: Dungeons themed according to the biome they're generated in
- **Trap System**: Various trap types with unique mechanics to challenge players
- **Monster System**: Custom mobs with special equipment and abilities, including boss monsters
- **Quest System**: Dynamic quest assignments when entering dungeons with rewards for completion
- **Asynchronous Generation**: Server-friendly design that generates dungeons without lag
- **Exploration & Discovery**: Compass system and adventure mechanics for finding dungeons

## Installation

1. Download the latest release from the [[releases page](https://claude.ai/chat/4c0efa5c-b9bd-4f71-9512-ea6092cbba73#)](#)
2. Place the JAR file in your server's `plugins` folder
3. Restart your server
4. Edit the configuration in `plugins/AIDungeonGenerator/config.yml` as desired
5. Use `/aidungeon reload` to apply changes

## Permissions

- `aidungeon.admin`: Access to administrative commands
- `aidungeon.discover`: Ability to discover dungeons (default: true)
- `aidungeon.quest`: Access to quest commands (default: true)

## Commands

### Dungeon Commands
- `/aidungeon` or `/aid` - Shows help information
- `/aidungeon generate` - Manually generate a dungeon at your location
- `/aidungeon info` - Show information about nearby dungeons
- `/aidungeon list` - List all generated dungeons
- `/aidungeon tp <id>` - Teleport to a dungeon by ID
- `/aidungeon reload` - Reload the plugin configuration

### Quest Commands
- `/quests` or `/quest` - Shows your active quests
- `/quests claim <id>` - Claim rewards for a completed quest
- `/quests abandon <id>` - Abandon a quest
- `/quests reload` - Reload the quest system (admin only)

## Dungeon Generation

Dungeons are generated using a combination of AI techniques:

1. **Cellular Automata**: Creates natural-looking room layouts
2. **Markov Chain**: Ensures coherent theme transitions and room placement
3. **Genetic Algorithm**: Optimizes layouts for playability, aesthetics, and challenge

Each dungeon is automatically generated when a player enters a new biome area, with a configurable minimum distance between dungeons. Dungeons contain:

- Theme-appropriate architecture and decorations
- Special rooms (treasure chambers, boss rooms, trap rooms)
- Unique monster spawners with custom equipment
- Various traps and challenges
- Quest-related items and markers

## Trap System

The trap system adds danger and excitement to dungeons with eight trap types:

1. **Arrow Traps**: Fire arrows at players, dealing damage
2. **Pit Traps**: Floor collapses, dropping players into a dangerous pit
3. **Lava Traps**: Temporarily flood an area with lava
4. **Poison Gas**: Apply poison and nausea effects to nearby players
5. **Cave-In**: Ceiling collapses, dropping blocks on players
6. **Flame Jets**: Shoot fire, setting players ablaze
7. **Teleporter**: Randomly teleport players to another part of the dungeon
8. **Freezing**: Creates ice and applies slowness effects

Traps can be triggered by pressure plates, tripwires, buttons, or randomly while walking on certain blocks.

## Monster System

Dungeons feature custom monsters with:

- Theme-appropriate mob types
- Special equipment and weapons
- Elite monsters with enhanced abilities (20% stronger)
- Dungeon bosses with special drops

The plugin balances the challenge based on dungeon theme and difficulty settings.

## Quest System

The quest system provides goals and rewards for dungeon exploration:

### Quest Types
1. **Kill Quests**: Defeat specific monsters or the dungeon boss
2. **Collection Quests**: Find special items throughout the dungeon
3. **Exploration Quests**: Discover hidden locations within the dungeon

### Quest Mechanics
- Quests are automatically assigned when entering a dungeon
- Progress is tracked persistently
- Completed quests provide rewards (items, experience, effects)
- Players can manage quests with the `/quests` command

## Configuration

The plugin is highly configurable through the `config.yml` file. Key configuration sections include:

### General Settings
```yaml
settings:
  debug-mode: false
  dungeon-per-biome: true
  min-distance-between-dungeons: 1000
  world-blacklist:
    - world_nether
    - world_the_end
```

### Generation Settings
```yaml
generation:
  async:
    enabled: true
    tasks-per-tick: 2
    max-concurrent-generations: 3
  algorithm:
    room-size: 
      min: 5
      max: 15
    # other algorithm settings...
```

### Biome Theme Mappings
```yaml
biome-themes:
  DESERT: "PYRAMID"
  FOREST: "RUINS"
  MOUNTAINS: "DWARVEN_HALLS"
  # other biome mappings...
```

### Dungeon Themes
```yaml
themes:
  PYRAMID:
    primary-blocks:
      - SANDSTONE
      - SMOOTH_SANDSTONE
      # other blocks...
    # other theme settings...
  
  RUINS:
    # theme definition...
```

### Trap Settings
```yaml
traps:
  enabled: true
  cooldown: 60
  difficulty: 
    easy: 0.3
    normal: 1.0
    hard: 1.5
  # trap type settings...
```

### Mob Settings
```yaml
mobs:
  enabled: true
  difficulty-multiplier: 1.0
  elite:
    chance: 0.1
    health-multiplier: 2.0
    # other elite settings...
```

### Quest Settings
```yaml
quests:
  enabled: true
  max_quests_per_player: 5
  show_claimed: false
  
  # Quest Templates
  templates:
    boss_slayer:
      name: Boss Slayer
      description: Defeat the dungeon boss to claim your reward
      # other template settings...
    
    # other templates...
```

## Developer API

The plugin provides an API for other plugins to interact with:

```java
// Get plugin instance
AIDungeonGenerator plugin = (AIDungeonGenerator) Bukkit.getPluginManager().getPlugin("AIDungeonGenerator");

// Access dungeon manager
DungeonManager dungeonManager = plugin.getDungeonManager();

// Get quests for a player
QuestSystem questSystem = plugin.getQuestSystem();
List<Quest> playerQuests = questSystem.getPlayerQuests(player.getUniqueId());
```

## Technical Details

### Project Structure
- **Algorithms**: Cellular automata, Markov chains, genetic optimization
- **Dungeon Management**: Storage, tracking, and world integration
- **Trap System**: Trigger detection and effect application
- **Monster System**: Custom mob spawning and equipment
- **Quest System**: Quest assignment, progress tracking, and rewards

### Performance Considerations
- Asynchronous generation to prevent server lag
- Chunk-based processing for large dungeons
- Caching of generated structures
- Configurable limits on concurrent generations

## Troubleshooting

### Common Issues
1. **Dungeons Not Generating**: Check world blacklist and distance settings
2. **Server Lag**: Lower concurrent generation limit or disable async
3. **Monsters Not Spawning**: Check mob settings and enabled status
4. **Quests Not Working**: Ensure quest system is enabled in config

### Error Reporting
If you encounter bugs, please report them on the [[GitHub issues page](https://claude.ai/chat/4c0efa5c-b9bd-4f71-9512-ea6092cbba73#)](#) with:
1. Full server log
2. Plugin configuration
3. Steps to reproduce the issue

## Future Plans

Planned features for future updates:
1. Multi-level dungeons with connecting floors
2. Dungeon progression system with escalating difficulty
3. Custom loot tables and artifacts
4. Integration with other plugins like MCMMO and Towny

## Credits

Developed by UbivisMedia using AI algorithms for procedural generation.

# Quest System

## Overview

The Quest System adds RPG-like progression elements to the AI Dungeon Generator plugin. Players are assigned themed quests when entering dungeons, providing goals, direction, and rewards for dungeon exploration.

## Quest Types

The plugin supports three quest types, each offering different gameplay experiences:

### Kill Quests

Players must defeat a specific number of enemies or a dungeon boss.

**Example:** 
- *Boss Slayer*: Defeat the dungeon boss
- *Monster Hunter*: Defeat 15 zombies in the dungeon

Kill quests encourage combat and are generally the most straightforward. Boss kill quests are particularly challenging and rewarding.

### Collection Quests

Players must find and collect specific items placed throughout the dungeon.

**Example:**
- *Treasure Hunter*: Collect 3 lost artifacts (emeralds)
- *Arcane Collector*: Gather 5 magical essence crystals (amethyst shards)

Collection quests encourage thorough exploration of the dungeon, as quest items are placed in chests and hidden areas.

### Exploration Quests

Players must discover specific marked locations within the dungeon.

**Example:**
- *Dungeon Explorer*: Discover 2 hidden treasure chambers
- *Cartographer*: Map out 3 secret areas of the dungeon

Exploration quests have special markers (signs or glowing blocks) that players must find and interact with.

## Quest Mechanics

### Quest Assignment

Quests are automatically assigned when a player enters a dungeon:

1. The system checks if the player already has a quest for this dungeon
2. If not, it selects an appropriate quest based on the dungeon's biome and theme
3. The quest is assigned to the player with a notification
4. Quest-related items and markers are spawned in the dungeon

Players can have multiple quests from different dungeons simultaneously, up to a configurable maximum (default: 5).

### Quest Progress

Progress is tracked automatically as players complete objectives:

- Kill quests update when matching monsters are defeated
- Collection quests update when quest items are used (right-clicked)
- Exploration quests update when markers are discovered

Progress is saved between sessions and persists even if the player leaves the dungeon.

### Quest Completion

When all objectives are completed:

1. The player receives a completion notification
2. The quest is marked as completed
3. Rewards become available to claim

### Quest Rewards

Rewards can include:

- Items (configurable in the quest template)
- Experience points
- Custom command execution
- Custom messages

Rewards are claimed using the `/quests claim <id>` command.

## Commands

The quest system provides several commands for managing quests:

- `/quests` or `/quest` - Shows your active quests
- `/quests list` - Alternative command to list quests
- `/quests claim <id>` - Claim rewards for a completed quest
- `/quests abandon <id>` - Abandon a quest (progress will be lost)
- `/quests reload` - Reload the quest system (admin only)

## Configuration

### Main Quest Settings

```yaml
quests:
  enabled: true
  max_quests_per_player: 5
  show_claimed: false
```

- `enabled` - Turn the entire quest system on/off
- `max_quests_per_player` - Maximum number of quests a player can have simultaneously
- `show_claimed` - Whether to show claimed quests in the list command

### Quest Templates

```yaml
templates:
  boss_slayer:
    name: Boss Slayer
    description: Defeat the dungeon boss to claim your reward
    type: KILL
    required_amount: 1
    target_entity: BOSS
    reward_commands:
      - give %player% diamond 5
      - xp add %player% 500
    reward_messages:
      - You have defeated the dungeon boss!
      - The cursed spirits can now rest.
    reward_items:
      - DIAMOND:5
      - EXPERIENCE_BOTTLE:10
```

Each template defines:

- `name` - Display name of the quest
- `description` - Description shown to players
- `type` - Quest type (KILL, COLLECT, EXPLORE)
- `required_amount` - Number of objectives to complete
- `target_entity` - For KILL quests, the entity type to kill (or "BOSS" for boss mobs)
- `target_item` - For COLLECT quests, the item type to collect
- `reward_commands` - Commands to execute upon claiming rewards
- `reward_messages` - Messages to show when claiming rewards
- `reward_items` - Items to give as rewards (format: MATERIAL:amount)

### Biome-Specific Quests

```yaml
biome_quests:
  DESERT:
    - boss_slayer
    - treasure_hunter
  FOREST:
    - monster_hunter
    - dungeon_explorer
  default:
    - monster_hunter
    - boss_slayer
```

This section determines which quests can be assigned in which biomes. The `default` entry is used for biomes not explicitly listed.

## Technical Implementation

### Core Classes

- `QuestSystem`: Main handler class that manages quests
- `Quest`: Represents an individual quest assigned to a player
- `QuestTemplate`: Blueprint for creating quests
- `QuestType`: Enum defining the types of quests
- `QuestCommand`: Handles the quest commands

### Data Storage

Quest data is stored in the plugin's configuration file under the `quests.player_quests` section, with the following structure:

```yaml
quests:
  player_quests:
    player-uuid:
      quest-id:
        template_id: boss_slayer
        dungeon_id: world:123:456
        progress: 1
        completed: true
        reward_claimed: false
```

This allows quest progress to persist between server restarts.

### Integration Points

The quest system integrates with other plugin systems through:

1. **Player Movement**: Detects dungeon entry to assign quests
2. **Combat System**: Tracks monster kills for kill quests
3. **Interaction System**: Detects item usage and marker discovery
4. **Dungeon Generation**: Spawns quest items and markers in dungeons

## Examples

### Example Kill Quest

```yaml
templates:
  zombie_hunter:
    name: Zombie Hunter
    description: Cleanse the dungeon of the undead menace
    type: KILL
    required_amount: 10
    target_entity: ZOMBIE
    reward_commands:
      - give %player% gold_ingot 5
      - xp add %player% 200
    reward_messages:
      - You've purged the undead from this dungeon!
    reward_items:
      - GOLDEN_APPLE:1
```

### Example Collection Quest

```yaml
templates:
  lost_jewelry:
    name: Lost Jewelry
    description: Find the royal jewels scattered throughout the dungeon
    type: COLLECT
    required_amount: 4
    target_item: EMERALD
    reward_commands:
      - give %player% diamond 3
      - xp add %player% 250
    reward_messages:
      - You've recovered the royal jewels!
      - The kingdom will reward your service.
    reward_items:
      - GOLDEN_HELMET:1
      - DIAMOND:3
```

### Example Exploration Quest

```yaml
templates:
  ancient_knowledge:
    name: Ancient Knowledge
    description: Discover the forgotten knowledge chambers
    type: EXPLORE
    required_amount: 3
    reward_commands:
      - give %player% experience_bottle 10
      - xp add %player% 300
    reward_messages:
      - You've uncovered the ancient knowledge!
      - Your wisdom has increased.
    reward_items:
      - BOOK:5
      - ENCHANTED_BOOK:1
```

## Extending the Quest System

Developers can extend the quest system by:

1. **Adding New Quest Types**: Create a new QuestType enum value and implement handlers
2. **Creating Custom Rewards**: Extend the reward system with new types of rewards
3. **Adding Theme-Specific Quests**: Create quests that tie into specific dungeon themes

See the Developer API documentation for more information on extending the plugin.

# Dungeon Generation Algorithms

## Overview

The AI Dungeon Generator uses advanced AI algorithms to create unique, procedurally generated dungeons. This page explains the three core algorithms used in the generation process and how they work together to create compelling dungeons.

## Algorithm Components

The generation process combines three primary algorithms:

1. **Cellular Automata** - Creates organic, natural-looking room layouts
2. **Markov Chain Model** - Ensures theme coherence and logical room transitions
3. **Genetic Algorithm** - Optimizes layouts for playability, aesthetics, and challenge

Let's explore each of these in detail.

## Cellular Automata

### Purpose
Cellular automata create natural-looking cave systems and room layouts that avoid the artificial feel of traditional grid-based dungeon generators.

### How It Works

1. **Initialization**: The generator starts with a grid where each cell has a random chance to be a "room" or "wall"
2. **Rule Application**: For multiple iterations, each cell's state is updated based on neighboring cells
3. **Smoothing**: The results are smoothed to create coherent room structures

### Implementation Details

The plugin uses a modified Conway's Game of Life ruleset:

```java
private boolean[][] doSimulationStep(boolean[][] oldMap, int size) {
    boolean[][] newMap = new boolean[size][size];
    
    // Evaluate each cell in the grid
    for (int x = 0; x < size; x++) {
        for (int y = 0; y < size; y++) {
            // Count neighbors (including diagonals)
            int neighbors = countNeighbors(oldMap, x, y, size);
            
            // Apply cellular automata rules
            if (oldMap[x][y]) {
                // Currently a room
                newMap[x][y] = neighbors >= deathLimit;
            } else {
                // Currently empty
                newMap[x][y] = neighbors > birthLimit;
            }
        }
    }
    
    return newMap;
}
```

### Parameters

The cellular automata system can be tuned with several parameters:

- `initialFillPercent` - Initial percentage of cells that are rooms (default: 45%)
- `iterations` - Number of rule application cycles (default: 4)
- `birthLimit` - Min neighbors needed to create a new room (default: 4)
- `deathLimit` - Min neighbors needed to keep a room (default: 3)

### Results

This algorithm produces cave-like structures with natural-feeling room shapes and connections, avoiding the grid-like appearance of traditional room-and-corridor designs.

## Markov Chain Model

### Purpose

The Markov Chain model ensures that room types follow logical patterns and theme consistency, creating coherent dungeon layouts with proper progression.

### How It Works

1. **Transition Matrix**: The model uses a probability matrix that defines likely transitions between room types
2. **Room Type Assignment**: After the cellular automata creates the basic layout, the Markov Chain assigns specific room types
3. **Theme Coherence**: Ensures that room types make sense for the dungeon's theme and create a logical progression

### Implementation Details

The transition probability matrix determines which room types are likely to be adjacent:

```java
private void initializeTransitionProbabilities() {
    // For each source room type
    for (RoomType sourceType : RoomType.values()) {
        Map<RoomType, Double> transitions = new HashMap<>();
        transitionProbabilities.put(sourceType, transitions);
        
        // For each destination room type
        for (RoomType destType : RoomType.values()) {
            // Set default probabilities
            double probability = 0.0;
            
            if (sourceType == RoomType.EMPTY) {
                // Empty cells should stay empty
                probability = (destType == RoomType.EMPTY) ? 1.0 : 0.0;
            } else if (sourceType == RoomType.ENTRANCE) {
                // Entrance should connect to normal rooms
                probability = (destType == RoomType.NORMAL) ? 0.9 : 0.1;
            } else if (sourceType == RoomType.NORMAL) {
                // Normal rooms can connect to various types
                switch (destType) {
                    case NORMAL:
                        probability = 0.7;  // Most likely another normal room
                        break;
                    case TREASURE:
                        probability = 0.1;  // Sometimes treasure
                        break;
                    case TRAP:
                        probability = 0.15; // Sometimes traps
                        break;
                    case BOSS:
                        probability = 0.05; // Rarely boss rooms
                        break;
                    default:
                        probability = 0.0;  // Never others
                }
            } else if (sourceType.isSpecial()) {
                // Special rooms mostly connect back to normal rooms
                probability = (destType == RoomType.NORMAL) ? 0.9 : 0.1;
            }
            
            transitions.put(destType, probability);
        }
    }
}
```

### Parameters

The Markov Chain can be customized through:

- `transitionProbabilities` - Matrix of room type transition probabilities
- Room type distributions specific to dungeon themes

### Results

The Markov Chain creates logical room progressions that feel properly designed:
- Treasure rooms are appropriately rare
- Boss rooms are placed at logical endpoints
- Trap rooms are interspersed at appropriate intervals
- Special rooms are connected to normal rooms for proper flow

## Genetic Algorithm

### Purpose

The genetic algorithm optimizes dungeon layouts for playability, challenge balance, and aesthetic appeal, taking the raw output from the previous algorithms and refining it.

### How It Works

1. **Population**: Creates multiple variations of the dungeon layout
2. **Fitness Evaluation**: Evaluates each layout based on various criteria
3. **Selection**: Chooses the best layouts for "breeding"
4. **Crossover & Mutation**: Combines and modifies layouts to create new variations
5. **Evolution**: Repeats the process for multiple generations to optimize

### Implementation Details

The genetic algorithm evaluates dungeons based on multiple fitness criteria:

```java
void calculateFitness() {
    double score = 0.0;
    
    // 1. Connectivity - reward well-connected layouts
    score += evaluateConnectivity() * 0.4;
    
    // 2. Room distribution - reward good room type distribution
    score += evaluateRoomDistribution() * 0.3;
    
    // 3. Aesthetics - reward interesting shapes
    score += evaluateAesthetics() * 0.2;
    
    // 4. Challenge balance - reward good difficulty progression
    score += evaluateChallenge() * 0.1;
    
    this.fitness = score;
}
```

### Fitness Criteria

The algorithm evaluates layouts on four main criteria:

1. **Connectivity**: How well rooms are connected and accessible from the entrance
   ```java
   private double evaluateConnectivity() {
       // Count accessible rooms using flood fill
       boolean[][] visited = new boolean[size][size];
       int accessibleRooms = floodFill(entranceX, entranceY, visited);
       
       // Calculate percentage of accessible rooms
       int totalRooms = countTotalRooms();
       return (double) accessibleRooms / totalRooms;
   }
   ```

2. **Room Distribution**: Proper mix of room types (normal, treasure, trap, boss)
   ```java
   private double evaluateRoomDistribution() {
       // Count room types
       int normalRooms = countRoomsByType(RoomType.NORMAL);
       int treasureRooms = countRoomsByType(RoomType.TREASURE);
       int trapRooms = countRoomsByType(RoomType.TRAP);
       int bossRooms = countRoomsByType(RoomType.BOSS);
       
       // Calculate ideal distributions and score
       // [calculation logic...]
       
       return distributionScore;
   }
   ```

3. **Aesthetics**: Interesting and varied room shapes and layouts
   ```java
   private double evaluateAesthetics() {
       // Count different room shapes/clusters
       int shapes = countRoomShapes();
       
       // Score based on variety
       return calculateShapeScore(shapes);
   }
   ```

4. **Challenge Balance**: Proper difficulty progression with boss placement
   ```java
   private double evaluateChallenge() {
       // Boss distance from entrance
       double bossDistanceScore = evaluateBossDistance();
       
       // Trap distribution
       double trapDistributionScore = evaluateTrapDistribution();
       
       return bossDistanceScore * 0.6 + trapDistributionScore * 0.4;
   }
   ```

### Parameters

The genetic optimization can be tuned with:

- `populationSize` - Number of layout variations per generation (default: 10)
- `generations` - Number of evolution cycles (default: varies by dungeon size)
- `mutationRate` - Chance of random changes (default: 0.2)
- `crossoverRate` - Rate of breeding between layouts (default: 0.7)

### Results

The genetic algorithm refines dungeons to ensure they are:
- Fully connected with no isolated rooms
- Well-balanced with proper room type distribution
- Aesthetically interesting with varied layouts
- Properly challenging with good progression

## Combined Process

The complete generation process flows as follows:

1. **Initial Layout**: Cellular automata creates the basic room structure
2. **Room Type Assignment**: Markov Chain assigns room types and ensures theme coherence
3. **Layout Optimization**: Genetic algorithm refines the dungeon for playability and balance
4. **World Generation**: The optimized layout is translated into actual Minecraft blocks
5. **Feature Placement**: Traps, monsters, treasures, and quest markers are placed in appropriate locations

## Advanced Configuration

Advanced users can fine-tune the algorithms through the config.yml file:

```yaml
generation:
  algorithm:
    room-size: 
      min: 5
      max: 15
    corridor-length:
      min: 3
      max: 10
    dungeon-size:
      small: 25
      medium: 40
      large: 60
    optimization-generations: 10
    cellular-automata:
      initial-fill: 45
      iterations: 4
      birth-limit: 4
      death-limit: 3
    markov:
      enforce-boss-room: true
      min-treasure-rooms: 2
      max-trap-density: 0.15
    genetic:
      population-size: 10
      mutation-rate: 0.2
      crossover-rate: 0.7
```

## Technical Details

### Asynchronous Generation

To prevent server lag, the generation process runs asynchronously:

```java
private void processGenerationTaskAsync(GenerationTask task) {
    Bukkit.getScheduler().runTaskAsynchronously(plugin, () -> {
        try {
            // Generate dungeon layout asynchronously
            DungeonLayout layout = dungeonGenerator.generateDungeonAsync(task.getArea());
            
            // Schedule synchronous placement in world
            Bukkit.getScheduler().runTask(plugin, () -> {
                placeDungeonInWorld(layout, task.getArea());
                // [additional processing...]
            });
        } catch (Exception e) {
            plugin.getLogger().severe("Error generating dungeon: " + e.getMessage());
            // [error handling...]
        }
    });
}
```

### Runtime Complexity

- Cellular Automata: O(n² * i) where n is dungeon size and i is iterations
- Markov Chain: O(n²) for room type assignment
- Genetic Algorithm: O(p * g * n²) where p is population size and g is generations

### Memory Usage

The algorithms are designed to be memory-efficient, with a typical dungeon requiring:
- ~250KB for grid representation
- ~1-2MB during genetic optimization
- ~500KB for the final layout

# Trap and Monster Systems

## Trap System

The trap system adds danger and excitement to dungeons with a variety of trap types, each offering unique mechanics and challenges for players to overcome.

### Trap Types

The plugin includes eight distinct trap types:

#### 1. Arrow Traps
- **Effect**: Fires arrows at players, dealing damage and applying knockback
- **Trigger**: Pressure plates, tripwires
- **Visual**: Arrow particles, sound effects
- **Damage**: 4.0 hearts (configurable)

#### 2. Pit Traps
- **Effect**: Floor collapses, dropping players into a dangerous pit with cobwebs and pointed dripstone
- **Trigger**: Pressure plates, hidden triggers in floor
- **Duration**: The pit restores after 15 seconds (if no players are inside)
- **Customization**: Pit depth and hazards are configurable

#### 3. Lava Traps
- **Effect**: Temporarily floods an area with lava
- **Trigger**: Pressure plates, tripwires, buttons
- **Duration**: Lava disappears after 10 seconds
- **Visual**: Lava particles, popping sounds

#### 4. Poison Gas Traps
- **Effect**: Releases poison gas that applies Poison II and Nausea effects
- **Trigger**: Pressure plates, hidden triggers
- **Area**: Affects all players within a 3-block radius
- **Duration**: Poison lasts 10 seconds, nausea 15 seconds

#### 5. Cave-In Traps
- **Effect**: Ceiling collapses, dropping gravel blocks and dealing damage
- **Trigger**: Pressure plates, tripwires
- **Damage**: 6.0 hearts (configurable)
- **Side Effects**: Applies Slowness III for 5 seconds
- **Duration**: Blocks restore after 30 seconds

#### 6. Flame Jet Traps
- **Effect**: Shoots jets of flame, setting players on fire
- **Trigger**: Pressure plates, hidden floor triggers
- **Duration**: Fire lasts 5 seconds, jets appear for 5 seconds
- **Visual**: Flame particles, blaze sounds

#### 7. Teleporter Traps
- **Effect**: Randomly teleports players to another part of the dungeon
- **Trigger**: Pressure plates, hidden triggers
- **Visual**: Portal particles, enderman teleport sounds
- **Side Effects**: Applies Blindness and Nausea before teleporting

#### 8. Freezing Traps
- **Effect**: Creates ice and snow, applies extreme slowness
- **Trigger**: Pressure plates, hidden floor triggers
- **Duration**: Ice melts after 20 seconds, effects last 10 seconds
- **Side Effects**: Applies Slowness IV and Mining Fatigue III

### Trap Configuration

Traps can be configured in the config.yml file:

```yaml
traps:
  enabled: true
  cooldown: 60
  difficulty: 
    easy: 0.3   # 30% damage multiplier
    normal: 1.0 # normal damage
    hard: 1.5   # 50% more damage
  types:
    ARROW:
      enabled: true
      damage: 4.0
    PIT:
      enabled: true
      depth: 4
      restore-time: 15
    # Other trap configurations...
```

### Trap Implementation

Traps use a sophisticated detection and triggering system:

1. **Trap Detection**: Monitors player movements and interactions
```java
@EventHandler
public void onPlayerMove(PlayerMoveEvent event) {
    // Skip if only head rotation changed
    if (event.getFrom().getBlockX() == event.getTo().getBlockX() 
            && event.getFrom().getBlockY() == event.getTo().getBlockY()
            && event.getFrom().getBlockZ() == event.getTo().getBlockZ()) {
        return;
    }
    
    Player player = event.getPlayer();
    Location location = player.getLocation();
    Block block = location.getBlock();
    
    // Check if player is standing on a pressure plate
    if (isPressurePlate(block.getRelative(BlockFace.DOWN).getType())) {
        // Check if this is in a dungeon
        if (isInDungeon(location)) {
            // Check cooldown
            if (!hasBeenTriggeredRecently(location)) {
                // Trigger trap
                triggerRandomTrap(player, location);
            }
        }
    }
}
```

2. **Cooldown System**: Prevents trap spam
```java
private boolean hasBeenTriggeredRecently(Location location) {
    // Round location to block center
    Location blockLoc = location.getBlock().getLocation().add(0.5, 0, 0.5);
    
    // Check if in cache and not expired
    if (triggeredTraps.containsKey(blockLoc)) {
        long triggerTime = triggeredTraps.get(blockLoc);
        if (System.currentTimeMillis() - triggerTime < TRAP_COOLDOWN) {
            return true;
        }
    }
    
    // Mark as triggered
    triggeredTraps.put(blockLoc, System.currentTimeMillis());
    return false;
}
```

3. **Theme-Specific Traps**: Different dungeon themes use different trap types
```java
private List<TrapType> getTrapsForArea(BiomeArea area) {
    DungeonData dungeonData = plugin.getDungeonManager().getDungeon(area);
    List<TrapType> trapTypes = new ArrayList<>();
    
    if (dungeonData == null) {
        // Default traps if dungeon data not found
        trapTypes.add(TrapType.ARROW);
        trapTypes.add(TrapType.PIT);
        return trapTypes;
    }
    
    // Get theme name
    String themeName = dungeonData.getTheme().getName();
    
    // Get trap list from config
    List<String> trapNames = plugin.getConfig().getStringList("themes." + themeName + ".traps");
    
    // ...
}
```

4. **Hidden Traps**: Random chance for traps on certain floor types
```java
// Check for hidden floor traps
Material standingOn = location.getBlock().getRelative(BlockFace.DOWN).getType();
if ((standingOn == Material.STONE_BRICKS || standingOn == Material.CRACKED_STONE_BRICKS) 
        && random.nextInt(100) < 5) {
    
    // 5% chance to trigger hidden trap
    if (isInDungeon(location) && !hasBeenTriggeredRecently(location)) {
        triggerHiddenTrap(player, location);
    }
}
```

### Custom Traps for Map Creators

Server administrators and map creators can create custom trap locations:

```java
// Register a custom trap
public boolean registerCustomTrap(Location location, TrapType trapType) {
    if (!isInDungeon(location)) {
        return false;
    }
    
    // Store trap info in config
    String key = location.getWorld().getName() + "." + 
                location.getBlockX() + "." + 
                location.getBlockY() + "." + 
                location.getBlockZ();
    
    plugin.getConfig().set("custom_traps." + key, trapType.name());
    plugin.saveConfig();
    
    return true;
}
```

## Monster System

The Monster System populates dungeons with appropriately themed enemies, including special elite monsters and dungeon bosses.

### Monster Features

The system includes:

1. **Theme-Appropriate Spawners**
   - Each dungeon theme has its own set of appropriate monster types
   - Spawners are automatically configured when placed in dungeons

2. **Custom Equipment**
   - Monsters spawn with appropriate weapons and armor
   - Equipment quality varies based on difficulty and monster type

3. **Elite Monsters**
   - 10% chance for monsters to spawn as "elite" variants
   - Elite monsters have:
     - Double health
     - 50% more damage
     - Special effects (like fire resistance)
     - Better equipment with enchantments
     - Custom names with special prefixes
     - Improved drops

4. **Dungeon Bosses**
   - Special tagged monsters in boss rooms
   - Significantly stronger than regular monsters
   - Special loot tables with guaranteed rare drops
   - Tied to the quest system for boss-slaying quests

### Monster Configuration

The monster system can be configured in config.yml:

```yaml
mobs:
  enabled: true
  difficulty-multiplier: 1.0
  elite:
    chance: 0.1
    health-multiplier: 2.0
    damage-multiplier: 1.5
    drop-multiplier: 2.0
  equipment:
    enabled: true
    drop-chance: 0.03
    elite-drop-chance: 0.08
```

### Biome-Specific Monster Types

Each dungeon theme has appropriate monster types:

```yaml
# Internally defined monster types per theme
PYRAMID:
  - HUSK
  - SKELETON
  - CAVE_SPIDER
  - SILVERFISH
  
RUINS:
  - ZOMBIE
  - SKELETON
  - SPIDER
  - CREEPER
  
MINESHAFT:
  - CAVE_SPIDER
  - ZOMBIE
  - SILVERFISH
  - BAT
```

### Equipment System

Monsters receive appropriate equipment based on type and difficulty:

```java
private void equipMob(LivingEntity entity, boolean isElite) {
    // Skip if entity is dead or removed
    if (entity == null || entity.isDead() || !entity.isValid()) {
        return;
    }
    
    // Only equip certain mob types
    if (!(entity instanceof Zombie || entity instanceof Skeleton || 
          entity instanceof PigZombie || entity instanceof Wither || 
          entity instanceof WitherSkeleton || entity instanceof Stray ||
          entity instanceof Husk || entity instanceof Drowned)) {
        return;
    }
    
    // Chance for armor
    double armorChance = isElite ? 1.0 : 0.7;
    
    // Armor material
    Material[] armorMaterials;
    if (isElite) {
        armorMaterials = new Material[]{
            Material.DIAMOND_HELMET, Material.DIAMOND_CHESTPLATE, 
            Material.DIAMOND_LEGGINGS, Material.DIAMOND_BOOTS
        };
    } else {
        // Get random armor set
        Material[][] armorSets = {
            {Material.LEATHER_HELMET, Material.LEATHER_CHESTPLATE, Material.LEATHER_LEGGINGS, Material.LEATHER_BOOTS},
            {Material.CHAINMAIL_HELMET, Material.CHAINMAIL_CHESTPLATE, Material.CHAINMAIL_LEGGINGS, Material.CHAINMAIL_BOOTS},
            {Material.IRON_HELMET, Material.IRON_CHESTPLATE, Material.IRON_LEGGINGS, Material.IRON_BOOTS},
            {Material.GOLDEN_HELMET, Material.GOLDEN_CHESTPLATE, Material.GOLDEN_LEGGINGS, Material.GOLDEN_BOOTS}
        };
        
        armorMaterials = armorSets[random.nextInt(armorSets.length)];
    }
    
    // Add armor and weapons
    // ...
}
```

### Elite Monster Creation

Elite monsters receive special treatment:

```java
private void markAsEliteMob(LivingEntity entity) {
    PersistentDataContainer container = entity.getPersistentDataContainer();
    container.set(eliteMobKey, PersistentDataType.BYTE, (byte) 1);
    
    // Give it a name
    entity.setCustomName(getEliteName(entity));
    entity.setCustomNameVisible(true);
    
    // Increase health
    double baseHealth = entity.getAttribute(Attribute.GENERIC_MAX_HEALTH).getBaseValue();
    entity.getAttribute(Attribute.GENERIC_MAX_HEALTH).setBaseValue(baseHealth * 2);
    entity.setHealth(baseHealth * 2);
    
    // Increase damage
    if (entity.getAttribute(Attribute.GENERIC_ATTACK_DAMAGE) != null) {
        double baseDamage = entity.getAttribute(Attribute.GENERIC_ATTACK_DAMAGE).getBaseValue();
        entity.getAttribute(Attribute.GENERIC_ATTACK_DAMAGE).setBaseValue(baseDamage * 1.5);
    }
    
    // Add effects
    entity.addPotionEffect(new PotionEffect(PotionEffectType.FIRE_RESISTANCE, Integer.MAX_VALUE, 0));
    
    // 30% chance for regeneration
    if (random.nextDouble() < 0.3) {
        entity.addPotionEffect(new PotionEffect(PotionEffectType.REGENERATION, Integer.MAX_VALUE, 0));
    }
    
    // Add better equipment
    equipMob(entity, true);
}
```

### Enhanced Drops

The system provides improved drops for dungeon monsters:

```java
private void increaseMobDrops(EntityDeathEvent event) {
    // Increase XP
    event.setDroppedExp(event.getDroppedExp() * 2);
    
    // 30% chance for additional common drops
    if (random.nextDouble() < 0.3) {
        // Add common drops based on mob type
        EntityType type = event.getEntityType();
        
        switch (type) {
            case ZOMBIE:
            case HUSK:
            case DROWNED:
                event.getDrops().add(new ItemStack(Material.ROTTEN_FLESH, 1 + random.nextInt(3)));
                if (random.nextDouble() < 0.1) event.getDrops().add(new ItemStack(Material.IRON_INGOT));
                break;
                
            // Other mob types...
        }
    }
}

private void addEliteMobDrops(EntityDeathEvent event) {
    // Guaranteed rare drop
    Material[] rareMaterials = {
        Material.DIAMOND, Material.EMERALD, Material.GOLD_INGOT, 
        Material.EXPERIENCE_BOTTLE, Material.ENDER_PEARL
    };
    
    event.getDrops().add(new ItemStack(rareMaterials[random.nextInt(rareMaterials.length)], 1 + random.nextInt(2)));
    
    // Chance for enchanted book
    if (random.nextDouble() < 0.3) {
        ItemStack book = new ItemStack(Material.ENCHANTED_BOOK);
        addRandomEnchantments(book, true);
        event.getDrops().add(book);
    }
    
    // Increase XP further
    event.setDroppedExp(event.getDroppedExp() * 2); // 4x normal mob XP
}
```

### Integration with Quest System

The monster system integrates with the quest system for kill quests:

```java
@EventHandler
public void onEntityDeath(EntityDeathEvent event) {
    // Check if killed by a player
    if (event.getEntity().getKiller() == null) {
        return;
    }
    
    Player player = event.getEntity().getKiller();
    Entity entity = event.getEntity();
    
    // Check if entity has boss tag
    boolean isBoss = false;
    PersistentDataContainer container = entity.getPersistentDataContainer();
    if (container.has(new NamespacedKey(plugin, "dungeon_boss"), PersistentDataType.BYTE)) {
        isBoss = true;
    }
    
    // Process kill quest
    if (isBoss) {
        questSystem.processQuestProgress(player, QuestType.KILL, "BOSS");
    } else {
        questSystem.processQuestProgress(player, QuestType.KILL, entity.getType().name());
    }
}
```

## Interaction Between Systems

The trap and monster systems work together to create a challenging dungeon experience:

- **Difficulty Scaling**: Both systems scale based on dungeon theme and configured difficulty
- **Spatial Awareness**: Traps and monsters are placed according to dungeon layout
- **Quest Integration**: Both systems tie into the quest system for objectives
- **Theme Coherence**: Both adapt to match the aesthetic of the dungeon theme

This combination creates a dynamic, challenging experience that encourages careful exploration and combat strategy.