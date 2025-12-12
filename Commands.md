# Commands Reference

Complete list of all commands available in Immaculate SMP.

---

## Main Commands

| Command | Description | Permission | Aliases |
|---------|-------------|------------|---------|
| `/immaculate` | Main plugin command | `immaculate.admin` | `/ismp`, `/immaculatesmp` |
| `/immaculate reload` | Reload configurations | `immaculate.admin` | - |
| `/immaculate features` | List all features | `immaculate.admin` | - |
| `/immaculate version` | Show plugin version | `immaculate.admin` | - |

---

## Economy & Trading

### Trade System

| Command | Description | Permission | Aliases |
|---------|-------------|------------|---------|
| `/trade <player>` | Send trade request to player | `immaculate.trade` | - |
| `/tradeaccept <player>` | Accept trade request | `immaculate.trade` | - |

**Usage Example:**
```
/trade Steve
/tradeaccept Steve
```

### Auction House

| Command | Description | Permission | Aliases |
|---------|-------------|------------|---------|
| `/auction` | Open auction house GUI | `immaculate.auction` | `/ah`, `/auctionhouse` |
| `/auction i <price>` | Auction item in hand | `immaculate.auction.sell` | - |

**Usage Examples:**
```
/auction              # Browse auctions
/auction i 1000       # Auction item for $1000
```

### Shop Systems

| Command | Description | Permission | Aliases |
|---------|-------------|------------|---------|
| `/shop` | Open main shop | `immaculate.shop` | - |
| `/shardshop` | Open shard shop | `immaculate.shardshop` | `/ss` |
| `/sell` | Sell item in hand | `immaculate.sell` | - |

---

## Faction System

| Command | Description | Permission | Aliases |
|---------|-------------|------------|---------|
| `/faction` | Open faction GUI | `immaculate.faction` | `/f`, `/factions`, `/clan` |
| `/faction create <name>` | Create a faction | `immaculate.faction.create` | - |
| `/faction invite <player>` | Invite player | `immaculate.faction.invite` | - |
| `/faction kick <player>` | Kick member | `immaculate.faction.kick` | - |
| `/faction promote <player>` | Promote member | `immaculate.faction.promote` | - |
| `/faction demote <player>` | Demote member | `immaculate.faction.demote` | - |
| `/faction disband` | Disband faction | `immaculate.faction.disband` | - |
| `/faction war <faction>` | Declare war | `immaculate.faction.war` | - |
| `/faction alliance <faction>` | Send alliance request | `immaculate.faction.alliance` | - |
| `/faction msg <message>` | Message faction | `immaculate.faction.chat` | - |
| `/faction chest` | Open faction chest | `immaculate.faction.chest` | - |
| `/faction home` | Teleport to faction home | `immaculate.faction.home` | - |
| `/faction homeset` | Set faction home | `immaculate.faction.sethome` | - |
| `/faction delhome` | Delete faction home | `immaculate.faction.delhome` | - |
| `/factionchat` | Toggle faction chat | `immaculate.faction.chat` | `/fc` |

**Usage Examples:**
```
/faction create Warriors
/faction invite Steve
/faction war Enemies
/faction home
```

---

## Teleportation

### Home System

| Command | Description | Permission | Aliases |
|---------|-------------|------------|---------|
| `/sethome [number]` | Set home at location | `immaculate.home.set` | - |
| `/delhome <number>` | Delete home | `immaculate.home.delete` | - |
| `/home [number]` | Teleport to home or open GUI | `immaculate.home` | - |

**Usage Examples:**
```
/sethome 1           # Set home #1
/home 1              # Teleport to home #1
/home                # Open home GUI
/delhome 1           # Delete home #1
```

### TPA System

| Command | Description | Permission | Aliases |
|---------|-------------|------------|---------|
| `/tpa <player>` | Send teleport request | `immaculate.tpa` | - |
| `/tpaccept` | Accept teleport request | `immaculate.tpa` | `/tpyes` |

**Usage Example:**
```
/tpa Steve
/tpaccept
```

### Other Teleportation

| Command | Description | Permission | Aliases |
|---------|-------------|------------|---------|
| `/rtp [dimension]` | Random teleport | `immaculate.rtp` | `/randomtp`, `/wild` |
| `/spawn` | Teleport to spawn | `immaculate.spawn` | - |
| `/afk` | Teleport to AFK zone | `immaculate.afk` | - |

**Usage Examples:**
```
/rtp                 # RTP in current dimension
/rtp nether          # RTP in Nether
/rtp end             # RTP in End
/spawn
/afk
```

---

## PvP & Combat

### Duel System

| Command | Description | Permission | Aliases |
|---------|-------------|------------|---------|
| `/duel <player>` | Send duel request | `immaculate.duel` | `/1v1` |
| `/duel accept` | Accept duel request | `immaculate.duel` | - |
| `/duel deny` | Deny duel request | `immaculate.duel` | - |
| `/duel leave` | Leave current duel | `immaculate.duel` | - |

**Usage Example:**
```
/duel Steve
/duel accept
/duel leave
```

---

## Events

| Command | Description | Permission | Aliases |
|---------|-------------|------------|---------|
| `/enterevent <template>` | Join an event | `immaculate.event.join` | `/joinevent` |
| `/leaveevent` | Leave current event | `immaculate.event.leave` | `/quitevent` |
| `/createevent <template>` | Create event (Admin) | `immaculate.event.create` | - |
| `/eventlist` | List active events | `immaculate.event.list` | `/events` |

**Event Types:**
- `crystal_pvp` - Crystal PvP event
- `mace_pvp` - Mace PvP event
- `uhc` - UHC event
- `parkour` - Parkour race
- `sumo` - Sumo wrestling
- `spleef` - Spleef competition

**Usage Examples:**
```
/createevent crystal_pvp
/enterevent crystal_pvp
/eventlist
/leaveevent
```

---

## Crate System

| Command | Description | Permission | Aliases |
|---------|-------------|------------|---------|
| `/crateeditor` | Open crate manager (Admin) | `immaculate.crate.admin` | - |
| `/createcrate <id> <name>` | Create crate (Admin) | `immaculate.crate.create` | - |
| `/opencrate <id>` | Open a crate | `immaculate.crate.open` | - |
| `/keyclaim` | Claim purchased keys | `immaculate.crate.claim` | - |

**Usage Examples:**
```
/createcrate starter "Starter Crate"
/crateeditor
/opencrate starter
/keyclaim
```

---

## Kit System

| Command | Description | Permission | Aliases |
|---------|-------------|------------|---------|
| `/kiteditor` | Open kit manager (Admin) | `immaculate.kit.admin` | - |
| `/createkit <id> <name>` | Create kit (Admin) | `immaculate.kit.create` | - |
| `/kit [id]` | Claim kit or open GUI | `immaculate.kit` | - |

**Usage Examples:**
```
/createkit starter "Starter Kit"
/kiteditor
/kit starter
/kit                 # Open kit GUI
```

---

## Utility Commands

### Settings & Stats

| Command | Description | Permission | Aliases |
|---------|-------------|------------|---------|
| `/settings` | Open settings GUI | `immaculate.settings` | - |
| `/stats` | View your statistics | `immaculate.stats` | - |
| `/index [player]` | View custom item collection | `immaculate.index` | - |

### Portable Stations

| Command | Description | Permission | Aliases |
|---------|-------------|------------|---------|
| `/enderchest` | Open enderchest | `immaculate.enderchest` | `/ec` |
| `/craft` | Open crafting table | `immaculate.craft` | `/workbench` |
| `/anvil` | Open anvil | `immaculate.anvil` | - |
| `/grindstone` | Open grindstone | `immaculate.grindstone` | - |
| `/smithingtable` | Open smithing table | `immaculate.smithingtable` | - |
| `/stonecutter` | Open stonecutter | `immaculate.stonecutter` | - |

### Item Management

| Command | Description | Permission | Aliases |
|---------|-------------|------------|---------|
| `/itemname <name>` | Rename item in hand | `immaculate.itemname` | `/rename` |
| `/mend` | Repair item in hand | `immaculate.mend` | `/repair` |

### Other

| Command | Description | Permission | Aliases |
|---------|-------------|------------|---------|
| `/suicide` | Kill yourself | `immaculate.suicide` | - |

---

## Cosmetic System

| Command | Description | Permission | Aliases |
|---------|-------------|------------|---------|
| `/skin apply <id>` | Apply skin to item | `immaculate.skin.apply` | - |
| `/skin remove` | Remove skin from item | `immaculate.skin.remove` | - |
| `/skin list` | List available skins | `immaculate.skin.list` | - |

**Usage Examples:**
```
/skin list
/skin apply diamond_sword_red
/skin remove
```

---

## Admin Commands

### General Admin

| Command | Description | Permission |
|---------|-------------|------------|
| `/immaculate reload` | Reload all configs | `immaculate.admin` |
| `/immaculate features` | List features | `immaculate.admin` |

### Economy Admin

| Command | Description | Permission |
|---------|-------------|------------|
| `/givemoney <player> <amount>` | Give money | `immaculate.admin.economy` |
| `/giveshards <player> <amount>` | Give shards | `immaculate.admin.economy` |
| `/takemoney <player> <amount>` | Take money | `immaculate.admin.economy` |
| `/takeshards <player> <amount>` | Take shards | `immaculate.admin.economy` |

### Event Admin

| Command | Description | Permission |
|---------|-------------|------------|
| `/createevent <template>` | Create event | `immaculate.event.create` |
| `/startevent <id>` | Start event | `immaculate.event.start` |
| `/endevent <id>` | End event | `immaculate.event.end` |
| `/deleteevent <id>` | Delete event | `immaculate.event.delete` |

---

## Command Arguments

### Placeholders
- `<required>` - Required argument
- `[optional]` - Optional argument

### Dimension Names
- `overworld` or `world`
- `nether` or `the_nether`
- `end` or `the_end`

### Event Templates
- `crystal_pvp`
- `mace_pvp`
- `uhc`
- `parkour`
- `sumo`
- `spleef`

---

## Notes

### Combat Timer
When in combat (20 seconds), the following commands are blocked:
- All teleportation commands
- `/trade`
- `/sell`
- `/auction i`
- `/mend`
- `/enderchest`

### Cooldowns
Most commands have a 3-second stand-still requirement for teleportation. Moving during this time cancels the teleport.

### Permission Inheritance
Using `immaculate.*` grants all permissions. Use `immaculate.admin` for admin-only features.

---

## See Also

- [Permissions Guide](Permissions.md)
- [Configuration](Configuration.md)
- [Feature Guides](guides/Setup-Guide.md)

