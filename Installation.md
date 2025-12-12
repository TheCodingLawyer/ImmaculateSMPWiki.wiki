# Installation Guide

This guide will walk you through installing and setting up Immaculate SMP on your Minecraft server.

---

## Prerequisites

Before installing Immaculate SMP, ensure your server meets these requirements:

### Server Requirements
- **Minecraft Version:** 1.21.x
- **Server Software:** Paper, Purpur, or any Paper-based fork
- **Java Version:** 21 or higher
- **RAM:** Minimum 2GB (4GB+ recommended)

### Optional Dependencies
- **Vault** - For economy integration with other plugins
- **ItemsAdder** or **Nexo** - For custom item models and cosmetics
- **Multiverse-Core** - For multi-world event support
- **BungeeCord/Velocity** - For cross-server events (network setups)

---

## Installation Steps

### 1. Download the Plugin

Download the latest release of `ImmaculateSMP-0.9.0-BETA.jar` from the releases page.

### 2. Install the Plugin

1. Stop your Minecraft server
2. Place `ImmaculateSMP-0.9.0-BETA.jar` in your `plugins/` folder
3. If using Vault, ensure it's installed and loaded before ImmaculateSMP
4. Start your server

### 3. First Launch

On first launch, the plugin will:
- Generate default configuration files in `plugins/ImmaculateSMP/`
- Create the database file (`data.db` for SQLite)
- Load all feature configurations
- Register all commands and permissions

You should see:
```
[ImmaculateSMP] Enabling Immaculate SMP v0.9.0-BETA
[ImmaculateSMP] Database connection established successfully
[ImmaculateSMP] Loaded X features
[ImmaculateSMP] Immaculate SMP enabled successfully!
```

---

## Database Setup

### SQLite (Default)

By default, ImmaculateSMP uses SQLite for data storage. No additional setup is required.

**File Location:** `plugins/ImmaculateSMP/data.db`

### MySQL (Recommended for production)

For better performance and scalability, configure MySQL:

1. Open `plugins/ImmaculateSMP/config.yml`
2. Update the database section:

```yaml
database:
  type: MYSQL
  host: localhost
  port: 3306
  database: immaculate_smp
  username: your_username
  password: your_password
```

3. Restart your server

The plugin will automatically:
- Connect to your MySQL server
- Create necessary tables
- Migrate data if switching from SQLite

---

## Configuration Files

After installation, you'll find these configuration files in `plugins/ImmaculateSMP/`:

### Main Configuration
- `config.yml` - Main plugin settings
- `features.yml` - Feature toggles and settings

### Feature Configurations
- `features/auction.yml` - Auction house settings
- `features/combat.yml` - Combat timer settings
- `features/duel.yml` - Duel map locations
- `features/faction.yml` - Faction settings
- `features/home.yml` - Home limits per rank
- `features/rtp.yml` - Random teleport settings
- `features/sell.yml` - Item prices
- `features/shardshop.yml` - Shard shop items
- `features/shop.yml` - Main shop items
- `features/spawn.yml` - Spawn location
- `features/tpa.yml` - TPA settings
- `features/trade.yml` - Trading settings
- `features/afk.yml` - AFK zone settings

### Advanced Configurations
- `duels.yml` - Duel arena definitions
- `crates/` - Crate configurations (auto-generated)
- `kits/` - Kit configurations (auto-generated)
- `events/` - Event templates (auto-generated)

---

## Initial Configuration

### 1. Set Spawn Location

In-game, go to your desired spawn location and run:
```
/spawn set
```

### 2. Configure Economy

Edit `config.yml` to set starting balances:
```yaml
economy:
  starting-money: 1000
  starting-shards: 0
```

### 3. Configure Home Limits

Edit `features/home.yml` to set home limits per rank:
```yaml
default: 2
vip: 5
premium: 10
```

### 4. Configure Shop Prices

Edit `features/shop.yml` and `features/sell.yml` to adjust item prices.

### 5. Enable/Disable Features

Edit `features.yml` to enable or disable specific features:
```yaml
features:
  trade: true
  auction: true
  faction: true
  duel: true
  # ... etc
```

---

## Permission Setup

### Using LuckPerms (Recommended)

1. Install LuckPerms if not already installed
2. Grant base permissions to default group:
```
/lp group default permission set immaculate.economy true
/lp group default permission set immaculate.faction true
/lp group default permission set immaculate.teleport true
```

3. Grant admin permissions to staff:
```
/lp group admin permission set immaculate.admin true
```

See [Permissions Guide](Permissions.md) for complete permission list.

---

## Verification

### Check Plugin Status
```
/immaculate version
```

### Check Features
```
/immaculate features
```

### Test Commands
```
/shop
/stats
/settings
```

---

## Multi-World Setup (Optional)

If using events across multiple worlds:

1. Install Multiverse-Core
2. Create event worlds:
```
/mv create event_pvp normal
/mv create event_parkour flat
```

3. Configure event worlds in event templates (see [Event Setup Guide](guides/Event-Setup.md))

---

## Cross-Server Setup (Optional)

For BungeeCord/Velocity networks:

1. Install ImmaculateSMP on all servers
2. Configure each server to use the same MySQL database
3. Enable cross-server features in `config.yml`:
```yaml
cross-server:
  enabled: true
  server-name: lobby  # Unique name for each server
```

4. Events will automatically sync across servers

---

## Troubleshooting

### Plugin Won't Load
- Check Java version: `java -version` (must be 21+)
- Check server version: Must be 1.21.x Paper-based
- Check console for error messages

### Database Errors
- Verify MySQL credentials in `config.yml`
- Ensure MySQL server is running
- Check database permissions

### Commands Not Working
- Verify plugin is enabled: `/plugins`
- Check permissions are set correctly
- Reload plugin: `/immaculate reload`

### Performance Issues
- Switch to MySQL if using SQLite
- Disable unused features in `features.yml`
- Increase server RAM allocation

---

## Next Steps

- [Configure Economy](guides/Economy-Setup.md)
- [Setup Events](guides/Event-Setup.md)
- [Create Crates](guides/Crate-Setup.md)
- [Create Kits](guides/Kit-Setup.md)
- [Review Commands](Commands.md)

---

## Need Help?

- Check the [FAQ](guides/FAQ.md)
- Review [Configuration Guide](Configuration.md)
- Report issues on GitHub

