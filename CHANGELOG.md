# 📜 Changelog

All notable changes to Immaculate SMP are documented here.

---

## [0.9.5] - December 21, 2025

### 🎮 Major Features Added

#### Event System Overhaul ✨
- **6 Fully Functional Event Types:**
  - Spleef (Break snow under players)
  - Parkour Race (First to finish line)
  - SUMO Wrestling (Tournament-style knockoff)
  - Crystal PvP (End Crystal battles)
  - Mace PvP (Mace-only combat)
  - UHC PvP (Ultra Hardcore, no regen)

- **Core Event Features:**
  - ✅ Configurable world and arena locations
  - ✅ Automatic player teleportation to events
  - ✅ Player location saving (exact return point)
  - ✅ Inventory backup and restoration
  - ✅ Countdown system (configurable)
  - ✅ Event duration control (configurable per event)
  - ✅ Reward system (money + shards)
  - ✅ Custom kit system with enchantments
  - ✅ Multi-event concurrent support
  - ✅ Winner detection and announcement

- **Event Configuration System:**
  - Complete `events.yml` with all 6 templates
  - Configurable: countdown, duration, player limits, rewards
  - Custom kit items with enchantments
  - Allowed/blocked items per event
  - Event-specific rules
  - Messages fully customizable

- **Event Commands:**
  - `/createevent <type>` - Create new event
  - `/enterevent` - Join active event
  - `/leaveevent` - Leave current event
  - `/cancelevent [id]` - Cancel event (Admin)
  - Tab completion for all event types

#### Disguise System 🥸
- **Full Skin API Integration:**
  - Real-time skin fetching from Mojang API
  - Configurable target player
  - Persistent configuration (saved to YAML)
  - Automatic skin application on player join
  - Seamless skin removal

- **Disguise Features:**
  - `/disguise` - Apply disguise
  - `/disguise configure <player>` - Set target (Admin)
  - `/undisguise` - Remove disguise
  - Admin-configurable in `disguise.yml`
  - Error handling with fallbacks
  - Per-player cooldown system

- **Technical Implementation:**
  - NMS reflection for compatibility
  - Mojang API integration (`SkinFetcher.java`)
  - Database persistence (`DisguiseManager.java`)
  - Player event listeners (`DisguiseListener.java`)

### ⚙️ Configuration Improvements

- **Enhanced Config System:**
  - Bullet-proof error handling in `FeatureConfig`
  - Comprehensive null checks
  - Default value fallbacks
  - No crashes from malformed YAML
  - Graceful degradation

- **New Configuration Files:**
  - `events.yml` - Complete event system configuration
  - `disguise.yml` - Disguise feature configuration

### 🐛 Bug Fixes

- None (0.9.5 is a new feature release)

### 📝 Documentation

- Created `EVENT_SYSTEM_COMPLETE.md` - Complete event system documentation
- Updated event types in `GameEvent.java` enum
- Added descriptions to all event types
- Full configuration examples in YAML

### 🔨 Technical Changes

- Updated `GameEvent.java` - Added 6 event types with descriptions
- Modified `EventManager.java` - Updated for all event types
- Created `SkinFetcher.java` - Mojang API integration
- Created `DisguiseManager.java` - Core disguise logic
- Created `DisguiseFeature.java` - Command handling
- Created `DisguiseConfig.java` - Configuration loading
- Created `DisguiseListener.java` - Event handling
- Enhanced `FeatureConfig.java` - Robust error handling
- Updated `build.gradle.kts` - Version bump to 0.9.5
- Added `authlib` dependency for NMS support

### 📊 Build Info

- **Version:** 0.9.5
- **JAR Size:** 450 KB
- **Build Status:** ✅ Successful
- **Minecraft Version:** 1.21.x
- **Java Version:** 21

---

## [0.9.0] - December 12, 2025

### Initial Beta Release

**Economy & Trading**
- Dual-currency system (Money & Shards)
- Secure player-to-player trading with GUI
- Advanced auction house with filters
- Custom shop system with comprehensive item catalog
- Shard shop for exclusive purchases

**Faction System**
- Complete faction management with roles
- Faction wars with 14-day timer
- Faction alliances with mutual acceptance
- Faction chest and home system
- Built-in leaderboard and scoring

**PvP & Combat**
- Customizable duel system with multiple arenas
- Combat timer with teleportation protection
- PvP arena restrictions by type
- War declarations and faction combat

**Event System**
- Unlimited event creation (6 types)
- Multi-world and cross-server support
- Automatic inventory management
- Winner rewards and announcements
- Complete database synchronization

**Crate System**
- Unlimited crate creation
- Full GUI editor for rewards
- Hologram integration
- Opening animations
- Multiple crate tiers
- Database persistence

**Kit System**
- Custom kit creation with GUI editor
- Rank-based permissions
- Cooldown management
- Easy kit administration

**Teleportation System**
- Multiple home system with rank limits
- Random teleport (RTP) with dimension support
- TPA system with requests
- Spawn and AFK zone teleportation

**Utilities**
- Portable crafting stations (/anvil, /grindstone, /enchant, etc.)
- Custom item indexing (/index)
- Player statistics (/stats)
- Settings GUI (/settings)
- Item renaming (/rename)
- Cosmetic skins (/skin)
- Leaderboard system (/leaderboard)

**Command System**
- Tab completion for all commands
- Comprehensive subcommands
- Permission-based access control
- Admin commands for management

---

## Feature Improvements Over Time

### Phase 1: Critical Commands (Complete)
- ✅ `/take` & `/give` commands for money/shards
- ✅ `/spawn set` for spawn location
- ✅ `/afk set` for AFK zone
- ✅ Utility commands fixed (anvil, grindstone, etc.)
- ✅ Tab completion for ALL commands
- ✅ `/settings` & `/stats` commands

### Phase 2: GUI & Interactions (Complete)
- ✅ GUI close buttons fixed
- ✅ Complete GUI audit
- ✅ Auction search/filter system
- ✅ ShardShop configuration-based items
- ✅ Crate system fully functional with GUI editor
- ✅ Settings GUI functional

### Phase 3: Trading & Economy (Complete)
- ✅ `/trade` command fully functional
- ✅ Trade distance control added (disabled by default)
- ✅ Trade acceptance flow fixed
- ✅ All trade GUI interactions working

### Phase 4: Faction System (Complete)
- ✅ Faction score updates working
- ✅ Faction wars with proper ending mechanism
- ✅ Mutual faction ally acceptance
- ✅ All faction commands verified

### Phase 5: Events System (Complete)
- ✅ `/enterevent` simplified (no ID needed)
- ✅ 6 Event templates created
- ✅ Event features audit complete
- ✅ New event system fully implemented (0.9.5)

### Phase 6: Duels & Arenas (Complete)
- ✅ Duel system verified
- ✅ Spawn arenas implemented

### Phase 7: Custom Items & Cosmetics (Complete)
- ✅ Custom items accessible via `/index`
- ✅ Cosmetics accessible via `/skin`

### Phase 8: Additional Features (Complete)
- ✅ 19 spawner types added to shop
- ✅ Side leaderboard implemented
- ✅ All spawner functionality working

---

## Known Limitations

- Event system requires manual location configuration (done via `/createevent` or config)
- Disguise system requires admin configuration
- Some NMS methods may need updates for future Minecraft versions
- Maximum of 50 players per event by default (configurable)

---

## Future Enhancements

- [ ] Event preset templates (pre-defined arenas)
- [ ] Automatic arena creation wizard
- [ ] Event scheduling system
- [ ] Advanced cosmetics (accessories, particles)
- [ ] Trading fees and taxes
- [ ] Faction wars leaderboard
- [ ] Custom crafting recipes
- [ ] More event types (CTF, etc.)
- [ ] Cross-server event support
- [ ] Event replay system

---

## Breaking Changes

None - 0.9.5 is fully backward compatible with 0.9.0 configurations.

---

## Update Instructions

### From 0.9.0 to 0.9.5

1. **Backup your data:**
   ```bash
   # Backup database and configs
   cp -r plugins/ImmaculateSMP plugins/ImmaculateSMP-backup
   ```

2. **Download new JAR:**
   - Get `ImmaculateSMP-0.9.5.jar`

3. **Replace old JAR:**
   - Remove `ImmaculateSMP-0.9.0.jar`
   - Add `ImmaculateSMP-0.9.5.jar`

4. **Update configurations (optional):**
   - New `events.yml` is auto-generated
   - New `disguise.yml` is auto-generated
   - Existing configs remain compatible

5. **Reload plugin:**
   ```
   /reload confirm
   # or restart server
   ```

---

## Support & Issues

- **GitHub:** https://github.com/TheCodingLawyer/ImmaculateSMP
- **Wiki:** https://github.com/TheCodingLawyer/ImmaculateSMPWiki.wiki
- **Report Issues:** Use GitHub Issues

---

## Contributors

- **KenjiStudios (Jinpo)** - Lead Developer
- **Community Testing & Feedback**

---

**Last Updated:** December 21, 2025

