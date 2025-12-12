# Event System

Complete guide to the event system in Immaculate SMP.

---

## Overview

The event system provides:
- **Unlimited event creation** - Create as many events as needed
- **6 event types** - Crystal PvP, Mace PvP, UHC, Parkour, Sumo, Spleef
- **Multi-world support** - Events can run in separate worlds
- **Cross-server support** - BungeeCord/Velocity integration
- **Automatic inventory management** - Items saved and restored
- **Isolation** - Events don't interfere with each other
- **Winner rewards** - Automatic shard distribution

---

## Event Types

### 1. Crystal PvP Event

End Crystal PvP battle royale.

**Rules:**
- Custom kit selection via GUI
- Spawn in Crystal PvP arena
- Free-for-all combat
- No enchanted golden apples
- No instant harming potions
- Last player standing wins

**Duration:** Until one player remains

### 2. Mace PvP Event

Mace-focused combat event.

**Rules:**
- Standard mace kit provided
- Spawn in Mace Duel arena
- Free-for-all combat
- Last player standing wins

**Duration:** Until one player remains

### 3. UHC Event

Ultra Hardcore PvP.

**Rules:**
- Default UHC testing inventory
- Spawn in Sword Duel arena
- Free-for-all combat
- No natural regeneration
- Last player standing wins

**Duration:** Until one player remains

### 4. Parkour Event

Race to the finish.

**Rules:**
- No items provided
- Invincibility enabled
- First to end wins
- Fall resets to start
- No combat

**Duration:** Until someone completes parkour

### 5. Sumo Event

Knockback-based combat on platform.

**Rules:**
- Resistance X effect
- 12-block circular platform
- Platform above lava
- Last one standing wins
- No items

**Duration:** Until one player remains

### 6. Spleef Event

Snow shoveling competition.

**Rules:**
- Netherite shovel provided
- 50x50 snow platform (3 layers)
- Platform above lava
- Last standing wins
- Break snow under opponents

**Duration:** Until one player remains

---

## Joining Events

### Player Commands

**View Active Events:**
```
/eventlist
```
or
```
/events
```

**Join an Event:**
```
/enterevent <template>
```

**Leave Event:**
```
/leaveevent
```

### Joining Process

1. Check active events with `/eventlist`
2. Join event: `/enterevent crystal_pvp`
3. Inventory automatically stored
4. Teleported to event location
5. Receive event-specific items
6. Event starts when countdown ends

### Event GUI

When joining, players see:

```
┌─────────────────────────────────────┐
│      Event: Crystal PvP              │
├─────────────────────────────────────┤
│  Players: 15/50                      │
│  Time Remaining: 5:30                │
│                                      │
│  Status: Waiting for players         │
│                                      │
│  [Leave Event]                       │
└─────────────────────────────────────┘
```

---

## Creating Events (Admin)

### Basic Event Creation

```
/createevent <template>
```

**Available Templates:**
- `crystal_pvp`
- `mace_pvp`
- `uhc`
- `parkour`
- `sumo`
- `spleef`

**Example:**
```
/createevent crystal_pvp
```

### Event Configuration

After creating, configure through GUI:

```
┌─────────────────────────────────────┐
│    Event Configuration               │
├─────────────────────────────────────┤
│  Name: [Crystal PvP Battle]         │
│  World: [event_world]                │
│  Max Players: [50]                   │
│  Duration: [30 min]                  │
│  Rewards: [10 shards]                │
│                                      │
│  [Save]  [Cancel]  [Delete]          │
└─────────────────────────────────────┘
```

### Starting Events

```
/startevent <id>
```

**Start Process:**
1. 5-second countdown
2. Players freeze
3. Countdown displayed
4. Event begins
5. Combat enabled

### Ending Events

**Automatic:**
- Event ends when winner determined
- 5-minute grace period after win
- Players teleported back
- Inventories restored

**Manual:**
```
/endevent <id>
```

### Deleting Events

```
/deleteevent <id>
```

**Warning:** This permanently removes the event configuration.

---

## Multi-World Support

### Setup

Requires Multiverse-Core plugin.

1. Create event world:
```
/mv create event_pvp normal
```

2. Configure event to use world:
```yaml
events:
  crystal_pvp_1:
    world: event_pvp
```

3. Players automatically teleported to correct world

### World Management

- Events can use separate worlds
- Prevents interference with main world
- Isolated environment for each event
- Automatic cleanup after event

---

## Cross-Server Support

### Setup

For BungeeCord/Velocity networks:

1. Enable in `config.yml`:
```yaml
cross-server:
  enabled: true
  server-name: event_server
```

2. Configure shared MySQL database

3. Events sync across servers

### Cross-Server Features

- Players can join from any server
- Automatically teleported to event server
- Data syncs in real-time
- Returned to origin server after event

---

## Inventory Management

### Automatic Storage

When joining event:
1. Current inventory scanned
2. All items stored in database
3. Inventory cleared
4. Event items provided

### Restoration

After event ends:
1. Event items removed
2. Original inventory retrieved
3. Items restored to exact slots
4. Armor and hotbar preserved

### Safety Features

- Items never lost
- Database backup
- Duplicate prevention
- Rollback on errors

---

## Rewards System

### Winner Rewards

**Automatic Rewards:**
- Shards (configurable per event)
- Announcement in chat
- Leaderboard points
- Custom item rewards (optional)

**Configuration:**
```yaml
events:
  crystal_pvp:
    rewards:
      shards: 10
      money: 1000
      items:
        - DIAMOND: 32
        - NETHERITE_INGOT: 5
```

### Announcements

Winner announcement format:
```
════════════════════════════════
   EVENT WINNER: PlayerName
   Event: Crystal PvP
   Rewards: 10 Shards, $1000
════════════════════════════════
```

---

## Event Isolation

### How Isolation Works

- Each event has unique ID
- Separate participant lists
- Independent world instances
- No event data mixing
- Concurrent events supported

### Running Multiple Events

Run multiple events simultaneously:
```
/createevent crystal_pvp
/createevent parkour
/createevent sumo
```

All run independently without interference.

---

## Configuration

### Event Templates

Located in `plugins/ImmaculateSMP/events/`

**Example: crystal_pvp.yml**
```yaml
id: crystal_pvp
display-name: "&cCrystal PvP Event"
description:
  - "&7Battle with End Crystals"
  - "&7Last player standing wins"

settings:
  max-players: 50
  min-players: 2
  duration: 1800  # 30 minutes
  countdown: 5    # 5 seconds
  
world: event_world
spawn:
  x: 0
  y: 100
  z: 0

kit:
  - NETHERITE_HELMET
  - NETHERITE_CHESTPLATE
  - NETHERITE_LEGGINGS
  - NETHERITE_BOOTS
  - NETHERITE_SWORD
  - END_CRYSTAL: 64
  - OBSIDIAN: 64

rewards:
  shards: 10
  money: 5000

blocked-items:
  - ENCHANTED_GOLDEN_APPLE
  - POTION{type=INSTANT_DAMAGE}
```

### Global Event Settings

Edit `features.yml`:
```yaml
features:
  events:
    enabled: true
    multi-world: true
    cross-server: false
    join-window: 1800  # 30 minutes
```

---

## Commands Reference

### Player Commands

| Command | Description |
|---------|-------------|
| `/eventlist` | List active events |
| `/enterevent <template>` | Join event |
| `/leaveevent` | Leave current event |

### Admin Commands

| Command | Description |
|---------|-------------|
| `/createevent <template>` | Create new event |
| `/startevent <id>` | Start event |
| `/endevent <id>` | End event |
| `/deleteevent <id>` | Delete event |
| `/eventconfig <id>` | Configure event |

---

## Best Practices

### For Server Owners

1. **Test events before hosting** - Verify all mechanics work
2. **Schedule events** - Announce in advance
3. **Monitor first run** - Watch for issues
4. **Use separate worlds** - Prevents main world damage
5. **Configure rewards** - Balance with server economy

### For Players

1. **Join early** - Limited spots
2. **Read rules** - Each event type different
3. **Don't leave early** - Affects other players
4. **Report bugs** - Help improve events
5. **Have fun** - It's about the experience

---

## Troubleshooting

**Cannot join event:**
- Event may be full
- Already in an event
- Join window may have closed
- Check permissions

**Items not restored:**
- Wait for full restoration process
- Contact admin if persists
- Items backed up in database

**Event not starting:**
- Check minimum player count
- Verify world exists
- Ensure event configured correctly

---

## See Also

- [Event Setup Guide](../guides/Event-Setup.md)
- [Commands Reference](../Commands.md)
- [Configuration](../Configuration.md)

