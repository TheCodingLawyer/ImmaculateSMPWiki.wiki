# Economy & Trading System

Complete guide to the economy and trading features in Immaculate SMP.

---

## Overview

Immaculate SMP features a comprehensive dual-currency economy system with:
- **Money** - Primary currency for shops and player trading
- **Shards** - Premium currency for exclusive items and features
- Secure player-to-player trading
- Advanced auction house
- Multiple shop systems

---

## Currency System

### Money

Primary server currency earned through:
- Selling items (`/sell`)
- Faction wars and PvP
- Event rewards
- Trading with players

**Starting Balance:** Configurable (default: 1000)

### Shards

Premium currency earned through:
- AFK Zone (1 shard per 15 minutes)
- Voting rewards
- Event victories
- Store purchases
- `/namemc` reward (one-time 100 shards)

**Starting Balance:** 0 shards

---

## Trading System

### Player-to-Player Trading

Secure GUI-based trading system preventing scams.

**Commands:**
- `/trade <player>` - Send trade request
- `/tradeaccept <player>` - Accept trade request

**Features:**
- Real-time item preview
- Money and shard trading
- Both players must confirm
- Combat timer restriction
- Request timeout (60 seconds)

**Trade GUI:**
```
┌─────────────────────────────────────┐
│  Your Items  │  Their Items         │
├─────────────────────────────────────┤
│  [ Place ]   │  [ Wait for ]        │
│  [ Items ]   │  [ Other ]           │
│  [ Here  ]   │  [ Player ]          │
├─────────────────────────────────────┤
│  Money: $XXX │  Money: $XXX         │
│  Shards: XXX │  Shards: XXX         │
├─────────────────────────────────────┤
│  [✗ Cancel]  │  [✓ Confirm]         │
└─────────────────────────────────────┘
```

**Usage:**
1. `/trade Steve`
2. Steve receives request
3. `/tradeaccept Steve`
4. Both place items in GUI
5. Both click confirm
6. Trade completes

**Restrictions:**
- Cannot trade during combat
- Both players must be online
- Request expires after 60 seconds
- Disabled in combat timer

---

## Auction House

Advanced auction system for selling items to the server economy.

**Commands:**
- `/auction` or `/ah` - Open auction house
- `/auction i <price>` - List item in hand

**Features:**
- Search and filter system
- Category sorting
- Price filtering
- 7-day listing duration
- Listing limits (5/6/8 based on rank)
- 5% listing fee

**Auction GUI:**
```
┌─────────────────────────────────────┐
│  [Search]  [Filter]  [Sort]         │
├─────────────────────────────────────┤
│  Item 1   Item 2   Item 3           │
│  $1000    $2500    $500              │
│                                      │
│  Item 4   Item 5   Item 6           │
│  $750     $10000   $1200             │
├─────────────────────────────────────┤
│  [← Prev]          [Next →]         │
└─────────────────────────────────────┘
```

**Listing Items:**
```
/auction i 1000
```
This lists the item in your hand for $1000.

**Listing Limits:**
- Default: 5 active listings
- Diamond rank: 6 active listings
- Netherite rank: 8 active listings

**Fees:**
- 5% listing fee (non-refundable)
- Paid upfront when listing

**Duration:**
- Listings last 7 days
- Auto-removed if not sold
- Refunded to player inventory

---

## Shop System

### Main Shop

Buy and sell items from the server shop.

**Command:** `/shop`

**Features:**
- Browse by category
- Buy items instantly
- Comprehensive item catalog
- Fixed prices

**Categories:**
- Armor & Weapons
- Tools & Resources
- Building Blocks
- Combat Items
- Spawners
- Special Items

**Available Items:**
- Maxed Netherite Armor
- Netherite/Diamond Ingots
- Totems of Undying
- Elytra
- End Crystals
- Obsidian
- Respawn Anchors
- Maces
- Wind Burst Books
- Shulker Boxes
- Ender Pearls
- Potions
- Golden Apples
- All spawner types

**Usage:**
1. `/shop`
2. Browse categories
3. Click item to purchase
4. Confirm purchase

### Shard Shop

Exclusive items purchasable with shards.

**Command:** `/shardshop` or `/ss`

**Items:**
- **Player Signature** (75 shards) - Sign items with your name
- **Faction Home** (1,000 shards) - Unlock faction home
- **Faction Chest** (100 shards) - Shared faction storage
- **Spawner Crate Key** (500 shards)
- **PvP Crate Key** (525 shards)
- **Lotus Crate Key** (550 shards)

**Usage:**
1. `/shardshop`
2. Click item
3. Confirm purchase
4. Item added to inventory

---

## Selling Items

Sell items directly for money.

**Command:** `/sell`

**How it works:**
1. Hold item in hand
2. `/sell`
3. Receive money instantly
4. Item removed from inventory

**Prices:**
- Based on configured sell prices
- Typically 50-75% of shop buy price
- View price before selling

**Restrictions:**
- Cannot sell during combat
- Cannot sell while in events
- Some items cannot be sold

---

## Economy Management

### Admin Commands

**Give Money:**
```
/givemoney <player> <amount>
```

**Give Shards:**
```
/giveshards <player> <amount>
```

**Take Money:**
```
/takemoney <player> <amount>
```

**Take Shards:**
```
/takeshards <player> <amount>
```

### Viewing Balances

Check balances in:
- `/stats` - View your stats including balance
- Scoreboard - Real-time balance display
- Chat hover - Hover over player name

---

## Vault Integration

### Setup

Enable in `config.yml`:
```yaml
economy:
  vault:
    enabled: true
    primary: false
```

**When enabled:**
- Other plugins can interact with Immaculate SMP economy
- Permission plugins show balance
- Economy commands from other plugins work

**Primary Mode:**
- Set `primary: true` to make Immaculate SMP the main economy
- Other plugins use our currency system

---

## Configuration

### Starting Balances

Edit `config.yml`:
```yaml
economy:
  starting-money: 1000
  starting-shards: 0
```

### Shop Prices

Edit `features/shop.yml`:
```yaml
items:
  DIAMOND:
    buy-price: 100
    sell-price: 75
```

### Auction Settings

Edit `features/auction.yml`:
```yaml
max-duration: 604800  # 7 days
listing-fee: 0.05     # 5%
```

### Shard Shop Items

Edit `features/shardshop.yml`:
```yaml
items:
  player-signature:
    cost: 75
    display-name: "&dPlayer Signature"
```

---

## Tips & Strategies

### Making Money
1. Farm valuable items and sell them
2. Use auction house for rare items
3. Win faction wars
4. Participate in events
5. Trade with other players

### Earning Shards
1. AFK in AFK zone
2. Vote daily for rewards
3. Win server events
4. Complete `/namemc` reward
5. Purchase from store

### Auction House Tips
1. Search for deals
2. List items at competitive prices
3. Check current listings before pricing
4. Use descriptive item names
5. Relist unsold items at lower prices

### Trading Safety
1. Always use `/trade` command
2. Verify items before confirming
3. Check player reputation
4. Never drop items for trades
5. Report suspicious behavior

---

## Troubleshooting

**Trade request not working:**
- Check if player has trades disabled in settings
- Verify both players aren't in combat
- Ensure player is online

**Auction listing failed:**
- Check if you've reached listing limit
- Verify you have money for listing fee
- Ensure item is tradeable

**Cannot sell item:**
- Check if in combat
- Verify item has a sell price
- Ensure not in an event

---

## See Also

- [Commands Reference](../Commands.md)
- [Permissions Guide](../Permissions.md)
- [Configuration](../Configuration.md)

