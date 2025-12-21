# Disguise System Guide

Complete guide to the disguise system with Mojang API skin integration and full configuration.

---

## 📋 Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Configuration](#configuration)
4. [Commands](#commands)
5. [Skin Fetching](#skin-fetching)
6. [Usage Examples](#usage-examples)
7. [Troubleshooting](#troubleshooting)

---

## Overview

The disguise system allows admins to configure players with custom skins that are automatically applied. The system uses real skin data from the Mojang API, ensuring authentic appearance.

### Key Features

- ✅ **Real Mojang API integration** - Fetches actual player skins
- ✅ **Admin-configurable** - Set any player as disguise target
- ✅ **Persistent** - Configuration saved in YAML
- ✅ **Automatic** - Applied on player join
- ✅ **Reversible** - Remove disguise anytime
- ✅ **Cooldown system** - Prevent spam
- ✅ **Error handling** - Graceful fallback on API errors

---

## Features

### 1. **Configure Disguise** 🔧

Set any player's skin as the disguise target:

```
/disguise configure <player_name>
```

Example:
```
/disguise configure Steve
[SUCCESS] Disguise configured as: Steve
[INFO] Skin fetched from Mojang API
[INFO] Will apply to players on join
```

### 2. **Apply Disguise** 🥸

Apply the configured disguise to yourself:

```
/disguise
```

Result:
- Skin changed to target player
- Inventory unchanged
- Stats unchanged
- Only appearance changes

### 3. **Remove Disguise** 🔄

Remove disguise and return to normal skin:

```
/undisguise
```

Result:
- Skin reverted to original
- Everything back to normal

### 4. **Auto-Application** ⚙️

If enabled in config, disguise automatically applies when player joins:

```yaml
auto-apply: true
```

---

## Configuration

### `disguise.yml`

```yaml
# Disguise Feature Configuration

# Feature Enable/Disable
enabled: true

# Admin Permission
admin-permission: "immaculate.disguise.admin"
player-permission: "immaculate.disguise.use"

# Settings
settings:
  # Auto-apply disguise on join
  auto-apply: true
  
  # Cooldown between changes (seconds)
  cooldown: 5
  
  # Cache skin data (prevent API spam)
  cache-skins: true
  
  # Cache expiry (minutes)
  cache-expiry: 60
  
  # API timeout (seconds)
  api-timeout: 10

# Configured Disguise
disguise:
  # Target player name
  target: "Steve"
  
  # Cached skin data (auto-populated)
  # texture: "base64_encoded_texture"
  # signature: "signature_data"
  
  # Last configured (timestamp)
  last-configured: 0

# Messages
messages:
  configured: "&a&l✓ &aDisguise configured as: &b{player}"
  configured-error: "&c&l✗ &cFailed to configure disguise: {reason}"
  
  applied: "&a&l✓ &aDisguise applied!"
  apply-error: "&c&l✗ &cFailed to apply disguise: {reason}"
  
  removed: "&a&l✓ &aDisguise removed!"
  remove-error: "&c&l✗ &cFailed to remove disguise: {reason}"
  
  cooldown: "&c&l✗ &cPlease wait {time} seconds!"
  
  fetching: "&e&l⟳ &eFetching skin data..."
  fetch-success: "&a&l✓ &aSkin data fetched!"
  fetch-error: "&c&l✗ &cFailed to fetch skin: {reason}"
  
  no-permission: "&c&l✗ &cYou don't have permission!"
  
  on-join: "&e&l⟳ &eApplying disguise..."
  
  info: "&b&l[DISGUISE] &b{player}'s skin: &a{target}"
```

### Configuration Options

| Option | Type | Description |
|--------|------|-------------|
| `enabled` | Boolean | Enable/disable feature |
| `auto-apply` | Boolean | Auto-apply on join |
| `cooldown` | Integer | Seconds between changes |
| `cache-skins` | Boolean | Cache API responses |
| `cache-expiry` | Integer | Cache expiry (minutes) |
| `api-timeout` | Integer | API request timeout |
| `target` | String | Current disguise target |

---

## Commands

### Admin Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/disguise configure <player>` | Set disguise target | `immaculate.disguise.admin` |
| `/disguise list` | Show current config | `immaculate.disguise.admin` |
| `/disguise reload` | Reload config | `immaculate.disguise.admin` |

### Player Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/disguise` | Apply disguise | `immaculate.disguise.use` |
| `/undisguise` | Remove disguise | `immaculate.disguise.use` |

### Tab Completion

```
/disguise [Tab] → configure, list, reload, apply, remove
/disguise configure [Tab] → online player names
```

---

## Skin Fetching

### How It Works

1. **Admin runs:** `/disguise configure Steve`
2. **System:**
   - Fetches Steve's UUID from Mojang API
   - Gets Steve's skin data
   - Caches it locally
   - Saves to `disguise.yml`
3. **Players on join:**
   - Automatically get disguise applied
   - Uses cached skin data
   - Instant application

### API Integration

**Endpoints Used:**
- Mojang API: `https://api.mojang.com/users/profiles/minecraft/`
- Session API: `https://sessionserver.mojang.com/session/minecraft/profile/`

**Data Fetched:**
- Player UUID
- Texture base64
- Signature data
- Timestamp

### Caching

**Benefits:**
- Reduces API calls
- Faster skin application
- Works offline (if cached)
- Prevents API rate limiting

**Cache Config:**
```yaml
settings:
  cache-skins: true
  cache-expiry: 60  # 1 hour
```

### Error Handling

If API is down:
- ✅ Uses cached skin
- ✅ Shows error message
- ✅ Retries automatically
- ✅ No crash

---

## Usage Examples

### Example 1: Configure Admin Skin

**Step 1: Admin configures**
```
/disguise configure Notch
[SUCCESS] Disguise configured as: Notch
[INFO] Skin fetched from Mojang API
```

**Step 2: Player joins**
```
PlayerX joins server
[SYSTEM] Applying disguise...
PlayerX now appears as: Notch
[INFO] Only appearance changed, inventory unchanged
```

**Step 3: Player removes disguise**
```
/undisguise
[SUCCESS] Disguise removed!
PlayerX now shows original skin
```

### Example 2: Temporary Disguise

**Step 1: Configure**
```
/disguise configure HypixelPlayer
```

**Step 2: Apply and play**
```
/disguise
# Play with disguise
```

**Step 3: Remove**
```
/undisguise
# Back to normal
```

### Example 3: Auto-Apply on Join

**Config:**
```yaml
auto-apply: true
```

**What happens:**
1. Player joins server
2. System auto-applies disguise
3. Player sees: `[DISGUISE] Applying disguise...`
4. Disguise applied instantly
5. Player plays with disguise
6. Can use `/undisguise` to remove

---

## Troubleshooting

### Skin Not Fetching

**Problem:** "Failed to fetch skin"

**Causes:**
1. Mojang API is down
2. Player name doesn't exist
3. Network issues
4. Timeout

**Solutions:**
```
1. Verify player name is correct:
   /disguise configure Steve
   (not "steve" or with spaces)

2. Check internet connection

3. Retry after Mojang API comes back up

4. Increase timeout in config:
   api-timeout: 20
```

### Disguise Not Applying

**Problem:** Skin doesn't change on command

**Causes:**
1. Feature disabled
2. Wrong permission
3. No skin cached
4. API error

**Solutions:**
```yaml
# 1. Check enabled:
enabled: true

# 2. Check permission:
admin-permission: "immaculate.disguise.admin"

# 3. Re-configure:
/disguise configure <player>

# 4. Check logs for errors
```

### Disguise Not Auto-Applying

**Problem:** Players don't get disguise on join

**Causes:**
1. Auto-apply disabled
2. No skin configured
3. Skin data expired
4. Player permission missing

**Solutions:**
```yaml
# 1. Enable auto-apply:
auto-apply: true

# 2. Configure disguise:
/disguise configure Steve

# 3. Refresh cache:
/disguise reload

# 4. Check permissions:
admin-permission: "immaculate.disguise.admin"
player-permission: "immaculate.disguise.use"
```

### Permission Issues

**Problem:** "/disguise command not found"

**Causes:**
1. Feature not registered
2. Missing permission
3. Plugin not loaded

**Solutions:**
```
1. Check plugin loaded:
   /plugins

2. Check permission:
   immaculate.disguise.admin
   immaculate.disguise.use

3. Reload plugin:
   /reload confirm
```

### API Rate Limiting

**Problem:** "API rate limit exceeded"

**Solution:**
```yaml
settings:
  cache-skins: true        # Enable caching
  cache-expiry: 120        # Increase cache time
  api-timeout: 15          # Increase timeout
```

Caching prevents repeated API calls!

### Performance Issues

**Problem:** Server lag when applying disguise

**Causes:**
1. API call blocking
2. Too many players
3. Network slow

**Solutions:**
```yaml
settings:
  cache-skins: true        # Use cache
  cache-expiry: 120        # Keep cache longer
  api-timeout: 20          # Wait longer if needed

# Or run async:
# System already runs async by default
```

---

## Best Practices

1. **Use real player names:**
   - `/disguise configure Steve` ✅
   - `/disguise configure steve` ❌ (case sensitive)
   - `/disguise configure "fake player"` ❌ (won't exist)

2. **Configure once:**
   - Configure target once
   - Reuse for all players
   - No need to reconfigure

3. **Check cache:**
   - If skin updates, reload
   - `/disguise reload`
   - Cache updates automatically

4. **Test before deploying:**
   - Test on small group first
   - Check permissions work
   - Verify appearance correct

5. **Monitor performance:**
   - Check for API errors in logs
   - Monitor server TPS
   - Cache aggressively

---

## Permissions

```yaml
# Admin can configure disguise
immaculate.disguise.admin:
  description: "Configure player disguises"
  default: op

# Player can use disguise
immaculate.disguise.use:
  description: "Use disguise command"
  default: true

# Admin can reload
immaculate.disguise.reload:
  description: "Reload disguise config"
  default: op
```

---

## Database Storage

Disguise data is stored in SQLite:

```
Database: plugins/ImmaculateSMP/data.db
Table: player_disguises

Columns:
- player_uuid (TEXT)
- target_player (TEXT)
- applied (BOOLEAN)
- timestamp (INTEGER)
```

This allows:
- ✅ Persistent configuration
- ✅ Per-player disguise tracking
- ✅ Quick lookup on join
- ✅ Historical data

---

## API Reference

### Java API

```java
// Get disguise manager
DisguiseManager disguiseManager = plugin.getDisguiseManager();

// Apply disguise
disguiseManager.applyDisguise(player);

// Remove disguise
disguiseManager.removeDisguise(player);

// Fetch skin
SkinData skinData = disguiseManager.fetchSkinData("Steve");

// Get current config
String targetPlayer = disguiseManager.getConfiguredPlayer();
```

---

## Support

- **Issues:** GitHub Issues
- **Questions:** Discord/Forum
- **Bug Report:** Include config and logs

---

## Technical Details

### Files Involved

- `DisguiseFeature.java` - Command handler
- `DisguiseManager.java` - Core logic
- `DisguiseConfig.java` - Configuration
- `SkinFetcher.java` - Mojang API
- `DisguiseListener.java` - Event handler
- `disguise.yml` - Configuration file

### Libraries Used

- `com.mojang.authlib` - Minecraft authentication
- `HttpURLConnection` - API requests
- `GSON` - JSON parsing

---

**Last Updated:** December 21, 2025

