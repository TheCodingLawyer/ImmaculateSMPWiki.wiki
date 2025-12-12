# Faction System

Complete guide to the faction system in Immaculate SMP.

---

## Overview

The faction system allows players to:
- Form clans with up to 50 members
- Wage wars against rival factions
- Create alliances with friendly factions
- Share resources through faction chest
- Set faction homes for quick travel
- Climb the faction leaderboard

---

## Getting Started

### Creating a Faction

```
/faction create <name>
```

**Requirements:**
- Unique faction name
- Not already in a faction
- Name must be 3-16 characters

**Example:**
```
/faction create Warriors
```

### Joining a Faction

Players can join via invitation:

1. Faction owner/officer sends invite:
   ```
   /faction invite Steve
   ```

2. Player receives invitation

3. Player accepts through GUI or command

---

## Faction Roles

### Role Hierarchy

1. **Owner** - Full control
2. **Co-Owner** - Almost full control
3. **Officer** - Management permissions
4. **Member** - Basic permissions

### Role Permissions

| Permission | Owner | Co-Owner | Officer | Member |
|------------|-------|----------|---------|--------|
| Disband faction | ✓ | ✗ | ✗ | ✗ |
| Promote/demote | ✓ | ✓ | Limited | ✗ |
| Invite players | ✓ | ✓ | ✓ | ✗ |
| Kick members | ✓ | ✓ | ✓ | ✗ |
| Declare war | ✓ | ✓ | ✗ | ✗ |
| Create alliance | ✓ | ✓ | ✗ | ✗ |
| Set home | ✓ | ✓ | ✓ | ✗ |
| Access chest | ✓ | ✓ | ✓ | ✓ |
| Use faction chat | ✓ | ✓ | ✓ | ✓ |

---

## Faction Management

### Faction GUI

```
/faction
```

Opens management interface:

```
┌─────────────────────────────────────┐
│       Warriors Faction               │
├─────────────────────────────────────┤
│  [Members]  [Wars]  [Alliances]     │
│                                      │
│  [Chest]    [Home]  [Settings]      │
│                                      │
│  [Leave]    [Info]  [Leaderboard]   │
└─────────────────────────────────────┘
```

### Member Management

**Invite Player:**
```
/faction invite <player>
```

**Kick Member:**
```
/faction kick <player>
```

**Promote Member:**
```
/faction promote <player>
```

**Demote Member:**
```
/faction demote <player>
```

**View Members:**
Click "Members" in faction GUI or:
```
/faction members
```

---

## Faction Features

### Faction Chat

Private chat channel for faction members.

**Send Message:**
```
/faction msg <message>
```

**Toggle Faction Chat Mode:**
```
/factionchat
```
or
```
/fc
```

When enabled, all messages go to faction chat automatically.

**Chat Format:**
```
[Faction] PlayerName: Message
```

### Faction Chest

Shared storage for faction members.

**Requirements:**
- Purchase from Shard Shop (100 shards)
- One-time purchase per faction

**Access:**
```
/faction chest
```

**Features:**
- Double chest size (54 slots)
- Indestructible
- Accessible by all members
- Persistent through server restarts

**Usage:**
1. Purchase "Faction Chest" from `/shardshop`
2. `/faction chest` to open
3. Store shared items
4. All members can access

### Faction Home

Set a home location for your faction.

**Requirements:**
- Purchase from Shard Shop (1,000 shards)
- One-time purchase per faction

**Commands:**
```
/faction homeset     # Set home location
/faction home        # Teleport to home
/faction delhome     # Delete home
```

**Features:**
- One faction home per faction
- 5-minute cooldown
- 3-second teleport delay
- Cannot use during combat

---

## Faction Wars

### Declaring War

```
/faction war <faction>
```

**Requirements:**
- Must be owner or co-owner
- Target faction must exist
- Cannot already be at war with target
- 24-hour cooldown between wars

**War Duration:**
- Maximum 14 days (2 weeks)
- Can end early if conditions met

**War Mechanics:**
- Score tracking (kills/deaths)
- Kill: +2 points
- Death: -1 point
- All members online must be eliminated for victory

### War Victory

**Victory Conditions:**
- Eliminate all online members of opposing faction
- Have more points when war ends
- Opposing faction surrenders

**Rewards:**
- 1 Netherite Ingot per opposing member at war start
- Bragging rights
- Leaderboard points

### War Commands

```
/faction war <faction>      # Declare war
/faction surrender          # Surrender current war
/faction wars               # View active wars
```

---

## Faction Alliances

### Creating Alliances

```
/faction alliance <faction>
```

**Requirements:**
- Must be owner or co-owner
- Target faction must exist
- Not already allied
- Maximum 3 alliances per faction

**Alliance Benefits:**
- Friendly fire protection (configurable)
- Shared faction chat channel
- Coordinated war efforts
- Leaderboard bonuses

### Alliance Management

```
/faction alliance <faction>    # Send alliance request
/faction unally <faction>      # Break alliance
/faction allies                # View alliances
```

---

## Faction Scoring

### Score System

Factions earn score through:
- **PvP Kills:** +2 points per kill
- **Deaths:** -1 point per death
- **War Victories:** +50 points
- **Event Wins:** +25 points

### Leaderboard

View faction rankings:
```
/faction leaderboard
```

**Rankings based on:**
1. Total faction score
2. War victories
3. Member count
4. Activity level

---

## Faction Limits

- **Maximum Members:** 50
- **Maximum Alliances:** 3
- **Active Wars:** Unlimited
- **One Faction per Player**
- **One Faction Chest per Faction**
- **One Faction Home per Faction**

---

## Faction Commands Reference

| Command | Description | Permission |
|---------|-------------|------------|
| `/faction` | Open faction GUI | All |
| `/faction create <name>` | Create faction | All |
| `/faction disband` | Disband faction | Owner |
| `/faction invite <player>` | Invite player | Officer+ |
| `/faction kick <player>` | Kick member | Officer+ |
| `/faction promote <player>` | Promote member | Co-Owner+ |
| `/faction demote <player>` | Demote member | Co-Owner+ |
| `/faction war <faction>` | Declare war | Co-Owner+ |
| `/faction alliance <faction>` | Create alliance | Co-Owner+ |
| `/faction msg <message>` | Send message | Member+ |
| `/faction chest` | Open chest | Member+ |
| `/faction home` | Teleport home | Member+ |
| `/faction homeset` | Set home | Officer+ |
| `/faction delhome` | Delete home | Officer+ |
| `/factionchat` | Toggle chat | Member+ |

---

## Configuration

### Member Limit

Edit `features/faction.yml`:
```yaml
max-members: 50
```

### War Settings

```yaml
war:
  max-duration: 1209600  # 14 days
  cooldown: 86400         # 1 day
  kill-points: 2
  death-points: -1
```

### Alliance Settings

```yaml
alliance:
  max-allies: 3
```

### Faction Chest Cost

Edit `features/shardshop.yml`:
```yaml
faction-chest:
  cost: 100
```

### Faction Home Cost

```yaml
faction-home:
  cost: 1000
```

---

## Tips & Strategies

### Building a Strong Faction
1. Recruit active players
2. Establish clear roles
3. Communicate regularly
4. Coordinate war efforts
5. Pool resources in faction chest

### War Strategy
1. Coordinate attacks
2. Track enemy online times
3. Stock up on gear
4. Use faction home strategically
5. Communicate in faction chat

### Alliance Tips
1. Choose allies carefully
2. Coordinate for mutual benefit
3. Share resources
4. Plan joint wars
5. Maintain good relations

---

## Troubleshooting

**Cannot create faction:**
- Check if name is already taken
- Verify name length (3-16 characters)
- Ensure not already in a faction

**Invite not working:**
- Check if player is online
- Verify player isn't in another faction
- Ensure you have invite permission

**Cannot access faction chest:**
- Verify faction purchased chest
- Check if you're a member
- Ensure chest feature is enabled

---

## See Also

- [Commands Reference](../Commands.md)
- [Economy System](Economy.md)
- [PvP & Combat](Combat.md)

