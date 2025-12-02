# Masks Plugin - Complete Documentation

Welcome to the **Masks Plugin** documentation! This guide covers everything you need to know about configuring and developing with the Masks plugin.

---

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Configuration Guide](#configuration-guide)
  - [Actions Configuration](#actions-configuration)
  - [Progress Bar](#progress-bar-configuration)
  - [Creating Masks](#creating-masks)
  - [Mission Functions](#mission-functions)
  - [Level Configuration](#level-configuration)
  - [Mystery Masks](#mystery-masks)
- [API Documentation](#api-documentation)
  - [Getting Started](#api-getting-started)
  - [Core API Methods](#core-api-methods)
  - [Working with Masks](#working-with-masks)
  - [Practical Examples](#api-practical-examples)
- [Creating Custom Effects](#creating-custom-effects)
  - [Basic Effect Structure](#basic-effect-structure)
  - [MaskEffect Methods](#maskeffect-methods)
  - [Complete Effect Examples](#complete-effect-examples)
- [Creating Custom Missions](#creating-custom-missions)
  - [Basic Mission Structure](#basic-mission-structure)
  - [MissionType Methods](#missiontype-methods)
  - [Complete Mission Examples](#complete-mission-examples)
- [Events Reference](#events-reference)
  - [Available Events](#available-events)
  - [Event Examples](#event-examples)
- [Commands & Permissions](#commands--permissions)

---

## Overview

### What are Masks?

Masks are special wearable items that:
- Grant effects and custom abilities
- Progress through levels by completing missions
- Use an inheritance system for efficient configuration
- Support mystery masks with random drops
- Provide a rich API for developers to extend functionality

### Key Features

- **Level Progression System** - Masks level up as players complete missions
- **Mission Types** - Various mission types (mob kills, crop farming, distance traveled, etc.)
- **Custom Effects** - Powerful custom effects beyond vanilla potion effects
- **Level Inheritance** - Efficient configuration with level inheritance
- **Mystery Masks** - Random mask drops with weighted chances
- **Developer API** - Extensive API for creating custom content
- **Event System** - Rich event system for integration with other plugins

### Requirements

- **Minecraft Version**: 1.8, 1.13 - 1.21
- **Java Version**: 16+
- **Dependencies**: [SysEngine](https://github.com/SplitBN/SYSEngine/releases), [PacketEvents](https://www.spigotmc.org/resources/packetevents-api.80279/)

---

## Quick Start

### Installation

1. Download the Masks plugin
2. Place the JAR file in your server's `plugins` folder
3. Restart your server
4. Edit the generated `masks.yml` file
5. Run `/masks reload` to apply changes

### Basic Example

Here's a simple mask configuration to get you started:

```yaml
  phoenix:
    id: phoenix
    max-level: 12
    drop-chance: 25.0
    material: PLAYER_HEAD
    display-name: '&6&l⚡ Phoenix Mask &7(Level %level%)'
    lore:
    - '&7Rise from the ashes with'
    - '&7the power of eternal flames!'
    - '%effects%'
    texture: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMjNlYjRiZDRiNTM5ZGM5ZTIzZTI4OTQxZTZkYTZjNzU5YTdhNWYzYzQ1ZGQzNmNkOGZjYTg3OWQ0MDE4In19fQ==
    model-data: 0
    # Since masks dont act as helmets, players take more damage, this is what item mask will convert to and place on player, then visually
    # override back to the mask
    helmet-item: GOLDEN_HELMET
    # Defining requirements for missions through functions, so you can have ex. quadratic equations that increase requirement for
    # that mission per level
    mission-functions:
      MOB_KILLS:
        variables-DONT-TOUCH: level
        domains:
        - level * 2
      DAMAGE_DEALT:
        variables-DONT-TOUCH: level
        domains:
        - level * 150 + (level ^ 2) * 10
    levels:
      '0':
        level: 1
        potion-effects:
        - FIRE_RESISTANCE:0
        custom-effects:
          '0':
            effect-id: PHOENIX
            parameters:
              cooldown: '120'
              chance: '0.08'
              level: '1'
              heal_amount: '6.0'
        # Define what missions are required for this level
        missions:
        - MOB_KILLS
```

---

## Configuration Guide

### Actions Configuration

The plugin uses an action system for various events. Each action can play sounds, send messages, titles, and more.
Actions are powered by [SYSEngine](https://github.com/SplitBN/SYSEngine?tab=readme-ov-file#actions)

#### On Level Up

```yaml
on-level-up:
- sendTitle: '{&6&lLEVEL UP!} {&e%mask% &7is now level &e%level%} {10} {40} {10}'
- sendMessage: '{&8&m━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━}'
- sendMessage: '{  &6&lMASK LEVEL UP!}'
- sendMessage: '{}'
- sendMessage: '{  &7Your &e%mask% &7has reached &e&lLevel %level%&7!}'
- sendMessage: '{  &7New abilities unlocked!}'
- sendMessage: '{&8&m━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━}'
- playSound: '{entity.player.levelup} {1.0} {1.0}'
- playSound: '{block.enchantment_table.use} {1.0} {1.5}'
```

#### On Mask Uncover (Mystery Masks)

```yaml
on-mask-uncover:
- sendTitle: '{&6&l✦ MASK UNLOCKED ✦} {&e%mask%} {10} {60} {20}'
- sendMessageAll: '{&8&m━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━}'
- sendMessageAll: '{  &6&l✦ MYSTERY SOLVED ✦}'
- sendMessageAll: '{}'
- sendMessageAll: '{  &e%player% &7has opened &e%mystery%}'
- sendMessageAll: '{  &7and discovered the legendary &6&l%mask%&7!}'
- sendMessageAll: '{&8&m━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━}'
- playSound: '{ui.toast.challenge_complete} {1.0} {1.0}'
- playSound: '{entity.ender_dragon.growl} {0.3} {2.0}'
```

#### On Mission Complete

```yaml
on-mission-complete:
- sendActionBar: '{&a&l✔ MISSION COMPLETE &8• &e%mission-id%}'
- sendMessage: '{&a&l✔ &7Mission completed: &e%mission-id%}'
- playSound: '{ui.toast.challenge_complete} {1.0} {1.2}'
- playSound: '{entity.experience_orb.pickup} {1.0} {1.5}'
```

#### On Max Level Reached

```yaml
on-max-level:
- sendTitle: '{&6&l⚡ MASTERY ACHIEVED ⚡} {&e%mask% &7has been perfected!} {15} {60}
    {20}'
- sendMessage: '{&8&m━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━}'
- sendMessage: '{  &6&l⚡ MASK MASTERED ⚡}'
- sendMessage: '{}'
- sendMessage: '{  &7You have reached &6&lMAX LEVEL &7with}'
- sendMessage: '{  &7your &e%mask%&7!}'
- sendMessage: '{}'
- sendMessage: '{  &7You have unlocked its &6&lfull potential&7!}'
- sendMessage: '{&8&m━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━}'
- playSound: '{ui.toast.challenge_complete} {1.0} {1.0}'
- playSound: '{entity.ender_dragon.growl} {0.5} {1.8}'
- playSound: '{entity.firework_rocket.blast} {1.0} {1.0}'
```

### Progress Bar Configuration

```yaml
progress-bar:
  symbol: "▪"
  size: 20
```

Controls how the progress bar appears in mask lore.
[Progress Bar](https://gyazo.com/252eeabea577a38ddaf0d70c61b24db7)

### Mission Lore Configuration

```yaml
mission-lore:
  - ""
  - "%progressBar%"
  - "&7&lMISSIONS &8(&e%progress%%&8)"
  - "%missions%"

#How each mission will be represented on a mask
mission-format: " &8• &7%mission-id%: &e%progress%&7/&e%goal%"

mask-completed-lore:
  - ""
  - "&a&l✔ MASK MASTERED"
```

### Effect Display Names

```yaml
# How effects will get displayed on the masks, you can provide effect id or potion effect name with the value that will be show on lore
effect-display-names:
  PHOENIX: '&6Phoenix Rebirth %level%'
  SPEED: '&eSpeed %level%'
  FIRE_RESISTANCE: '&6Fire Resistance %level%'
```

### Creating Masks

#### Basic Mask Structure

```yaml
masks:
  mask_id:
    max-level: 10
    drop-chance: 25.0
    material: PLAYER_HEAD
    display-name: "&6&lMy Mask &7(Level %level%)"
    lore:
      - "&7This is my custom mask!"
      - "&7It grants amazing powers!"
      - "%effects%"
    texture: "base64_texture_here"
    model-data: 0
    helmet-item: DIAMOND_HELMET
    mission-functions:
      MOB_KILLS:
        variables-DONT-TOUCH: level
        domains:
        - level * 100
      DAMAGE_DEALT:
        variables-DONT-TOUCH: level
        domains:
        - level * 2000
    levels:
      '0':
        level: 1
        potion-effects:
        - FIRE_RESISTANCE:0
        custom-effects:
          '0':
            effect-id: PHOENIX
            parameters:
              cooldown: '120'
              chance: '0.08'
              level: '1'
              heal_amount: '6.0'
        missions:
        - MOB_KILLS
```

#### Mask Properties

| Property | Type | Description |
|----------|------|-------------|
| `max-level` | Integer | Maximum level this mask can reach |
| `drop-chance` | Double | Drop chance percentage (used by mystery masks) |
| `material` | Material | Base item material (usually PLAYER_HEAD) |
| `display-name` | String | Display name |
| `lore` | List | Item lore (use `%effects%` to show effect list) |
| `texture` | String | Base64 texture for player heads |
| `model-data` | Integer | Custom model data value |
| `helmet-item` | Material | What helmet appears when worn |

### Mission Functions

Functions are powered by [SYSEngine](https://github.com/SplitBN/SYSEngine?tab=readme-ov-file#functions)
Mission functions use mathematical expressions to calculate goals based on level:

```yaml
    mission-functions:
      MOB_KILLS:
        variables-DONT-TOUCH: level
        domains:
        - level * 150 + (level ^ 2) * 10
      DISTANCE_TRAVELED:
        variables-DONT-TOUCH: level
        domains:
        - "level < 10: 50 * level"
        - "level < 50: 5 * level ^ 2"
        - "0.04 * sqrt(level^3)"
```

**Available Variables:** `level` - The current mask level

**Examples:**
- Linear: `level * 100` → 100, 200, 300, 400...
- Quadratic: `level ^ 2 * 50` → 50, 200, 450, 800...
- Combined: `level * 100 + (level ^ 2) * 10` → 110, 240, 390, 560...

### Level Configuration

Each mask can have multiple level configurations. The plugin uses **level inheritance**, meaning you only need to define changes at specific levels.

#### Level Inheritance Example

```yaml
levels:
  # Level 1 - Base configuration
  - level: 1
    potion-effects:
      - "SPEED:0"
    custom-effects:
      - effect-id: "PHOENIX"
        parameters:
          level: 1
          chance: 0.08
          cooldown: 120
    missions:
      - "MOB_KILLS"
  
  # Level 5 - Inherits from level 1, adds new effects
  - level: 5
    potion-effects:
      - "SPEED:0"
      - "FIRE_RESISTANCE:0"  # Added
    custom-effects:
      - effect-id: "PHOENIX"
        parameters:
          level: 2  # Upgraded
          chance: 0.12
          cooldown: 100
    missions:
      - "MOB_KILLS"
      - "DAMAGE_DEALT"  # Added
  
  # Levels 2, 3, 4 inherit effects and missions from level 1
  # Levels 6, 7, 8, 9 inherit effects and missions from level 5
```

#### Potion Effects Format

```yaml
potion-effects:
  - "EFFECT_NAME:AMPLIFIER"
```

**Examples:**
- `"SPEED:0"` - Speed I
- `"SPEED:1"` - Speed II  
- `"REGENERATION:2"` - Regeneration III

**Available Potion Effects:**
- Movement: `SPEED`, `SLOW`, `JUMP`, `SLOW_FALLING`, `DOLPHINS_GRACE`
- Combat: `INCREASE_DAMAGE`, `DAMAGE_RESISTANCE`, `FIRE_RESISTANCE`, `ABSORPTION`
- Utility: `NIGHT_VISION`, `WATER_BREATHING`, `INVISIBILITY`, `REGENERATION`
- Special: `HEALTH_BOOST`, `CONDUIT_POWER`, `LUCK`

#### Custom Effects Configuration

```yaml
custom-effects:
  - effect-id: "EFFECT_ID"
    parameters:
      param1: value1
      param2: value2
      ...
```

### Mystery Masks

Mystery masks are special items that reveal a random mask when used.

```yaml
mystery-masks:
  mystery_id:
    material: PLAYER_HEAD
    displayName: "&a&lBasic Mystery Mask &7(Level %level%)"
    lore:
      - "&7This mystery mask drops:"
      - "  &8- &7Phoenix Mask"
      - "  &8- &7Shadow Assassin Mask"
    texture: "base64_texture_here"
    modelData: 0
    dropList:
      phoenix: 0.3        # 30% weight
      shadow_assassin: 0.7  # 70% weight
```

**Drop List Weights:**
Total weight = 0.3 + 0.7 = 1.0
- phoenix: 30% chance
- shadow_assassin: 70% chance

---

## API Documentation

### API Getting Started

#### Getting the API Instance

```java
import xyz.velocity.masks.api.MaskAPI;

public class YourPlugin extends JavaPlugin {
    
    private MaskAPI maskAPI;
    
    @Override
    public void onEnable() {
        this.maskAPI = MaskAPI.getInstance();
        
        Collection<Mask> masks = maskAPI.getAllMasks();
        getLogger().info("Loaded " + masks.size() + " masks!");
    }
}
```

### Core API Methods

#### Mask Management

```java
// Register a mask
Mask customMask = Mask.builder()
    .id("custom_mask")
    .maxLevel(10)
    .displayName("&6Custom Mask")
    .material(XMaterial.PLAYER_HEAD)
    .build();
maskAPI.registerMask(customMask);

// Get a mask
Optional<Mask> maskOpt = maskAPI.getMask("phoenix");

// Get all masks
Collection<Mask> allMasks = maskAPI.getAllMasks();

// Unregister a mask
boolean removed = maskAPI.unregisterMask("mask_id");
```

#### Mission Type Management

```java
// Register a mission type
MissionType customMission = new MyCustomMission();
maskAPI.registerMissionType(customMission);

// Get a mission type
Optional<MissionType> missionOpt = maskAPI.getMissionType("MOB_KILLS");

// Get all mission types
Collection<MissionType> missions = maskAPI.getAllMissionTypes();
```

#### Effect Management

```java
// Register an effect
MaskEffect customEffect = new MyCustomEffect();
maskAPI.registerEffect(customEffect);

// Get an effect
Optional<MaskEffect> effectOpt = maskAPI.getEffect("BUBBLE");

// Get all effects
Collection<MaskEffect> effects = maskAPI.getAllEffects();
```

#### Item Operations

```java
// Check if item is a mask
ItemStack item = player.getInventory().getItemInMainHand();
if (maskAPI.isMask(item)) {
    // Item is a mask
}

// Get mask ID from item
Optional<String> maskIdOpt = maskAPI.getMaskId(item);

// Get mask level
int level = maskAPI.getMaskLevel(item);

// Get mask progress
int progress = maskAPI.getMaskProgress(item);
int goal = maskAPI.getMaskGoal(item);
```

#### Player Operations

```java
// Get worn mask
Optional<ItemStack> wornMaskOpt = maskAPI.getWornMask(player);

// Add mission progress
boolean success = maskAPI.addMissionProgress(player, "MOB_KILLS", 5);

// Create mask item
ItemStack newMask = maskAPI.createMaskItem("phoenix", 1);
if (newMask != null) {
    player.getInventory().addItem(newMask);
}
```

### Working with Masks

#### Mask Builder

```java
Mask mask = Mask.builder()
    .id("my_mask")
    .maxLevel(15)
    .dropChance(30.0)
    .material(XMaterial.PLAYER_HEAD)
    .displayName("&6&lMy Mask &7(Level %level%)")
    .lore(Arrays.asList("&7A powerful mask!", "%effects%"))
    .texture("eyJ0ZXh0dXJlcy...")
    .helmetItem(XMaterial.DIAMOND_HELMET)
    .addMissionFunction("MOB_KILLS", "level * 100", "level")
    .addLevel(MaskLevel.builder()
        .level(1)
        .addPotionEffect("SPEED:0")
        .addCustomEffect(EffectData.builder()
            .effectId("BUBBLE")
            .parameter("level", 1)
            .parameter("chance", 0.15)
            .build())
        .addMission("MOB_KILLS")
        .build())
    .build();
```

#### EffectData Builder

```java
EffectData effect = EffectData.builder()
    .effectId("PHOENIX")
    .parameter("level", 2)
    .parameter("chance", 0.12)
    .parameter("cooldown", 100)
    .parameter("heal_amount", 8.0)
    .build();
```

### API Practical Examples

#### Example 1: Reward System

```java
public class MaskRewardSystem {
    
    private final MaskAPI api = MaskAPI.getInstance();
    
    public void rewardPlayer(Player player, String maskId) {
        ItemStack mask = api.createMaskItem(maskId, 1);
        if (mask != null) {
            player.getInventory().addItem(mask);
            player.sendMessage("§aYou received a " + maskId + " mask!");
        }
    }
    
    public void giveProgressBonus(Player player, int amount) {
        Optional<ItemStack> maskOpt = api.getWornMask(player);
        if (!maskOpt.isPresent()) {
            player.sendMessage("§cYou must be wearing a mask!");
            return;
        }
        
        Optional<String> maskIdOpt = api.getMaskId(maskOpt.get());
        if (!maskIdOpt.isPresent()) return;
        
        Optional<Mask> mask = api.getMask(maskIdOpt.get());
        if (!mask.isPresent()) return;
        
        int level = api.getMaskLevel(maskOpt.get());
        MaskLevel maskLevel = mask.get().getEffectiveLevel(level);
        
        for (String missionId : maskLevel.getMissions()) {
            api.addMissionProgress(player, missionId, amount);
        }
        
        player.sendMessage("§a+" + amount + " bonus progress to all missions!");
    }
}
```

#### Example 2: Mask Statistics

```java
public void displayMaskStats(Player player, ItemStack maskItem) {
    if (!api.isMask(maskItem)) {
        player.sendMessage("§cThis is not a mask!");
        return;
    }
    
    Optional<String> maskIdOpt = api.getMaskId(maskItem);
    if (!maskIdOpt.isPresent()) return;
    
    int level = api.getMaskLevel(maskItem);
    int progress = api.getMaskProgress(maskItem);
    int goal = api.getMaskGoal(maskItem);
    
    Optional<Mask> maskOpt = api.getMask(maskIdOpt.get());
    if (!maskOpt.isPresent()) return;
    
    Mask mask = maskOpt.get();
    
    player.sendMessage("§6§l=== Mask Statistics ===");
    player.sendMessage("§7Mask: §e" + mask.getDisplayName());
    player.sendMessage("§7Level: §e" + level + "§7/§e" + mask.getMaxLevel());
    player.sendMessage("§7Progress: §e" + progress + "§7/§e" + goal);
    player.sendMessage("§7Completion: §e" + String.format("%.1f%%", (double) progress / goal * 100));
}
```

---

## Creating Custom Effects

### Basic Effect Structure

Create a class that extends `MaskEffect`:

```java
package com.yourplugin.effects;

import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import xyz.velocity.masks.api.effect.MaskEffect;
import xyz.velocity.masks.api.effect.EffectData;
import xyz.velocity.masks.api.effect.ParameterType;

import java.util.HashMap;
import java.util.Map;

public class MyCustomEffect extends MaskEffect {

    @Override
    public String getId() {
        return "MY_CUSTOM_EFFECT";
    }

    @Override
    public String getDisplayName() {
        return "Custom Effect";
    }

    @Override
    public String getLoreFormat() {
        return "&aCustom Effect %level%";
    }

    @Override
    public Map<String, ParameterType> getParameters() {
        Map<String, ParameterType> params = new HashMap<>();
        params.put("level", ParameterType.INTEGER);
        params.put("chance", ParameterType.DOUBLE);
        params.put("cooldown", ParameterType.INTEGER);
        return params;
    }

    @Override
    public void onEquip(Player player, ItemStack maskItem, EffectData effectData) {
        player.sendMessage("§aEffect equipped!");
    }

    @Override
    public void onUnequip(Player player, ItemStack maskItem, EffectData effectData) {
        player.sendMessage("§cEffect unequipped!");
    }
}
```

### Register Your Effect

```java
@Override
public void onEnable() {
    MaskAPI api = MaskAPI.getInstance();
    
    MyCustomEffect effect = new MyCustomEffect();
    api.registerEffect(effect);
}
```

### MaskEffect Methods

#### Required Methods

- `getId()` - Returns unique identifier for this effect
- `getDisplayName()` - Returns human-readable name
- `getLoreFormat()` - Returns lore format string
- `onEquip()` - Called when mask is equipped
- `onUnequip()` - Called when mask is unequipped

#### Optional Methods

- `getParameters()` - Defines expected parameters and types
- `useRomanNumerals()` - Whether to display level as roman numerals
- `validate()` - Custom validation logic
- `formatLore()` - Complete control over lore formatting

#### Helper Methods

- `getEffectFromMask(ItemStack)` - Gets effect data from mask item
- `getEffectiveLevel(ItemStack)` - Gets effective MaskLevel
- `hasEffect(ItemStack)` - Checks if mask has this effect

### Complete Effect Examples

#### Example 1: Bubble Shield Effect

```java
public class BubbleEffect extends MaskEffect {

    private final Map<UUID, Long> cooldowns = new HashMap<>();

    @Override
    public String getId() {
        return "BUBBLE";
    }

    @Override
    public String getDisplayName() {
        return "Bubble Shield";
    }

    @Override
    public String getLoreFormat() {
        return "&bBubble Shield %level%";
    }

    @Override
    public Map<String, ParameterType> getParameters() {
        Map<String, ParameterType> params = new HashMap<>();
        params.put("level", ParameterType.INTEGER);
        params.put("chance", ParameterType.DOUBLE);
        params.put("cooldown", ParameterType.INTEGER);
        params.put("duration", ParameterType.INTEGER);
        return params;
    }

    @Override
    public boolean useRomanNumerals() {
        return true;
    }

    @Override
    public void onEquip(Player player, ItemStack maskItem, EffectData effectData) {
    }

    @Override
    public void onUnequip(Player player, ItemStack maskItem, EffectData effectData) {
        cooldowns.remove(player.getUniqueId());
    }

    @EventHandler(priority = EventPriority.HIGHEST, ignoreCancelled = true)
    public void onDamage(EntityDamageByEntityEvent event) {
        if (!(event.getEntity() instanceof Player)) return;

        Player player = (Player) event.getEntity();
        UUID playerId = player.getUniqueId();

        if (cooldowns.containsKey(playerId) && 
            cooldowns.get(playerId) > System.currentTimeMillis()) {
            return;
        }

        Optional<ItemStack> maskOpt = MaskAPI.getInstance().getWornMask(player);
        if (!maskOpt.isPresent()) return;

        EffectData effectData = getEffectFromMask(maskOpt.get());
        if (effectData == null) return;

        int level = effectData.getParameterAsInt("level", 1);
        double chance = effectData.getParameterAsDouble("chance", 0.1);
        int cooldownSeconds = effectData.getParameterAsInt("cooldown", 30);
        int duration = effectData.getParameterAsInt("duration", 5);

        if (Math.random() > chance) return;

        player.addPotionEffect(new PotionEffect(
                PotionEffectType.ABSORPTION,
                duration * 20,
                level - 1,
                false,
                false
        ));

        cooldowns.put(playerId, System.currentTimeMillis() + (cooldownSeconds * 1000L));
        player.sendMessage("§b✦ Bubble Shield activated!");
    }
}
```

#### Example 2: Vampire Lifesteal Effect

```java
public class VampireEffect extends MaskEffect {

    private final Map<UUID, Long> cooldowns = new HashMap<>();

    @Override
    public String getId() {
        return "VAMPIRE";
    }

    @Override
    public String getDisplayName() {
        return "Vampiric Touch";
    }

    @Override
    public String getLoreFormat() {
        return "&4Vampiric Touch %level% &8(%lifesteal_percent%%% Lifesteal)";
    }

    @Override
    public Map<String, ParameterType> getParameters() {
        Map<String, ParameterType> params = new HashMap<>();
        params.put("level", ParameterType.INTEGER);
        params.put("chance", ParameterType.DOUBLE);
        params.put("cooldown", ParameterType.INTEGER);
        params.put("lifesteal_percent", ParameterType.DOUBLE);
        return params;
    }

    @Override
    public boolean useRomanNumerals() {
        return true;
    }

    @Override
    public void onEquip(Player player, ItemStack maskItem, EffectData effectData) {
    }

    @Override
    public void onUnequip(Player player, ItemStack maskItem, EffectData effectData) {
        cooldowns.remove(player.getUniqueId());
    }

    @EventHandler(priority = EventPriority.MONITOR, ignoreCancelled = true)
    public void onDamage(EntityDamageByEntityEvent event) {
        if (!(event.getDamager() instanceof Player)) return;

        Player player = (Player) event.getDamager();
        UUID playerId = player.getUniqueId();

        if (cooldowns.containsKey(playerId) && 
            cooldowns.get(playerId) > System.currentTimeMillis()) {
            return;
        }

        Optional<ItemStack> maskOpt = MaskAPI.getInstance().getWornMask(player);
        if (!maskOpt.isPresent()) return;

        EffectData effectData = getEffectFromMask(maskOpt.get());
        if (effectData == null) return;

        double chance = effectData.getParameterAsDouble("chance", 0.2);
        int cooldownSeconds = effectData.getParameterAsInt("cooldown", 10);
        double lifestealPercent = effectData.getParameterAsDouble("lifesteal_percent", 0.5);

        if (Math.random() > chance) return;

        double damage = event.getFinalDamage();
        double healAmount = damage * lifestealPercent;

        double newHealth = Math.min(
            player.getHealth() + healAmount,
            player.getMaxHealth()
        );
        player.setHealth(newHealth);

        cooldowns.put(playerId, System.currentTimeMillis() + (cooldownSeconds * 1000L));

        player.sendMessage("§4❤ §7Drained §c" + 
            String.format("%.1f", healAmount) + " §7health!");
    }
}
```

---

## Creating Custom Missions

### Basic Mission Structure

Create a class that extends `MissionType`:

```java
package com.yourplugin.missions;

import org.bukkit.entity.Player;
import org.bukkit.event.EventHandler;
import org.bukkit.event.EventPriority;
import org.bukkit.event.entity.EntityDeathEvent;
import xyz.velocity.masks.api.MaskAPI;
import xyz.velocity.masks.api.mission.MissionType;

public class MyCustomMission extends MissionType {

    @Override
    public String getId() {
        return "MY_CUSTOM_MISSION";
    }

    @Override
    public String getDisplayName() {
        return "Custom Mission";
    }

    @Override
    public String getDescription() {
        return "Complete custom objectives to progress";
    }

    @EventHandler(priority = EventPriority.MONITOR, ignoreCancelled = true)
    public void onEvent(EntityDeathEvent event) {
        Player killer = event.getEntity().getKiller();
        if (killer == null) return;

        MaskAPI.getInstance().addMissionProgress(killer, getId(), 1);
    }
}
```

### Register Your Mission

```java
@Override
public void onEnable() {
    MaskAPI api = MaskAPI.getInstance();
    
    MyCustomMission mission = new MyCustomMission();
    api.registerMissionType(mission);
}
```

### MissionType Methods

#### Required Methods

- `getId()` - Returns unique identifier
- `getDisplayName()` - Returns human-readable name

#### Optional Methods

- `getDescription()` - Provides mission description
- `isActive(Player)` - Determines if mission is active for player
- `onProgressAdded(MissionProgressContext)` - Modify progress before it's added
- `getProgressFormat()` - Customize progress display
- `getIcon()` - Returns icon/emoji for mission

### Complete Mission Examples

#### Example 1: Mob Kills Mission

```java
public class MobKillsMission extends MissionType {

    @Override
    public String getId() {
        return "MOB_KILLS";
    }

    @Override
    public String getDisplayName() {
        return "Monster Hunter";
    }

    @Override
    public String getIcon() {
        return "⚔";
    }

    @EventHandler(priority = EventPriority.MONITOR, ignoreCancelled = true)
    public void onEntityDeath(EntityDeathEvent event) {
        Player killer = event.getEntity().getKiller();
        if (killer == null) return;

        int progressAmount = 1;

        switch (event.getEntityType()) {
            case ZOMBIE:
            case SKELETON:
            case SPIDER:
                progressAmount = 1;
                break;
            case CREEPER:
            case ENDERMAN:
                progressAmount = 2;
                break;
            case BLAZE:
            case WITHER_SKELETON:
                progressAmount = 3;
                break;
            case ENDER_DRAGON:
                progressAmount = 100;
                break;
            case WITHER:
                progressAmount = 50;
                break;
            default:
                return;
        }

        MaskAPI.getInstance().addMissionProgress(killer, getId(), progressAmount);
    }
}
```

#### Example 2: Crop Harvest Mission

```java
public class CropHarvestMission extends MissionType {

    @Override
    public String getId() {
        return "CROP_HARVEST";
    }

    @Override
    public String getDisplayName() {
        return "Crop Farmer";
    }

    @Override
    public String getIcon() {
        return "🌾";
    }

    @EventHandler(priority = EventPriority.MONITOR, ignoreCancelled = true)
    public void onBlockBreak(BlockBreakEvent event) {
        Material blockType = event.getBlock().getType();
        BlockData blockData = event.getBlock().getBlockData();
        Player player = event.getPlayer();

        boolean isFullyGrown = false;

        if (blockData instanceof Ageable) {
            Ageable ageable = (Ageable) blockData;
            isFullyGrown = ageable.getAge() == ageable.getMaximumAge();
        }

        int progressAmount = 0;

        switch (blockType) {
            case WHEAT:
            case CARROTS:
            case POTATOES:
            case BEETROOTS:
                if (isFullyGrown) {
                    progressAmount = 1;
                }
                break;
            case MELON:
            case PUMPKIN:
                progressAmount = 1;
                break;
            case SWEET_BERRY_BUSH:
                if (isFullyGrown) {
                    progressAmount = 1;
                }
                break;
            default:
                return;
        }

        if (progressAmount > 0) {
            MaskAPI.getInstance().addMissionProgress(player, getId(), progressAmount);
        }
    }
}
```

#### Example 3: Time-Based Mission

```java
public class NightHunterMission extends MissionType {

    @Override
    public String getId() {
        return "NIGHT_HUNTER";
    }

    @Override
    public String getDisplayName() {
        return "Night Hunter";
    }

    @Override
    public boolean isActive(Player player) {
        World world = player.getWorld();
        long time = world.getTime();
        
        // Night is 13000-23000 in Minecraft
        return time >= 13000 && time <= 23000;
    }

    @Override
    public MissionProgressContext onProgressAdded(MissionProgressContext context) {
        Player player = context.getPlayer();
        
        // Double progress during full moon
        World world = player.getWorld();
        if (world.getFullTime() % 24000 == 0) {
            context.multiplyProgress(2.0);
            player.sendMessage("§e✦ §7Full Moon Bonus! Progress doubled!");
        }
        
        return context;
    }

    @EventHandler(priority = EventPriority.MONITOR, ignoreCancelled = true)
    public void onMobKill(EntityDeathEvent event) {
        Player killer = event.getEntity().getKiller();
        if (killer == null) return;

        int progressAmount = 1;
        
        switch (event.getEntityType()) {
            case ZOMBIE:
            case SKELETON:
            case SPIDER:
            case CREEPER:
                progressAmount = 2;
                break;
            case PHANTOM:
                progressAmount = 5;
                break;
            default:
                return;
        }

        MaskAPI.getInstance().addMissionProgress(killer, getId(), progressAmount);
    }
}
```

---

## Events Reference

### Available Events

| Event | Cancellable | Description |
|-------|-------------|-------------|
| `MaskEquipEvent` | ✅ Yes | Fired when a player equips a mask |
| `MaskUnequipEvent` | ❌ No | Fired when a player unequips a mask |
| `MaskProgressEvent` | ✅ Yes | Fired when progress is added to a mission |
| `MaskLevelUpEvent` | ✅ Yes | Fired when a mask levels up |
| `MaskMaxLevelEvent` | ✅ Yes | Fired when a mask reaches max level |

### MaskEquipEvent

```java
@EventHandler
public void onMaskEquip(MaskEquipEvent event) {
    Player player = event.getPlayer();
    ItemStack maskItem = event.getMaskItem();
    Mask mask = event.getMask();
    
    // Prevent equipping in creative
    if (player.getGameMode() == GameMode.CREATIVE) {
        event.setCancelled(true);
        player.sendMessage("§cCannot wear masks in creative!");
        return;
    }
    
    player.sendMessage("§aYou equipped " + mask.getDisplayName() + "§a!");
}
```

### MaskProgressEvent

```java
@EventHandler
public void onMaskProgress(MaskProgressEvent event) {
    Player player = event.getPlayer();
    
    // Double progress on weekends
    Calendar cal = Calendar.getInstance();
    int day = cal.get(Calendar.DAY_OF_WEEK);
    if (day == Calendar.SATURDAY || day == Calendar.SUNDAY) {
        event.setProgressAmount(event.getProgressAmount() * 2);
        player.sendMessage("§e✦ Weekend Bonus! Progress doubled!");
    }
    
    // VIP bonus
    if (player.hasPermission("masks.vip")) {
        int bonus = event.getProgressAmount() / 10;
        event.setProgressAmount(event.getProgressAmount() + bonus);
    }
}
```

### MaskLevelUpEvent

```java
@EventHandler
public void onMaskLevelUp(MaskLevelUpEvent event) {
    Player player = event.getPlayer();
    Mask mask = event.getMask();
    int newLevel = event.getNewLevel();
    
    // Grant rewards at level 5
    if (newLevel == 5) {
        player.getInventory().addItem(new ItemStack(Material.DIAMOND, 5));
        player.sendMessage("§6Level 5 Bonus: §e5 Diamonds!");
    }
    
    // Broadcast milestone levels
    if (newLevel % 10 == 0) {
        Bukkit.broadcastMessage("§6" + player.getName() + 
            " §7reached §6Level " + newLevel + "§7!");
    }
}
```

### Event Examples

#### Progress Multiplier System

```java
public class ProgressBooster implements Listener {
    
    @EventHandler(priority = EventPriority.HIGH)
    public void onProgress(MaskProgressEvent event) {
        Player player = event.getPlayer();
        double multiplier = 1.0;
        
        // VIP bonus
        if (player.hasPermission("masks.vip.gold")) {
            multiplier += 0.5;
        }
        
        // Weekend bonus
        Calendar cal = Calendar.getInstance();
        int day = cal.get(Calendar.DAY_OF_WEEK);
        if (day == Calendar.SATURDAY || day == Calendar.SUNDAY) {
            multiplier += 0.5;
        }
        
        // Happy hour (6 PM - 8 PM)
        int hour = cal.get(Calendar.HOUR_OF_DAY);
        if (hour >= 18 && hour <= 20) {
            multiplier += 1.0;
        }
        
        if (multiplier > 1.0) {
            int newAmount = (int) (event.getProgressAmount() * multiplier);
            event.setProgressAmount(newAmount);
            
            player.sendActionBar("§e✦ §a×" + 
                String.format("%.1f", multiplier) + " Progress Bonus!");
        }
    }
}
```

---

## Commands & Permissions

### Commands

| Command | Permission | Description |
|---------|------------|-------------|
| `/masks give <player> <mask> [level]` | `velocitymasks.commands.give` | Give a mask to a player |
| `/masks givemysterymask <player> <mask> [level]` | `velocitymasks.commands.givemysterymask` | Give a mystery mask to a player |
| `/masks reload` | `velocitymasks.commands.reload` | Reload configuration |
| `/masks listeffects` | `velocitymasks.commands.listeffects` | List loaded effects |
| `/masks listmissions` | `velocitymasks.commands.listmissions` | List loaded missions |

### Permissions

| Permission | Description |
|------------|-------------|
| `velocitymasks.commands.give` | Allow giving masks to players |
| `velocitymasks.commands.givemysterymask` | Allow giving of mystery masks to players |
| `velocitymasks.commands.reload` | Allow reloading the plugin |
| `velocitymasks.commands.listeffects` | Allows viewing loaded effects |
| `velocitymasks.commands.listmissions` | Allows viewing loaded missions |

---
