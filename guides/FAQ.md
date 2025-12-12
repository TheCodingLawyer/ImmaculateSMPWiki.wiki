# Frequently Asked Questions

Common questions and answers about Immaculate SMP.

---

## General Questions

### What is Immaculate SMP?

Immaculate SMP is a comprehensive, feature-rich survival multiplayer plugin for Minecraft 1.21.x servers. It includes economy, factions, PvP, events, crates, kits, and much more in a single, optimized plugin.

### What Minecraft version does it support?

**Minecraft 1.21.x** on Paper, Purpur, or any Paper-based server software.

### Is it compatible with Spigot?

While it may work on Spigot, **Paper or Purpur is strongly recommended** for full functionality and performance.

### Does it require any dependencies?

**Optional dependencies:**
- Vault (for economy integration)
- ItemsAdder or Nexo (for custom items)
- Multiverse-Core (for multi-world events)
- BungeeCord/Velocity (for cross-server features)

The plugin works standalone without these.

---

## Installation & Setup

### Where do I download the plugin?

Download from the GitHub releases page.

### How do I install it?

1. Download the JAR file
2. Place in `plugins/` folder
3. Start/restart server
4. Configure in `plugins/ImmaculateSMP/`

See [Installation Guide](../Installation.md) for details.

### Why isn't the plugin loading?

**Common causes:**
- Wrong Minecraft version (must be 1.21.x)
- Java version too old (need Java 21+)
- Corrupted JAR file
- Conflicting plugins

Check console for specific error messages.

### How do I update to a new version?

1. Stop server
2. Replace old JAR with new JAR
3. Start server
4. Plugin auto-migrates data
5. Review changelog for new features

**Always backup before updating!**

---

## Configuration

### Where are the config files?

`plugins/ImmaculateSMP/` contains all configuration files.

### How do I reload configurations?

```
/immaculate reload
```

Some changes may require full server restart.

### Can I use MySQL instead of SQLite?

Yes! Edit `config.yml`:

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

Restart server after changing.

### How do I disable a feature?

Edit `features.yml`:

```yaml
features:
  feature-name: false
```

Then reload with `/immaculate reload`.

---

## Economy & Trading

### How do players earn money?

- Selling items (`/sell`)
- Winning PvP/wars
- Event rewards
- Trading with players
- Admin commands

### How do players earn shards?

- AFK Zone (1 shard per 15 minutes)
- Voting rewards
- Event victories
- `/namemc` reward (one-time 100 shards)
- Store purchases

### Can I change starting balances?

Yes, edit `config.yml`:

```yaml
economy:
  starting-money: 1000
  starting-shards: 0
```

### How do I add items to the shop?

Edit `features/shop.yml`:

```yaml
items:
  ITEM_NAME:
    buy-price: 100
    sell-price: 75
    display-name: "&aItem Name"
```

### Why can't I trade during combat?

The combat timer blocks trading to prevent abuse. Wait 20 seconds after combat ends.

---

## Factions

### How many members can a faction have?

Default is 50 members. Configurable in `features/faction.yml`:

```yaml
max-members: 50
```

### How do I start a war?

```
/faction war <faction-name>
```

Requires owner or co-owner role.

### How long do wars last?

Maximum 14 days by default. Configurable in `features/faction.yml`:

```yaml
war:
  max-duration: 1209600  # seconds
```

### Can I have multiple faction homes?

No, only one faction home per faction. It costs 1,000 shards from the shard shop.

---

## Teleportation

### How many homes can players have?

Depends on permissions:
- Default: 2 homes
- VIP: 5 homes
- Premium: 10 homes

Configure in `features/home.yml`.

### Why does teleportation have a delay?

3-second stand-still requirement prevents abuse. Moving or taking damage cancels the teleport.

### Can I teleport during combat?

No, the combat timer blocks all teleportation for 20 seconds after combat.

### How do I set the spawn point?

In-game at desired location:
```
/spawn set
```

---

## PvP & Combat

### How does the combat timer work?

When you attack or are attacked:
1. 20-second timer starts
2. Certain actions blocked (teleporting, trading, etc.)
3. Logging out clears inventory (if enabled)
4. Timer resets on new combat

### How do I create a duel arena?

Edit `duels.yml` with arena coordinates, then build the arena at those coordinates.

### Can players duel with custom settings?

Yes! The duel GUI allows configuring:
- Duel type (Sword/Mace/Crystal)
- Keep inventory
- Elytra flight
- Pearl cooldown
- Shield usage
- Time limit

---

## Events

### How many events can run at once?

**Unlimited!** Each event is fully isolated and can run concurrently.

### What event types are available?

- Crystal PvP
- Mace PvP
- UHC
- Parkour
- Sumo
- Spleef

### Do events work across multiple worlds?

Yes, with Multiverse-Core installed. Configure world in event settings.

### Do events work across multiple servers?

Yes, with BungeeCord/Velocity and shared MySQL database.

### What happens to player inventories?

Automatically stored when joining event, fully restored when leaving.

---

## Crates & Kits

### How many crates can I create?

**Unlimited!** Create as many as needed with `/createcrate`.

### How do I edit crate rewards?

```
/crateeditor
```

Click crate, then add/edit rewards through GUI.

### How do players claim crate keys?

```
/keyclaim
```

Claims keys purchased from store.

### How many kits can I create?

**Unlimited!** Create as many as needed with `/createkit`.

### How do I set kit cooldowns?

In kit editor, set cooldown field:
- `1h` = 1 hour
- `1d` = 1 day
- `1w` = 1 week
- `30d` = 30 days

### Can kits have custom permissions?

Yes! Set custom permission node in kit settings.

---

## Permissions

### What permission plugin should I use?

**LuckPerms** is highly recommended for best compatibility.

### How do I give all permissions?

```
/lp group admin permission set immaculate.* true
```

### How do I set home limits?

Grant specific limit permission:
```
/lp group vip permission set immaculate.home.limit.5 true
```

### Why can't players use a feature?

Check if they have the required permission:
```
/lp user <player> permission check immaculate.feature
```

---

## Performance

### Is the plugin laggy?

No! Immaculate SMP is optimized for performance with:
- Async database operations
- Efficient caching
- Minimal packet usage
- Optimized event loops

### Should I use SQLite or MySQL?

- **SQLite**: Fine for small servers (<50 players)
- **MySQL**: Recommended for larger servers

### How do I improve performance?

1. Switch to MySQL
2. Enable caching in config
3. Disable unused features
4. Increase auto-save interval
5. Allocate more server RAM

---

## Troubleshooting

### Plugin won't load

1. Check Java version (`java -version` - need 21+)
2. Check Minecraft version (need 1.21.x Paper)
3. Check console for errors
4. Verify JAR isn't corrupted

### Commands not working

1. Check plugin is enabled (`/plugins`)
2. Verify permissions
3. Check console for errors
4. Try `/immaculate reload`

### Database errors

1. Verify database credentials
2. Check database server is running
3. Ensure database exists
4. Check file permissions (SQLite)

### Players can't claim kits

1. Check permissions
2. Verify kit is enabled
3. Check cooldown status
4. Ensure inventory space

### Trade/teleport blocked

Check if player is in combat timer. Wait 20 seconds after combat.

---

## Common Errors

### "The embedded resource 'duels.yml' cannot be found"

Plugin JAR is missing resources. Re-download the plugin.

### "Could not connect to database"

Check database configuration in `config.yml`. Verify credentials and connection.

### "Player does not have permission"

Grant required permission through permission plugin.

### "Cannot execute command during combat"

Wait for combat timer to expire (20 seconds).

---

## Feature Requests & Bug Reports

### How do I request a feature?

Open an issue on GitHub with detailed description of the requested feature.

### How do I report a bug?

Open an issue on GitHub including:
- Plugin version
- Server version
- Error logs
- Steps to reproduce

### Will you add X feature?

Maybe! Feature requests are reviewed and prioritized based on:
- Community demand
- Feasibility
- Plugin scope
- Development time

---

## See Also

- [Installation Guide](../Installation.md)
- [Setup Guide](Setup-Guide.md)
- [Configuration](../Configuration.md)
- [Commands Reference](../Commands.md)
- [Permissions Guide](Permissions-Guide.md)

