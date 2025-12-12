# Initial Setup Guide

Complete step-by-step guide for setting up Immaculate SMP for the first time.

---

## Prerequisites

Before beginning, ensure you have:
- Minecraft 1.21.x server (Paper/Purpur recommended)
- Java 21 or higher
- Server access (SSH/FTP)
- Basic server administration knowledge

---

## Installation Steps

### Step 1: Download and Install

1. Download `ImmaculateSMP-0.9.0-BETA.jar`
2. Stop your server
3. Place JAR in `plugins/` folder
4. Start server
5. Wait for plugin to generate files

**Expected Console Output:**
```
[ImmaculateSMP] Enabling Immaculate SMP v0.9.0-BETA
[ImmaculateSMP] Database connection established successfully
[ImmaculateSMP] Loaded X features
[ImmaculateSMP] Immaculate SMP enabled successfully!
```

### Step 2: Initial Configuration

Navigate to `plugins/ImmaculateSMP/` and you'll find:
```
ImmaculateSMP/
├── config.yml
├── features.yml
├── features/
│   ├── auction.yml
│   ├── combat.yml
│   ├── faction.yml
│   └── ... (more configs)
├── duels.yml
└── data.db
```

---

## Basic Configuration

### 1. Set Spawn Location

In-game, go to your desired spawn and run:
```
/spawn set
```

This sets the server spawn point for `/spawn` command.

### 2. Configure Economy

Edit `config.yml`:

```yaml
economy:
  starting-money: 1000      # Starting money for new players
  starting-shards: 0        # Starting shards
  
  format:
    use-suffixes: true      # 1000 = 1K, 1000000 = 1M
    decimals: 2             # Decimal places
```

### 3. Configure Database (Optional)

**For MySQL** (recommended for production):

Edit `config.yml`:
```yaml
database:
  type: MYSQL
  mysql:
    host: localhost
    port: 3306
    database: immaculate_smp
    username: your_username
    password: your_password
```

Restart server after changing database type.

### 4. Configure Home Limits

Edit `features/home.yml`:

```yaml
limits:
  default: 2      # Default players
  vip: 5          # VIP rank
  premium: 10     # Premium rank
```

### 5. Enable/Disable Features

Edit `features.yml` to toggle features:

```yaml
features:
  trade: true
  auction: true
  faction: true
  duel: true
  events: true
  crates: true
  kits: true
  utilities: true
  cosmetics: true
```

Disable unused features to improve performance.

---

## Permission Setup

### Using LuckPerms (Recommended)

1. **Install LuckPerms** if not already installed

2. **Setup default group:**
```
/lp group default permission set immaculate.economy true
/lp group default permission set immaculate.faction true
/lp group default permission set immaculate.teleport true
/lp group default permission set immaculate.home.limit.2 true
```

3. **Setup VIP group:**
```
/lp creategroup vip
/lp group vip parent add default
/lp group vip permission set immaculate.home.limit.5 true
/lp group vip permission set immaculate.auction.limit.6 true
/lp group vip permission set immaculate.kit.vip true
```

4. **Setup Premium group:**
```
/lp creategroup premium
/lp group premium parent add vip
/lp group premium permission set immaculate.home.limit.10 true
/lp group premium permission set immaculate.auction.limit.8 true
/lp group premium permission set immaculate.kit.premium true
```

5. **Setup Admin group:**
```
/lp creategroup admin
/lp group admin permission set immaculate.admin true
```

---

## Shop Configuration

### 1. Configure Shop Prices

Edit `features/shop.yml`:

```yaml
items:
  DIAMOND:
    buy-price: 100
    sell-price: 75
    display-name: "&bDiamond"
  
  NETHERITE_INGOT:
    buy-price: 1000
    sell-price: 750
    display-name: "&8Netherite Ingot"
  
  # Add more items...
```

**Tips:**
- Sell price typically 50-75% of buy price
- Balance prices with server economy
- Test prices before going live

### 2. Configure Shard Shop

Edit `features/shardshop.yml`:

```yaml
items:
  faction-home:
    cost: 1000
    display-name: "&6Faction Home"
    description:
      - "&7Unlock faction home feature"
  
  spawner-crate-key:
    cost: 500
    display-name: "&aSpawner Crate Key"
```

---

## Faction Setup

### 1. Configure Faction Limits

Edit `features/faction.yml`:

```yaml
max-members: 50

war:
  max-duration: 1209600  # 14 days
  cooldown: 86400         # 1 day
  kill-points: 2
  death-points: -1

faction-chest:
  cost: 100  # Shards

faction-home:
  cost: 1000  # Shards
```

### 2. Test Faction Creation

In-game:
```
/faction create TestFaction
/faction invite <player>
```

---

## Teleportation Setup

### 1. Configure RTP

Edit `features/rtp.yml`:

```yaml
border-size: 10000
min-distance: 1000
max-distance: 10000
cooldown: 300  # 5 minutes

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

### 2. Set AFK Zone

Go to AFK zone location and run:
```
/afk set
```

### 3. Test Teleportation

```
/sethome 1
/home 1
/rtp
/spawn
```

---

## PvP & Combat Setup

### 1. Configure Combat Timer

Edit `features/combat.yml`:

```yaml
duration: 20  # 20 seconds

pvp-logging:
  enabled: true
  clear-inventory: true

blocked-commands:
  - "/spawn"
  - "/home"
  - "/tpa"
```

### 2. Setup Duel Arenas

Edit `duels.yml` to add arena locations:

```yaml
arena1:
  world: world
  pos1:
    x: 0
    y: 64
    z: 0
  pos2:
    x: 50
    y: 100
    z: 50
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
```

Build arena at these coordinates.

---

## Create Default Kits

### 1. Starter Kit
```
/createkit starter "Starter Kit"
```

Add items through kit editor:
- Chainmail armor
- Stone tools
- Food

### 2. VIP Kit
```
/createkit vip "VIP Kit"
```

Set permission: `immaculate.kit.vip`
Set cooldown: `1w` (1 week)

### 3. Premium Kit
```
/createkit premium "Premium Kit"
```

Set permission: `immaculate.kit.premium`
Set cooldown: `1w`

---

## Create Default Crates

### 1. Keyall Crate (Hourly)
```
/createcrate keyall "Keyall Crate"
```

Configure to auto-award every hour.

### 2. Spawner Crate
```
/createcrate spawner "Spawner Crate"
```

Add spawner rewards through editor.

### 3. Store Crates
```
/createcrate pvp "PvP Crate"
/createcrate lotus "Lotus Crate"
```

Configure rewards through crate editor.

---

## Optional: Multi-World Setup

If using events in separate worlds:

1. **Install Multiverse-Core**

2. **Create event worlds:**
```
/mv create event_pvp normal
/mv create event_parkour flat
```

3. **Enable multi-world in config:**
```yaml
features:
  events:
    multi-world: true
```

---

## Optional: Cross-Server Setup

For BungeeCord/Velocity networks:

1. **Install ImmaculateSMP on all servers**

2. **Configure MySQL (shared database)**

3. **Enable cross-server in `config.yml`:**
```yaml
cross-server:
  enabled: true
  server-name: survival1  # Unique per server
```

4. **Restart all servers**

---

## Verification Checklist

Check that everything works:

- [ ] Plugin loads without errors
- [ ] `/spawn` command works
- [ ] `/shop` GUI opens
- [ ] `/faction create` works
- [ ] `/sethome` and `/home` work
- [ ] `/kit` shows available kits
- [ ] Economy commands work
- [ ] Permissions work correctly
- [ ] Combat timer activates
- [ ] Database saving works

---

## Performance Optimization

### 1. Use MySQL
Switch from SQLite to MySQL for better performance:
```yaml
database:
  type: MYSQL
```

### 2. Enable Caching
```yaml
performance:
  cache-player-data: true
  cache-duration: 30
  async-database: true
```

### 3. Disable Unused Features
Turn off features you don't need in `features.yml`

### 4. Adjust Auto-Save
```yaml
plugin:
  auto-save-interval: 5  # Minutes
```

---

## Next Steps

Now that basic setup is complete:

1. [Configure Economy](Economy-Setup.md)
2. [Setup Events](Event-Setup.md)
3. [Create Custom Crates](Crate-Setup.md)
4. [Build Custom Kits](Kit-Setup.md)
5. [Fine-tune Permissions](Permissions-Guide.md)

---

## Getting Help

If you encounter issues:

1. Check console for errors
2. Verify configuration syntax
3. Review relevant wiki pages
4. Check [FAQ](FAQ.md)
5. Report bugs on GitHub

---

## See Also

- [Installation Guide](../Installation.md)
- [Configuration Reference](../Configuration.md)
- [Commands Reference](../Commands.md)
- [Permissions Guide](Permissions-Guide.md)

