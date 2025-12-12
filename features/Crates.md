# Crate System

Complete guide to the crate system in Immaculate SMP.

---

## Overview

The crate system provides:
- **Unlimited crate creation** - Create as many crates as needed
- **Full GUI editor** - Visual reward management
- **Hologram integration** - DecentHolograms/HolographicDisplays support
- **Opening animations** - Customizable reward reveal
- **Database persistence** - All crates saved to database
- **Easy management** - Create, edit, delete via commands and GUI

---

## Crate Types (Default)

### Keyall Crate

Automatically awarded every hour of playtime.

**Default Rewards:**
- Diamond Armor Pieces
- 4x Golden Apples
- Diamond Tools (Sword/Pickaxe/Axe)
- Diamonds (8-16)
- $1,000 cash
- Totem of Undying (x1)
- Iron (x32)

### Spawner Crate

Purchasable with shards (500 shards).

**Rewards:**
- All spawner types from shop
- Zombie Spawner
- Skeleton Spawner
- Creeper Spawner
- Enderman Spawner
- Slime Spawner
- Blaze Spawner
- Breeze Spawner
- Shulker Spawner
- Wither Skeleton Spawner
- Ghast Spawner
- Iron Golem Spawner

**Note:** Spawners are indestructible unless mined with Diamond Pickaxe or better.

### PvP Crate

Purchasable with shards (525 shards).

**Choice System:** Player chooses cosmetic OR custom item.

**PvP Items:**
- Unbreakable PvP Armor Set
- PvP Shield (Unbreakable)
- PvP Axe (Sharpness VI)
- PvP Sword (10% Wither on crit)
- PvP Mace (Max Density, Wind Burst I, 7% armor ignore)
- PvP Bow (Power VI, Infinity)
- PvP Crossbow (Infinity, Max Enchants)
- PvP Elytra (Reduced kinetic damage)
- PvP Web (Placeable infinite web, 10 max, 20s cooldown)

### Lotus Crate

Premium crate purchasable with shards (550 shards).

**Choice System:** Player chooses cosmetic OR Lotus item.

**Lotus Items:**
- **Lotus Katana** - Teleport 8 blocks, 20s cooldown
- **Lotus Pickaxe** - Fortune IV
- **Kanigawa Hook** - Grappling hook, 12 blocks, 20s cooldown
- **Builder Set** - 4-piece armor with special abilities
- **Lotus Flower** - Ultra-rare (5% drop), full heal + buffs
- **Lotus Armor Set** - Max enchants with special abilities

---

## Player Commands

### Claiming Keys

```
/keyclaim
```

Claims any keys purchased from store.

### Opening Crates

```
/opencrate <crateId>
```

Opens a crate if you have a key.

**Example:**
```
/opencrate pvp
/opencrate lotus
/opencrate spawner
```

### Opening Animation

1. Right-click crate hologram or use command
2. Key consumed from inventory
3. Animation plays (spinning items)
4. Reward revealed with effects
5. Item added to inventory

---

## Creating Crates (Admin)

### Basic Creation

```
/createcrate <id> <displayName>
```

**Example:**
```
/createcrate starter "Starter Crate"
/createcrate legendary "Legendary Crate"
```

**Parameters:**
- `id` - Unique identifier (lowercase, no spaces)
- `displayName` - Display name (supports color codes)

### Opening Crate Editor

```
/crateeditor
```

Opens the crate management GUI:

```
┌─────────────────────────────────────┐
│      Crate Manager                   │
├─────────────────────────────────────┤
│  [Starter]  [PvP]  [Lotus]          │
│                                      │
│  [Spawner]  [Keyall]                │
│                                      │
│  [+ Create New]                      │
└─────────────────────────────────────┘
```

---

## Crate Editor GUI

Click any crate in `/crateeditor` to open its configuration:

```
┌─────────────────────────────────────┐
│      Edit: Starter Crate             │
├─────────────────────────────────────┤
│  Name: [Starter Crate]               │
│  Animation: [SPIN]                   │
│  Hologram: [Enabled]                 │
│                                      │
│  ─── Rewards ───                     │
│  [Item 1] [Item 2] [Item 3]         │
│  50%      25%      25%               │
│                                      │
│  [+ Add Reward]                      │
│                                      │
│  [Save]  [Delete]  [Cancel]          │
└─────────────────────────────────────┘
```

### Editing Rewards

1. Click reward slot
2. Place item in editor GUI
3. Set reward properties:
   - Chance percentage
   - Quantity
   - Display name
   - Lore
4. Click confirm
5. Reward added to crate

### Reward Properties

**Chance:**
- Percentage chance (0-100%)
- Total can exceed 100%
- Normalized on selection

**Quantity:**
- Stack size (1-64)
- Multiple stacks possible

**Custom Display:**
- Custom name (color codes supported)
- Custom lore (multi-line)
- Enchantment glow

---

## Hologram Integration

### Supported Plugins

- DecentHolograms
- HolographicDisplays

### Setting Up Holograms

1. Place crate location
2. Create crate via `/createcrate`
3. Set hologram location:
```
/setcratehologram <crateId>
```

4. Hologram automatically appears with:
   - Crate name
   - Click to open text
   - Particle effects
   - Floating animation

### Hologram Format

```
     ✦ Starter Crate ✦
   
   Right-Click to Open
   
   Key Required
```

### Removing Holograms

Holograms automatically removed when:
- Crate is deleted
- Hologram location changed
- Plugin disabled

---

## Crate Placement

### Physical Crates

Place crates as interactable blocks:

1. Get crate block:
```
/givecrate <player> <crateId>
```

2. Place block in world
3. Hologram automatically spawns
4. Players right-click to open

### Protection

Crate blocks are:
- Unbreakable (survival)
- Protected from explosions
- Protected from pistons
- Marked in database

---

## Managing Crates

### Editing Existing Crates

```
/crateeditor
```

Then click crate to edit.

### Deleting Crates

In crate editor, click "Delete" button.

**Warning:** This permanently removes:
- Crate configuration
- All rewards
- Holograms
- Physical crate blocks

### Giving Keys

```
/givecrate <player> <crateId> <amount>
```

**Example:**
```
/givecrate Steve pvp 5
```

Gives 5 PvP crate keys to Steve.

---

## Animation Types

### SPIN (Default)

Items spin rapidly, slowing to reveal reward.

### CSGO

Counter-Strike style horizontal scroll.

### ROULETTE

Wheel-style selection animation.

### INSTANT

No animation, instant reward.

### Configuration

Set in crate editor or config file:
```yaml
animation: SPIN
duration: 3  # seconds
```

---

## Configuration

### Crate Files

Located in `plugins/ImmaculateSMP/crates/`

**Example: starter.yml**
```yaml
id: starter
display-name: "&aStarter Crate"
description:
  - "&7Contains starter items"
  - "&7for new players"

animation:
  type: SPIN
  duration: 3

hologram:
  enabled: true
  location:
    world: world
    x: 100
    y: 65
    z: 100
  lines:
    - "&a✦ Starter Crate ✦"
    - "&7Right-Click to Open"
    - "&eKey Required"

rewards:
  diamond_sword:
    item:
      material: DIAMOND_SWORD
      amount: 1
      name: "&bStarter Sword"
      enchantments:
        - SHARPNESS:5
    chance: 50.0
  
  golden_apple:
    item:
      material: GOLDEN_APPLE
      amount: 4
    chance: 25.0
  
  diamonds:
    item:
      material: DIAMOND
      amount: 16
    chance: 25.0
```

### Global Settings

Edit `features.yml`:
```yaml
features:
  crates:
    enabled: true
    hologram-plugin: decentholograms
    default-animation: SPIN
```

---

## Key Management

### Key Items

Keys are special items with:
- Custom display name
- Crate identifier in NBT
- Undroppable
- Unstackable (each is unique)

### Key Format

```
Item: TRIPWIRE_HOOK
Name: "&a✦ Starter Crate Key ✦"
Lore:
  - "&7Right-click crate to open"
  - "&7or use /opencrate starter"
NBT: {crateId: "starter"}
```

### Store Integration

Keys automatically claimed via `/keyclaim` when purchased from store.

---

## Best Practices

### For Server Owners

1. **Balance rewards** - Don't make crates too OP
2. **Set appropriate chances** - Rare items should be rare
3. **Test before release** - Verify all rewards work
4. **Use holograms** - Better player experience
5. **Monitor economy** - Adjust prices as needed

### For Players

1. **Claim keys regularly** - Use `/keyclaim`
2. **Save rare keys** - Don't open immediately
3. **Check rewards** - View crate contents before opening
4. **Report issues** - Help improve system

---

## Troubleshooting

**Key not working:**
- Verify key matches crate ID
- Check if crate exists
- Ensure crate is enabled

**Hologram not appearing:**
- Check hologram plugin installed
- Verify location set correctly
- Reload plugin

**Reward not received:**
- Check inventory space
- Verify reward configured correctly
- Contact admin if persists

---

## See Also

- [Crate Setup Guide](../guides/Crate-Setup.md)
- [Economy System](Economy.md)
- [Commands Reference](../Commands.md)

