# Kit System

Complete guide to the kit system in Immaculate SMP.

---

## Overview

The kit system provides:
- **Unlimited kit creation** - Create as many kits as needed
- **GUI editor** - Visual kit building
- **Rank-based permissions** - Control access by rank
- **Cooldown management** - Per-kit cooldown system
- **Easy administration** - Full management via commands and GUI
- **Auto-saving** - Changes persist automatically

---

## Player Commands

### Claiming Kits

**View Available Kits:**
```
/kit
```

Opens kit selection GUI.

**Claim Specific Kit:**
```
/kit <kitId>
```

**Example:**
```
/kit starter
/kit vip
/kit premium
```

### Kit GUI

```
┌─────────────────────────────────────┐
│      Available Kits                  │
├─────────────────────────────────────┤
│  [Starter]   [Iron]   [Gold]        │
│   Ready      5h       1d             │
│                                      │
│  [Diamond]   [Netherite]             │
│   Locked     Locked                  │
│                                      │
│  Click to claim                      │
└─────────────────────────────────────┘
```

**Kit Status:**
- **Ready** - Can claim now
- **Cooldown** - Time remaining
- **Locked** - Missing permission

---

## Creating Kits (Admin)

### Basic Creation

```
/createkit <id> <displayName>
```

**Example:**
```
/createkit starter "Starter Kit"
/createkit vip "VIP Kit"
```

**Process:**
1. Command creates kit
2. Naming wizard opens
3. Kit editor GUI opens
4. Place items in inventory slots
5. Close inventory to auto-save

### Kit Editor

```
/kiteditor
```

Opens kit management interface:

```
┌─────────────────────────────────────┐
│      Kit Manager                     │
├─────────────────────────────────────┤
│  [Starter]  [Iron]  [Gold]          │
│                                      │
│  [Diamond]  [Netherite]              │
│                                      │
│  [+ Create New]                      │
└─────────────────────────────────────┘
```

Click any kit to manage it.

---

## Kit Configuration GUI

Click a kit in `/kiteditor` to configure:

```
┌─────────────────────────────────────┐
│      Edit: Starter Kit               │
├─────────────────────────────────────┤
│  Name: [Starter Kit]                 │
│  Permission: [kit.starter]           │
│  Cooldown: [0s] (once per session)   │
│                                      │
│  [Edit Items]  [Settings]            │
│                                      │
│  [Toggle: Enabled]                   │
│  [Delete Kit]                        │
│                                      │
│  [Save]  [Cancel]                    │
└─────────────────────────────────────┘
```

### Configuration Options

**Display Name:**
- Supports color codes
- Shown in kit GUI

**Permission:**
- Custom permission node
- Format: `immaculate.kit.<id>`
- Can be changed

**Cooldown:**
- Time between claims
- Format: 1h, 1d, 1w
- 0 = no cooldown

**Enabled/Disabled:**
- Toggle kit availability
- Disabled kits don't show in GUI

---

## Editing Kit Items

In kit editor, click "Edit Items":

```
┌─────────────────────────────────────┐
│      Kit Inventory Editor            │
├─────────────────────────────────────┤
│  [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ]│
│  [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ]│
│  [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ]│
│  [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ]│
│  ─────────────────────────────────   │
│  Armor:  [Boots] [Legs] [Chest] [Helm]│
│  Offhand: [Shield]                   │
│                                      │
│  Drop items to remove • Close to save│
└─────────────────────────────────────┘
```

**Process:**
1. Place items in slots
2. Items appear exactly as placed
3. Supports custom items
4. Supports armor slots
5. Supports offhand
6. Close inventory to save

**Features:**
- Drag and drop interface
- Full inventory (36 slots)
- Armor slots
- Offhand slot
- Auto-saves on close
- Supports enchanted items
- Supports custom names/lore

---

## Default Kits

### Member Kit (Free)

**No cooldown, always available**

**Contents:**
- Chainmail Armor
- Stone Tools
- Guide Book
- Vote Book

### Iron Kit

**Weekly cooldown**

**Contents:**
- Iron Armor (Protection I)
- 8 Golden Apples
- Iron Tools
- Shield
- 5 Totems of Undying
- Water Bucket
- 8 Cobwebs
- Anvil
- 32 Steak
- Bed
- 32 XP Bottles
- 2 Stacks of Logs
- 32 Breeze Rods
- Bow + Stack of Arrows

### Gold Kit

**Weekly cooldown**

**Contents:**
- Full Diamond Armor (No Enchants)
- Full Diamond Tools (No Enchants)
- 8 Totems of Undying
- 16 Golden Apples
- 2 Stacks of Logs
- 32 XP Bottles
- 16 Cobwebs
- 1 Shulker Box
- Stack of Steak
- 32 Breeze Rods
- Water & Lava Buckets

### Diamond Kit

**Once per season**

**Contents:**
- Full Diamond God Set
- 1 Mace
- 48 Crystals & 64 Obsidian
- 8 Totems of Undying
- Maxed Diamond Tools
- Elytra + Stack of Rockets
- 1 Notch Apple
- 32 Golden Apples
- 64 XP Bottles
- Stack of Breeze Rods
- 1 Shulker Box

### Netherite Kit

**Once per season**

**Contents:**
- Full Netherite God Set
- 2 God Maces
- Stack of Crystals & Obsidian
- 6 Totems of Undying
- Maxed Netherite Tools
- Maxed Elytra + 2 Stacks Rockets
- 6 Notch Apples
- Stack of Golden Apples
- 2 Stacks of XP Bottles
- Stack of Breeze Rods
- 1 Shulker Box

---

## Kit Management

### Toggling Kits

In kit editor:
1. Click kit
2. Click "Toggle" button
3. Status changes to Enabled/Disabled

Disabled kits:
- Don't appear in `/kit` GUI
- Cannot be claimed
- Retain all configuration

### Deleting Kits

In kit editor:
1. Click kit
2. Click "Delete Kit"
3. Confirm deletion

**Warning:** This permanently removes:
- Kit configuration
- All items
- Cooldown data
- Cannot be undone

### Copying Kits

Create duplicate of existing kit:
```
/copykit <sourceId> <newId> <newName>
```

**Example:**
```
/copykit starter advanced "Advanced Starter"
```

---

## Permission System

### Default Permissions

All kits use format: `immaculate.kit.<kit-id>`

**Examples:**
- `immaculate.kit.starter` - Starter kit
- `immaculate.kit.vip` - VIP kit
- `immaculate.kit.premium` - Premium kit

### Custom Permissions

Change permission in kit settings:
```
Permission: custom.permission.node
```

Now requires that permission instead.

### Granting Permissions

**LuckPerms:**
```
/lp group default permission set immaculate.kit.starter true
/lp group vip permission set immaculate.kit.vip true
/lp group premium permission set immaculate.kit.premium true
```

**PermissionsEx:**
```
/pex group default add immaculate.kit.starter
/pex group vip add immaculate.kit.vip
```

---

## Cooldown System

### Cooldown Formats

- `0s` - No cooldown
- `1h` - 1 hour
- `1d` - 1 day  
- `1w` - 1 week
- `30d` - 30 days (season)

### Setting Cooldowns

In kit editor:
1. Click kit
2. Click "Cooldown" field
3. Enter duration
4. Click save

### Cooldown Tracking

- Per-player cooldowns
- Persists through restarts
- Database-backed
- Real-time countdown

### Bypassing Cooldowns

Admin permission:
```
immaculate.kit.bypass
```

Allows claiming any kit anytime.

---

## Configuration

### Kit Files

Located in `plugins/ImmaculateSMP/kits/`

**Example: starter.yml**
```yaml
id: starter
display-name: "&aStarter Kit"
description:
  - "&7Basic starting items"
  - "&7for new players"

permission: immaculate.kit.starter
cooldown: 0  # No cooldown

enabled: true

items:
  # Main inventory (0-35)
  0:
    material: STONE_SWORD
    amount: 1
    enchantments:
      SHARPNESS: 3
  
  1:
    material: STONE_PICKAXE
    amount: 1
    enchantments:
      EFFICIENCY: 2
  
  # ... more items
  
  # Armor slots
  armor:
    helmet:
      material: CHAINMAIL_HELMET
    chestplate:
      material: CHAINMAIL_CHESTPLATE
    leggings:
      material: CHAINMAIL_LEGGINGS
    boots:
      material: CHAINMAIL_BOOTS
  
  # Offhand
  offhand:
    material: SHIELD
```

### Global Settings

Edit `features.yml`:
```yaml
features:
  kits:
    enabled: true
    default-cooldown: 86400  # 1 day
```

---

## Best Practices

### For Server Owners

1. **Balance kits** - Don't make them too powerful
2. **Set appropriate cooldowns** - Match your server's pace
3. **Use rank tiers** - Reward donators
4. **Test kits** - Verify all items work
5. **Update seasonally** - Keep kits fresh

### Kit Design Tips

1. **Starter kits** - Basic tools and food
2. **Rank kits** - Scale with rank tier
3. **Seasonal kits** - Once per season, very powerful
4. **Event kits** - Special temporary kits
5. **Holiday kits** - Themed for holidays

---

## Commands Reference

### Player Commands

| Command | Description |
|---------|-------------|
| `/kit` | Open kit GUI |
| `/kit <id>` | Claim specific kit |

### Admin Commands

| Command | Description |
|---------|-------------|
| `/kiteditor` | Open kit manager |
| `/createkit <id> <name>` | Create new kit |
| `/copykit <source> <new> <name>` | Copy existing kit |
| `/deletekit <id>` | Delete kit |
| `/givekit <player> <id>` | Give kit to player |

---

## Troubleshooting

**Cannot claim kit:**
- Check cooldown status
- Verify permission
- Ensure kit is enabled
- Check inventory space

**Kit editor not saving:**
- Close inventory properly
- Check for errors in console
- Verify file permissions

**Items not correct:**
- Re-edit kit items
- Verify custom items work
- Check enchantments valid

---

## See Also

- [Kit Setup Guide](../guides/Kit-Setup.md)
- [Permissions Guide](../Permissions.md)
- [Commands Reference](../Commands.md)

