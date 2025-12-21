# Event System Guide

Complete guide to the enhanced event system with 6 event types, full configuration, and automatic management.

---

## 📋 Table of Contents

1. [Overview](#overview)
2. [Event Types](#event-types)
3. [Configuration](#configuration)
4. [Commands](#commands)
5. [Location Setup](#location-setup)
6. [Countdown System](#countdown-system)
7. [Player Management](#player-management)
8. [Rewards](#rewards)
9. [Troubleshooting](#troubleshooting)

---

## Overview

The event system allows you to create and manage 6 different event types with full configuration control over:
- Event locations (world, coordinates)
- Countdown durations
- Event duration
- Player limits
- Rewards
- Custom kits
- Allowed/blocked items
- Event rules

### Features

- ✅ **Unlimited concurrent events** - Multiple events can run simultaneously
- ✅ **Player teleportation** - Auto-TP to event and back after
- ✅ **Inventory management** - Saves and restores player inventory
- ✅ **Location saving** - Remembers exact return location
- ✅ **Countdown system** - Configurable pre-game countdown
- ✅ **Reward system** - Money + Shards for participants
- ✅ **Kit system** - Custom items with enchantments
- ✅ **Database persistence** - All events logged

---

## Event Types

### 1. Spleef ❄️

**Description:** Break snow blocks under other players to make them fall!

**Gameplay:**
- Players stand on snow blocks
- Break snow under opponents to eliminate them
- Last player standing wins
- Can't place blocks

**Kit:**
- Diamond Shovel (Efficiency V)
- Snow Blocks (64)

**Duration:** 15 minutes (configurable)  
**Players:** 2-20  
**Rewards:** $5,000 + 50 Shards (winner) | $500 + 5 Shards (participants)

**Configuration:**
```yaml
spleef:
  countdown: 10      # Seconds before start
  duration: 15       # Minutes to run
  min-players: 2
  max-players: 20
```

---

### 2. Parkour Race 🏃

**Description:** Race through parkour course to reach the finish line first!

**Gameplay:**
- Navigate parkour obstacles
- Reach finish line first to win
- No items allowed (skill-based)
- Top 3 get rewards

**Kit:**
- None (fists only)

**Duration:** 10 minutes (configurable)  
**Players:** 2-30  
**Rewards:**
- 1st: $10,000 + 100 Shards
- 2nd: $5,000 + 50 Shards
- 3rd: $2,500 + 25 Shards

**Configuration:**
```yaml
parkour:
  countdown: 10
  duration: 10
  min-players: 2
  max-players: 30
  finish: "world,100,100,100,0,0"  # Finish line location
```

---

### 3. SUMO Wrestling 🥋

**Description:** Knock opponents off the platform in tournament-style matches!

**Gameplay:**
- 1v1 tournament brackets
- Knock opponent off platform
- No items allowed (fists only)
- Winner bracket advances
- Last player standing wins championship

**Kit:**
- None (fists only)

**Duration:** 20 minutes (configurable)  
**Players:** 2-16  
**Style:** Tournament (1v1 elimination)  
**Rewards:**
- Winner: $7,500 + 75 Shards
- Finalist: $3,000 + 30 Shards

**Configuration:**
```yaml
sumo:
  countdown: 5
  duration: 20
  min-players: 2
  max-players: 16
  tournament-style: true
  platform-radius: 10  # Platform size
```

---

### 4. Crystal PvP ⚫

**Description:** End Crystal PvP battle with full Netherite gear and explosives!

**Gameplay:**
- Full Netherite armor provided
- End Crystals for massive damage
- Obsidian for placement
- Golden apples for healing
- Last player alive wins

**Kit:**
- Netherite Sword (Sharpness V)
- Full Netherite armor (Protection IV, Unbreaking III)
- End Crystals (32)
- Obsidian (64)
- Golden Apples (16)
- Enchanted Apples (4)
- Health Potions (16)
- Shield (Unbreaking III)
- Bow & Arrows

**Duration:** 20 minutes (configurable)  
**Players:** 2-20  
**Rewards:**
- Winner: $15,000 + 150 Shards
- Top 3: $5,000 + 50 Shards each

**Configuration:**
```yaml
crystal_pvp:
  countdown: 10
  duration: 20
  min-players: 2
  max-players: 20
```

---

### 5. Mace PvP ⚒️

**Description:** Fight with maces only - no other weapons allowed!

**Gameplay:**
- Mace with Density & Breach enchantments
- No swords, axes, or bows allowed
- Netherite armor provided
- Golden apples for healing
- Last player alive wins
- High-ground advantage crucial

**Kit:**
- Mace (Density V, Breach IV)
- Netherite armor (Protection IV)
- Golden Apples (16)
- Enchanted Apples (2)

**Duration:** 15 minutes (configurable)  
**Players:** 2-20  
**Blocked Items:** Swords, Axes, Bows, Crossbows, Tridents  
**Rewards:**
- Winner: $10,000 + 100 Shards
- Top 3: $3,000 + 30 Shards each

**Configuration:**
```yaml
mace_pvp:
  countdown: 10
  duration: 15
  blocked-items:
    - "SWORD"
    - "AXE"
    - "BOW"
    - "CROSSBOW"
    - "TRIDENT"
```

---

### 6. UHC PvP 💀

**Description:** Ultra Hardcore - No natural regeneration, high stakes PvP!

**Gameplay:**
- No natural health regeneration
- Golden apples and heads only healing source
- Shrinking world border over time
- Death results in elimination
- Spectator mode for eliminated players
- Last player alive wins
- Can be team-based

**Kit:**
- Stone Sword & Axe
- Stone Pickaxe
- Bow & Arrows (64)
- Cooked Beef (32)
- Oak Planks (64)
- Cobblestone (64)

**Duration:** 30 minutes (configurable)  
**Players:** 4-30  
**Special Features:**
- Shrinking border (starts after 5 minutes)
- Death lightning
- Golden heads heal
- Spectate on death
- No natural regen

**Rewards:**
- Winner: $20,000 + 200 Shards
- Top 3: $7,500 + 75 Shards each

**Configuration:**
```yaml
uhc_pvp:
  countdown: 15
  duration: 30
  min-players: 4
  max-players: 30
  border-size: 100
  shrink-border: true
  shrink-start: 300     # Start shrinking after 5 minutes
  special-rules:
    no-natural-regen: true
    golden-heads: true
    death-lightning: true
    spectate-on-death: true
```

---

## Configuration

### `events.yml` Structure

```yaml
settings:
  # Global defaults
  auto-start-delay: 300        # Join window duration
  countdown-duration: 10        # Pre-start countdown
  default-duration: 30          # Default event length
  min-players: 2
  max-players: 50
  teleport-back: true          # Auto-TP players back
  save-inventory: true         # Backup inventories
  clear-inventory: true        # Clear before event
  give-kit: true              # Give event kit

templates:
  event-name:
    name: "Display Name"
    type: "EVENT_TYPE"
    
    # LOCATION SETTINGS
    world: "world"
    arena: "world,x,y,z,yaw,pitch"
    spawn: "world,x,y,z,yaw,pitch"
    
    # EVENT SETTINGS
    countdown: 10               # Seconds before start
    duration: 20               # Minutes to run
    min-players: 2
    max-players: 20
    auto-teleport: true
    teleport-back: true
    
    # KITS
    kits:
      default:
        - "ITEM:ENCHANT:LEVEL"
        - "ITEM:AMOUNT"
    
    # RULES
    rules:
      - "Rule 1"
      - "Rule 2"
    
    # REWARDS
    rewards:
      winner-money: 5000.0
      winner-shards: 50
      participant-money: 500.0
      participant-shards: 5
```

### Location Format

Locations are stored as: `world,x,y,z,yaw,pitch`

Example:
```yaml
arena: "world,100,64,200,90,0"
```

**Setting Locations:**

Method 1 - In-game:
```
1. Go to desired location
2. /createevent spleef
3. System uses your location
```

Method 2 - Config file:
```yaml
arena: "world,100,64,200,0,0"
```

---

## Commands

### Event Management

| Command | Description | Permission |
|---------|-------------|------------|
| `/createevent <type>` | Create new event | `immaculate.event.create` |
| `/enterevent` | Join active event | `immaculate.event.join` |
| `/leaveevent` | Leave current event | `immaculate.event.leave` |
| `/eventlist` | List active events | `immaculate.event.list` |
| `/cancelevent [id]` | Cancel event | `immaculate.event.cancel` |
| `/seteventlocation <event> <type>` | Set location | `immaculate.event.admin` |

### Tab Completion

```
/createevent [Tab] → spleef, parkour, sumo, crystal_pvp, mace_pvp, uhc_pvp
/seteventlocation <event> [Tab] → arena, spawn, finish
```

### Usage Examples

**Create Event:**
```
/createevent spleef
[EVENT] Event starting in 5 minutes!
[EVENT] Type /enterevent to join!
```

**Join Event:**
```
/enterevent
[SUCCESS] You joined the Spleef event!
[INFO] Saved your location and inventory
```

**Leave Event:**
```
/leaveevent
[SUCCESS] You left the event
[INFO] Teleporting back...
```

**Admin: Set Location:**
```
/seteventlocation spleef arena
[SUCCESS] Arena location set to your position!
```

**Admin: Cancel Event:**
```
/cancelevent <event-id>
[EVENT] Event cancelled!
```

---

## Location Setup

### Initial Setup

1. **Plan your event world:**
   - Create a separate world for events
   - Or use existing world with dedicated zones

2. **Mark event locations:**
   - Determine arena boundary
   - Find suitable spawn point
   - Mark finish line (for Parkour)
   - Mark platform center (for SUMO)

3. **Configure in events.yml:**
   ```yaml
   templates:
     spleef:
       world: "events"
       arena: "events,100,100,100,0,0"
       spawn: "events,100,50,100,0,0"
   ```

4. **Reload plugin:**
   ```
   /reload confirm
   ```

### Using In-Game Command

```
1. Teleport to desired arena location
2. /createevent spleef
3. System uses your current location
4. Event created!
```

### Multiple Arena Support

You can create multiple instances of the same event type:

```yaml
templates:
  spleef_arena1:
    name: "Spleef - Arena 1"
    type: "SPLEEF"
    world: "events"
    arena: "events,100,100,100,0,0"
    spawn: "events,100,50,100,0,0"
  
  spleef_arena2:
    name: "Spleef - Arena 2"
    type: "SPLEEF"
    world: "events2"
    arena: "events2,0,100,0,0,0"
    spawn: "events2,0,50,0,0,0"
```

Then use:
```
/createevent spleef_arena1
# or
/createevent spleef_arena2
```

---

## Countdown System

### Phases

**1. Join Phase (5 minutes)**
```
[EVENT] Spleef event started!
[EVENT] Type /enterevent to join!
[INFO] You have 5 minutes to join
```

**2. Countdown Phase (10 seconds)**
```
[EVENT] Event starting in 10 seconds!
[EVENT] Event starting in 5 seconds!
[EVENT] Event starting in 3...
[EVENT] Event starting in 2...
[EVENT] Event starting in 1...
[EVENT] GO!
```

**3. Active Phase**
```
Event running for configured duration
Players compete
System tracks progress
```

**4. End Phase**
```
[EVENT] Event ended!
[EVENT] Winner: PlayerName!
[REWARD] Winner Rewards: $5,000 + 50 Shards
[INFO] Teleporting back to previous location...
```

### Configuration

```yaml
settings:
  auto-start-delay: 300      # 5 minutes join window
  countdown-duration: 10      # 10 second countdown

templates:
  spleef:
    countdown: 10             # Custom countdown (optional)
    duration: 15              # Event duration
```

---

## Player Management

### Joining Events

```
/enterevent
```

**What happens:**
1. ✅ Player inventory saved
2. ✅ Player armor saved
3. ✅ Player location saved
4. ✅ Inventory cleared
5. ✅ Teleported to event spawn
6. ✅ Event kit given
7. ✅ Ready to compete!

### Leaving Events

```
/leaveevent
```

**What happens:**
1. ✅ Removed from event
2. ✅ Inventory restored
3. ✅ Armor restored
4. ✅ Teleported to original location
5. ✅ Effects removed
6. ✅ Back in survival mode!

### Disconnection

If player disconnects:
- ✅ Location saved in database
- ✅ Inventory backed up
- ✅ Auto-restored on rejoin
- ✅ Can't lose items!

---

## Rewards

### Reward Structure

```yaml
rewards:
  winner-money: 5000.0        # Winner money
  winner-shards: 50           # Winner shards
  second-money: 2500.0        # 2nd place (optional)
  second-shards: 25
  third-money: 1000.0         # 3rd place (optional)
  third-shards: 10
  participant-money: 500.0    # All participants
  participant-shards: 5
```

### Reward Distribution

**On Event End:**
1. Winner announced
2. Winner gets: $money + shards
3. All participants get: $money + shards
4. Top 3 get: $money + shards
5. Players teleported back
6. Inventories restored

### Configuring Rewards

Edit `events.yml`:

```yaml
templates:
  spleef:
    rewards:
      winner-money: 10000.0    # Increased!
      winner-shards: 100       # Increased!
      participant-money: 750.0
      participant-shards: 7
```

Then reload:
```
/reload confirm
```

---

## Troubleshooting

### Event Not Starting

**Problem:** Event never starts after creating it

**Solutions:**
1. Check minimum players: `/eventlist`
2. Verify countdown in config
3. Check server logs for errors

**Command:**
```
/eventlist
# Shows all active events and player count
```

### Players Not Teleported

**Problem:** Players aren't teleported to event

**Cause:** Incorrect arena/spawn locations

**Fix:**
1. Re-set arena location: `/seteventlocation spleef arena`
2. Re-set spawn location: `/seteventlocation spleef spawn`
3. Verify in `events.yml`

### Inventory Not Restored

**Problem:** Inventory not restored after event

**Solutions:**
1. Check `teleport-back: true` in config
2. Check `save-inventory: true` in config
3. Verify database is working
4. Check server logs for errors

**Manual Restore:**
```
Player can relog to restore from backup
```

### Rewards Not Given

**Problem:** Players not receiving rewards

**Solutions:**
1. Verify Vault/economy plugin installed
2. Check `rewards:` section in config
3. Verify player isn't offline
4. Check server logs for errors

**Debug Command:**
```
/bal <player>
# Check player balance
```

### Location Issues

**Problem:** Players spawn at wrong location

**Solutions:**

Method 1 - Update config:
```yaml
spawn: "world,x,y,z,yaw,pitch"
# Verify coordinates are correct
```

Method 2 - In-game command:
```
1. Go to correct location
2. /seteventlocation spleef spawn
3. Done!
```

### Multiple Events Conflict

**Problem:** Multiple events running interfere

**Info:** This shouldn't happen - each event is isolated

**If it does:**
1. Cancel conflicting event: `/cancelevent <id>`
2. Check server logs
3. Report issue on GitHub

---

## Best Practices

1. **Create event-specific worlds:**
   - Use separate world for events
   - Prevents interference with survival

2. **Test locations first:**
   - Verify spawn is safe
   - Check arena boundaries
   - Test teleportation works

3. **Configure rewards reasonably:**
   - Match your server economy
   - Make rewards desirable
   - Prevent inflation

4. **Set appropriate limits:**
   - `min-players` - Enough for fun
   - `max-players` - Server performance
   - `duration` - Event balance

5. **Monitor events:**
   - Use `/eventlist` regularly
   - Check logs for issues
   - Get player feedback

---

## Support

- **Issue:** GitHub Issues
- **Questions:** Discord/Forum
- **Bug Report:** Include `/eventlist` output
- **Logs:** Check `plugins/ImmaculateSMP/logs/`

---

**Last Updated:** December 21, 2025

