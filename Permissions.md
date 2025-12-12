# Permissions Reference

Complete permissions list for Immaculate SMP with descriptions and default values.

---

## Permission Hierarchy

```
immaculate.*
├── immaculate.admin (all admin permissions)
├── immaculate.economy (all economy features)
├── immaculate.faction (all faction features)
└── immaculate.teleport (all teleportation features)
```

---

## Wildcard Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.*` | All plugin permissions | OP |
| `immaculate.admin` | All admin commands and features | OP |
| `immaculate.economy` | All economy features | true |
| `immaculate.faction` | All faction features | true |
| `immaculate.teleport` | All teleportation features | true |

---

## Main Commands

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.command` | Use `/immaculate` command | OP |
| `immaculate.reload` | Reload configurations | OP |
| `immaculate.features` | View feature list | OP |
| `immaculate.version` | View plugin version | OP |

---

## Economy & Trading

### Trade System

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.trade` | Send and accept trade requests | true |
| `immaculate.trade.bypass` | Bypass trade restrictions | OP |

### Auction House

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.auction` | Browse auction house | true |
| `immaculate.auction.sell` | List items on auction | true |
| `immaculate.auction.buy` | Purchase from auction | true |
| `immaculate.auction.limit.5` | 5 auction slots (default) | true |
| `immaculate.auction.limit.6` | 6 auction slots | false |
| `immaculate.auction.limit.8` | 8 auction slots | false |
| `immaculate.auction.bypass` | Unlimited auction slots | OP |

### Shop Systems

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.shop` | Access main shop | true |
| `immaculate.shardshop` | Access shard shop | true |
| `immaculate.sell` | Sell items | true |
| `immaculate.sell.bypass` | Sell in combat | OP |

---

## Faction System

### Basic Faction

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.faction` | Use faction features | true |
| `immaculate.faction.create` | Create factions | true |
| `immaculate.faction.join` | Join factions | true |
| `immaculate.faction.leave` | Leave factions | true |

### Faction Management

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.faction.invite` | Invite players | true |
| `immaculate.faction.kick` | Kick members | true |
| `immaculate.faction.promote` | Promote members | true |
| `immaculate.faction.demote` | Demote members | true |
| `immaculate.faction.disband` | Disband faction | true |

### Faction Features

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.faction.chat` | Use faction chat | true |
| `immaculate.faction.chest` | Access faction chest | true |
| `immaculate.faction.home` | Use faction home | true |
| `immaculate.faction.sethome` | Set faction home | true |
| `immaculate.faction.delhome` | Delete faction home | true |

### Faction PvP

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.faction.war` | Declare wars | true |
| `immaculate.faction.alliance` | Create alliances | true |
| `immaculate.faction.truce` | Propose truces | true |

---

## Teleportation

### Home System

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.home` | Teleport to homes | true |
| `immaculate.home.set` | Set home locations | true |
| `immaculate.home.delete` | Delete homes | true |
| `immaculate.home.limit.2` | 2 homes (default) | true |
| `immaculate.home.limit.5` | 5 homes (VIP) | false |
| `immaculate.home.limit.10` | 10 homes (Premium) | false |
| `immaculate.home.bypass` | Unlimited homes | OP |

### TPA System

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.tpa` | Send teleport requests | true |
| `immaculate.tpa.accept` | Accept requests | true |
| `immaculate.tpa.bypass` | Instant teleport | OP |

### Other Teleportation

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.rtp` | Random teleport | true |
| `immaculate.rtp.bypass` | No cooldown | OP |
| `immaculate.spawn` | Teleport to spawn | true |
| `immaculate.afk` | Teleport to AFK zone | true |

---

## PvP & Combat

### Duel System

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.duel` | Use duel system | true |
| `immaculate.duel.send` | Send duel requests | true |
| `immaculate.duel.accept` | Accept duels | true |
| `immaculate.duel.settings` | Customize duel settings | true |

### Combat

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.combat.bypass` | Bypass combat timer | OP |
| `immaculate.combat.notify` | See combat notifications | true |

---

## Events

### Player Event Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.event.join` | Join events | true |
| `immaculate.event.leave` | Leave events | true |
| `immaculate.event.list` | List events | true |

### Admin Event Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.event.create` | Create events | OP |
| `immaculate.event.start` | Start events | OP |
| `immaculate.event.end` | End events | OP |
| `immaculate.event.delete` | Delete events | OP |
| `immaculate.event.admin` | Full event control | OP |

---

## Crate System

### Player Crate Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.crate.open` | Open crates | true |
| `immaculate.crate.claim` | Claim keys | true |

### Admin Crate Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.crate.create` | Create crates | OP |
| `immaculate.crate.edit` | Edit crates | OP |
| `immaculate.crate.delete` | Delete crates | OP |
| `immaculate.crate.admin` | Full crate editor access | OP |
| `immaculate.crate.givekey` | Give keys to players | OP |

---

## Kit System

### Player Kit Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.kit` | Use kit command | true |
| `immaculate.kit.claim` | Claim kits | true |

### Specific Kit Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.kit.starter` | Access starter kit | true |
| `immaculate.kit.vip` | Access VIP kits | false |
| `immaculate.kit.premium` | Access premium kits | false |

**Note:** Kit permissions are customizable. Use format: `immaculate.kit.<kit-id>`

### Admin Kit Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.kit.create` | Create kits | OP |
| `immaculate.kit.edit` | Edit kits | OP |
| `immaculate.kit.delete` | Delete kits | OP |
| `immaculate.kit.admin` | Full kit editor access | OP |
| `immaculate.kit.bypass` | Bypass cooldowns | OP |

---

## Utility Commands

### Settings & Stats

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.settings` | Access settings GUI | true |
| `immaculate.stats` | View statistics | true |
| `immaculate.stats.others` | View other player stats | OP |
| `immaculate.index` | View item index | true |
| `immaculate.index.others` | View other player index | true |

### Portable Stations

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.enderchest` | Open enderchest | true |
| `immaculate.craft` | Portable crafting table | true |
| `immaculate.anvil` | Portable anvil | true |
| `immaculate.grindstone` | Portable grindstone | true |
| `immaculate.smithingtable` | Portable smithing table | true |
| `immaculate.stonecutter` | Portable stonecutter | true |

### Item Management

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.itemname` | Rename items | true |
| `immaculate.mend` | Repair items | true |
| `immaculate.mend.bypass` | Repair in combat | OP |

### Other Utilities

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.suicide` | Use suicide command | true |

---

## Cosmetic System

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.skin` | Use skin system | true |
| `immaculate.skin.apply` | Apply skins | true |
| `immaculate.skin.remove` | Remove skins | true |
| `immaculate.skin.list` | List available skins | true |
| `immaculate.skin.bypass` | Use any skin | OP |

---

## Admin Permissions

### Economy Admin

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.admin.economy` | Manage economy | OP |
| `immaculate.admin.givemoney` | Give money to players | OP |
| `immaculate.admin.giveshards` | Give shards to players | OP |
| `immaculate.admin.takemoney` | Take money from players | OP |
| `immaculate.admin.takeshards` | Take shards from players | OP |

### General Admin

| Permission | Description | Default |
|------------|-------------|---------|
| `immaculate.admin.bypass` | Bypass all restrictions | OP |
| `immaculate.admin.notify` | Receive admin notifications | OP |

---

## Permission Setup Examples

### LuckPerms Setup

#### Default Group
```
lp group default permission set immaculate.economy true
lp group default permission set immaculate.faction true
lp group default permission set immaculate.teleport true
lp group default permission set immaculate.home.limit.2 true
```

#### VIP Group
```
lp group vip permission set immaculate.home.limit.5 true
lp group vip permission set immaculate.auction.limit.6 true
lp group vip permission set immaculate.kit.vip true
```

#### Premium Group
```
lp group premium permission set immaculate.home.limit.10 true
lp group premium permission set immaculate.auction.limit.8 true
lp group premium permission set immaculate.kit.premium true
```

#### Admin Group
```
lp group admin permission set immaculate.admin true
```

### PermissionsEx Setup

#### Default Group
```
pex group default add immaculate.economy
pex group default add immaculate.faction
pex group default add immaculate.teleport
pex group default add immaculate.home.limit.2
```

#### VIP Group
```
pex group vip add immaculate.home.limit.5
pex group vip add immaculate.auction.limit.6
pex group vip add immaculate.kit.vip
```

#### Admin Group
```
pex group admin add immaculate.admin
```

---

## Default Permission Values

- **true** - All players have this permission by default
- **false** - Players need explicit permission grant
- **OP** - Only server operators have this permission

---

## Notes

### Limit Permissions
For homes and auction slots, only the highest limit permission applies. Don't grant multiple limit permissions to the same user.

**Example:**
```
# Correct
lp user Steve permission set immaculate.home.limit.5 true

# Incorrect (conflicting)
lp user Steve permission set immaculate.home.limit.2 true
lp user Steve permission set immaculate.home.limit.5 true
```

### Bypass Permissions
Bypass permissions allow circumventing cooldowns, combat timers, and other restrictions. Grant carefully!

### Custom Kit Permissions
When creating custom kits, you can set any permission requirement:
- Format: `immaculate.kit.<kit-id>`
- Example: `immaculate.kit.legendary`

---

## See Also

- [Commands Reference](Commands.md)
- [Configuration Guide](Configuration.md)
- [Permissions Setup Guide](guides/Permissions-Guide.md)

