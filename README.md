# Immaculate SMP Wiki

**Version:** 0.9.0 BETA  
**Release Date:** December 12, 2025  
**Minecraft Version:** 1.21.x

Welcome to the official Immaculate SMP documentation. This comprehensive wiki covers all features, configuration, and usage of the plugin.

---

## Quick Links

### Getting Started
- [Home](Home.md) - Plugin overview and features
- [Installation Guide](Installation.md) - Setup instructions
- [Configuration](Configuration.md) - Complete configuration reference
- [Commands](Commands.md) - All commands and usage
- [Permissions](Permissions.md) - Permission nodes and setup

### Feature Documentation

#### Core Systems
- [Economy & Trading](features/Economy.md) - Dual-currency system, shops, auction
- [Faction System](features/Factions.md) - Clans, wars, alliances
- [Teleportation](features/Teleportation.md) - Homes, TPA, RTP, spawn

#### PvP & Events
- [Event System](features/Events.md) - 6 event types with full isolation
- [Duel System](features/Duels.md) - 1v1 combat arenas
- [Combat Timer](features/Combat.md) - Combat logging protection

#### Rewards & Items
- [Crate System](features/Crates.md) - Unlimited crate creation
- [Kit System](features/Kits.md) - Custom kit management
- [Custom Items & Index](features/Items.md) - Item tracking

#### Utilities
- [Settings & Stats](features/Utilities.md) - Player preferences and statistics
- [Cosmetic System](features/Cosmetics.md) - Item skins and appearances

### Setup Guides
- [Initial Setup](guides/Setup-Guide.md) - First-time configuration
- [Economy Setup](guides/Economy-Setup.md) - Configure shops and prices
- [Event Setup](guides/Event-Setup.md) - Create and manage events
- [Crate Setup](guides/Crate-Setup.md) - Design reward crates
- [Kit Setup](guides/Kit-Setup.md) - Build custom kits
- [Permissions Setup](guides/Permissions-Guide.md) - Configure player permissions
- [FAQ](guides/FAQ.md) - Frequently asked questions

---

## Feature Highlights

### Economy System
Two-currency economy with Money and Shards. Includes trading, auction house, multiple shops, and secure player-to-player trading.

### Faction System
Complete clan management with roles, wars, alliances, shared storage, faction homes, and competitive leaderboards.

### Event System
Six unique event types supporting unlimited concurrent events, multi-world isolation, cross-server play, and automatic inventory management.

### Crate System
Unlimited crate creation with GUI editor, hologram integration, opening animations, and comprehensive reward management.

### Kit System
Fully customizable kits with GUI editor, rank-based permissions, cooldown management, and easy administration.

### Teleportation
Multiple homes, random teleport, TPA requests, spawn points, and AFK zones with intelligent cooldown and safety systems.

---

## System Requirements

- **Minecraft:** 1.21.x
- **Server Software:** Paper, Purpur, or Paper-based fork
- **Java:** Version 21 or higher
- **RAM:** Minimum 2GB (4GB+ recommended)

### Optional Dependencies
- Vault - Economy integration
- ItemsAdder / Nexo - Custom items
- Multiverse-Core - Multi-world events
- BungeeCord / Velocity - Cross-server support

---

## Installation Quick Start

1. Download `ImmaculateSMP-0.9.0-BETA.jar`
2. Place in `plugins/` folder
3. Start server
4. Configure in `plugins/ImmaculateSMP/`
5. Set spawn: `/spawn set`
6. Setup permissions
7. Test with `/shop` and `/stats`

[Full Installation Guide →](Installation.md)

---

## Support

### Getting Help
1. Check the [FAQ](guides/FAQ.md)
2. Review relevant feature documentation
3. Verify configuration files
4. Check console for errors
5. Report issues on GitHub

### Reporting Issues
When reporting bugs, include:
- Plugin version
- Server version
- Error logs
- Steps to reproduce
- Expected vs actual behavior

---

## Version Information

### 0.9.0 BETA (December 12, 2025)
Initial beta release featuring:
- Complete economy system with dual currency
- Full faction management and warfare
- Six unique event types
- Unlimited crate and kit creation
- Comprehensive teleportation suite
- Player settings and statistics
- Custom item tracking
- Cosmetic system foundation
- Multi-world and cross-server support
- Database persistence (SQLite/MySQL)

---

## Documentation Structure

```
wiki/
├── Home.md                    # Main overview
├── Installation.md            # Setup guide
├── Commands.md                # Command reference
├── Permissions.md             # Permission nodes
├── Configuration.md           # Config guide
├── features/                  # Feature documentation
│   ├── Economy.md
│   ├── Factions.md
│   ├── Events.md
│   ├── Crates.md
│   ├── Kits.md
│   ├── Teleportation.md
│   ├── Duels.md
│   ├── Combat.md
│   ├── Items.md
│   ├── Utilities.md
│   └── Cosmetics.md
└── guides/                    # Setup guides
    ├── Setup-Guide.md
    ├── Economy-Setup.md
    ├── Event-Setup.md
    ├── Crate-Setup.md
    ├── Kit-Setup.md
    ├── Permissions-Guide.md
    └── FAQ.md
```

---

## Contributing

Found an error in the documentation? Want to improve clarity? Contributions are welcome!

---

## License

Copyright © 2025 KenjiStudios. All rights reserved.

---

**Need Help?** Start with the [Installation Guide](Installation.md) or [FAQ](guides/FAQ.md)

