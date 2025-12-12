# Configuration Guide

Complete configuration reference for Immaculate SMP.

---

## Configuration Files

All configuration files are located in `plugins/ImmaculateSMP/`

### Main Configuration Files
- `config.yml` - Core plugin settings
- `features.yml` - Feature toggles and basic settings

### Feature Configuration Files
Located in `plugins/ImmaculateSMP/features/`:
- `auction.yml` - Auction house settings
- `combat.yml` - Combat timer configuration
- `duel.yml` - Duel system settings
- `faction.yml` - Faction limits and rules
- `home.yml` - Home limits per rank
- `rtp.yml` - Random teleport settings
- `sell.yml` - Item sell prices
- `shardshop.yml` - Shard shop items and prices
- `shop.yml` - Main shop items and prices
- `spawn.yml` - Spawn location
- `tpa.yml` - TPA request settings
- `trade.yml` - Trading system settings
- `afk.yml` - AFK zone settings

### Advanced Configuration Files
- `duels.yml` - Duel arena definitions
- `crates/` - Individual crate configurations
- `kits/` - Individual kit configurations
- `events/` - Event template definitions

---

## config.yml

Main plugin configuration file.

```yaml
# ================================================
# Immaculate SMP - Main Configuration
# Version: 0.9.0 BETA
# ================================================

# Plugin Settings
plugin:
  # Enable debug messages in console
  debug: false
  
  # Auto-save interval in minutes
  auto-save-interval: 5
  
  # Language file (future feature)
  language: en_US

# Database Configuration
database:
  # Database type: SQLITE or MYSQL
  type: SQLITE
  
  # SQLite Settings (if type is SQLITE)
  sqlite:
    filename: data.db
  
  # MySQL Settings (if type is MYSQL)
  mysql:
    host: localhost
    port: 3306
    database: immaculate_smp
    username: root
    password: password
    # Connection pool settings
    pool:
      maximum-pool-size: 10
      minimum-idle: 2
      connection-timeout: 30000

# Economy Settings
economy:
  # Starting balances for new players
  starting-money: 1000
  starting-shards: 0
  
  # Money formatting
  format:
    # Use suffixes (K, M, B)
    use-suffixes: true
    # Decimal places
    decimals: 2
  
  # Vault integration
  vault:
    enabled: true
    # Use Vault as primary economy
    primary: false

# Teleportation Settings
teleportation:
  # Stand-still duration before teleport (seconds)
  delay: 3
  
  # Cancel teleport if player takes damage
  cancel-on-damage: true
  
  # Cancel teleport if player moves
  cancel-on-move: true
  
  # Cooldown between teleports (seconds)
  cooldown: 5

# Combat Settings
combat:
  # Combat timer duration (seconds)
  timer-duration: 20
  
  # Actions blocked during combat
  blocked-actions:
    teleportation: true
    trading: true
    selling: true
    enderchest: true
    commands:
      - "/spawn"
      - "/home"
      - "/tpa"
      - "/rtp"

# Cross-Server Settings (BungeeCord/Velocity)
cross-server:
  # Enable cross-server features
  enabled: false
  
  # Unique server identifier
  server-name: lobby
  
  # Plugin messaging channel
  channel: immaculate:main

# Performance Settings
performance:
  # Cache player data in memory
  cache-player-data: true
  
  # Cache duration (minutes)
  cache-duration: 30
  
  # Async database operations
  async-database: true
  
  # Batch save operations
  batch-saves: true

# Feature Toggles (Quick disable)
features:
  economy: true
  factions: true
  teleportation: true
  pvp: true
  events: true
  crates: true
  kits: true
  utilities: true
  cosmetics: true
```

---

## features.yml

Feature-specific toggles and settings.

```yaml
# ================================================
# Feature Configuration
# Enable or disable specific features
# ================================================

features:
  # Economy Features
  trade:
    enabled: true
    request-timeout: 60
  
  auction:
    enabled: true
    listing-duration: 604800  # 7 days in seconds
  
  shop:
    enabled: true
  
  shardshop:
    enabled: true
  
  sell:
    enabled: true
  
  # Faction Features
  faction:
    enabled: true
    max-members: 50
    war-duration: 1209600  # 14 days
  
  # Teleportation Features
  home:
    enabled: true
  
  tpa:
    enabled: true
  
  rtp:
    enabled: true
    border-size: 10000
  
  spawn:
    enabled: true
  
  afk:
    enabled: true
  
  # PvP Features
  duel:
    enabled: true
  
  combat:
    enabled: true
  
  # Event Features
  events:
    enabled: true
    multi-world: false
    cross-server: false
  
  # Crate Features
  crates:
    enabled: true
    hologram-plugin: decentholograms
  
  # Kit Features
  kits:
    enabled: true
  
  # Utility Features
  settings:
    enabled: true
  
  stats:
    enabled: true
  
  index:
    enabled: true
  
  portable-stations:
    enabled: true
  
  # Cosmetic Features
  cosmetics:
    enabled: true
```

---

## Feature Configurations

### auction.yml

```yaml
# Auction House Configuration

# Maximum listing duration (seconds)
max-duration: 604800  # 7 days

# Minimum price
min-price: 1

# Maximum price
max-price: 1000000000

# Listing fee percentage
listing-fee: 0.05  # 5%

# Default listing slots by permission
listing-limits:
  default: 5
  diamond: 6
  netherite: 8

# GUI Settings
gui:
  size: 54
  title: "Auction House"
  
  # Item display
  items-per-page: 45
```

### combat.yml

```yaml
# Combat Timer Configuration

# Timer duration (seconds)
duration: 20

# Enable PvP logging protection
pvp-logging:
  enabled: true
  # Clear inventory on logout during combat
  clear-inventory: true

# Blocked commands during combat
blocked-commands:
  - "/spawn"
  - "/home"
  - "/tpa"
  - "/rtp"
  - "/trade"
  - "/sell"
  - "/ec"
  - "/enderchest"
  - "/mend"

# Combat notifications
notifications:
  enter-combat: "&cYou are now in combat! Do not log out!"
  exit-combat: "&aYou are no longer in combat."
  action-blocked: "&cYou cannot do that while in combat!"
```

### faction.yml

```yaml
# Faction System Configuration

# Member limits
max-members: 50

# War settings
war:
  # Maximum war duration (seconds)
  max-duration: 1209600  # 14 days
  
  # Cooldown between wars (seconds)
  cooldown: 86400  # 1 day
  
  # Score changes
  kill-points: 2
  death-points: -1

# Alliance settings
alliance:
  max-allies: 3

# Faction chest
chest:
  # Cost in shards
  cost: 100
  # Chest size (rows)
  rows: 6

# Faction home
home:
  # Cost in shards
  cost: 1000
  
  # Cooldown (seconds)
  cooldown: 300  # 5 minutes
```

### home.yml

```yaml
# Home System Configuration

# Home limits by permission
# Permission format: immaculate.home.limit.<number>
limits:
  default: 2
  vip: 5
  premium: 10

# Teleport delay (seconds)
delay: 3

# Cooldown between home teleports (seconds)
cooldown: 5

# Allow homes in specific dimensions
dimensions:
  overworld: true
  nether: true
  end: true
```

### rtp.yml

```yaml
# Random Teleport Configuration

# World border size
border-size: 10000

# Minimum distance from spawn
min-distance: 1000

# Maximum distance from spawn
max-distance: 10000

# Cooldown (seconds)
cooldown: 300  # 5 minutes

# Maximum attempts to find safe location
max-attempts: 10

# Avoid dangerous locations
avoid:
  lava: true
  water: false
  void: true
  
# Dimension-specific settings
dimensions:
  overworld:
    enabled: true
    border-size: 10000
  
  nether:
    enabled: true
    border-size: 5000
  
  end:
    enabled: true
    border-size: 5000
```

### shop.yml

```yaml
# Main Shop Configuration

# Shop items with buy/sell prices
items:
  # Format:
  # material:
  #   buy-price: <amount>
  #   sell-price: <amount>
  #   display-name: "<name>"
  
  DIAMOND:
    buy-price: 100
    sell-price: 75
    display-name: "&bDiamond"
  
  NETHERITE_INGOT:
    buy-price: 1000
    sell-price: 750
    display-name: "&8Netherite Ingot"
  
  # Add more items...

# GUI Settings
gui:
  title: "Shop"
  rows: 6
```

### shardshop.yml

```yaml
# Shard Shop Configuration

items:
  player-signature:
    cost: 75
    display-name: "&dPlayer Signature"
    description:
      - "&7Sign items with your name"
      - "&7in an anvil"
  
  faction-home:
    cost: 1000
    display-name: "&6Faction Home"
    description:
      - "&7Unlock faction home feature"
      - "&7for your faction"
  
  faction-chest:
    cost: 100
    display-name: "&6Faction Chest"
    description:
      - "&7Shared faction storage"
      - "&7Double chest size"
  
  # Crate Keys
  spawner-crate-key:
    cost: 500
    display-name: "&aSpawner Crate Key"
  
  pvp-crate-key:
    cost: 525
    display-name: "&cPvP Crate Key"
  
  lotus-crate-key:
    cost: 550
    display-name: "&dLotus Crate Key"

gui:
  title: "Shard Shop"
  rows: 6
```

---

## Advanced Configurations

### duels.yml

Define duel arena locations.

```yaml
# Duel Arena Definitions

arena1:
  # World name
  world: world
  
  # Arena boundaries
  pos1:
    x: 0
    y: 64
    z: 0
  pos2:
    x: 50
    y: 100
    z: 50
  
  # Spawn points
  spawn1:
    x: 10
    y: 65
    z: 25
    yaw: 90
    pitch: 0
  
  spawn2:
    x: 40
    y: 65
    z: 25
    yaw: -90
    pitch: 0

# Add more arenas...
arena2:
  world: world
  pos1:
    x: 100
    y: 64
    z: 0
  pos2:
    x: 150
    y: 100
    z: 50
  spawn1:
    x: 110
    y: 65
    z: 25
    yaw: 90
    pitch: 0
  spawn2:
    x: 140
    y: 65
    z: 25
    yaw: -90
    pitch: 0
```

---

## Configuration Tips

### Performance Optimization

1. **Use MySQL for production:**
   ```yaml
   database:
     type: MYSQL
   ```

2. **Enable caching:**
   ```yaml
   performance:
     cache-player-data: true
     async-database: true
   ```

3. **Disable unused features:**
   ```yaml
   features:
     cosmetics: false  # If not using
   ```

### Security

1. **Protect sensitive data:**
   - Keep `config.yml` out of version control
   - Use strong MySQL passwords
   - Restrict file permissions

2. **Combat logging:**
   ```yaml
   combat:
     pvp-logging:
       enabled: true
       clear-inventory: true
   ```

### Multi-Server Setup

1. **Enable cross-server:**
   ```yaml
   cross-server:
     enabled: true
     server-name: survival1  # Unique per server
   ```

2. **Use shared MySQL:**
   - Configure same database on all servers
   - Data syncs automatically

---

## Reloading Configuration

After editing configuration files:

```
/immaculate reload
```

This reloads:
- All YAML configurations
- Feature settings
- Shop/prices
- Permissions (if changed)

**Note:** Some changes may require a full server restart.

---

## See Also

- [Installation Guide](Installation.md)
- [Feature Setup Guides](guides/Setup-Guide.md)
- [Commands Reference](Commands.md)

