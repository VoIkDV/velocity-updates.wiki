# ModernMenus Wiki

Welcome to the official documentation for **ModernMenus**, a powerful Spigot plugin that allows you to create interactive, in-game touchscreens using Minecraft item frames.
Supports 1.8 - 1.21 versions of Minecraft Java

## Table of Contents
1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Getting Started](#getting-started)
4. [Commands & Permissions](#commands--permissions)
5. [Configuration](#configuration)
   - [Screen Configuration](#screen-configuration)
   - [Menu Configuration](#menu-configuration)
6. [Features](#features)
   - [Button Layers](#button-layers)
   - [Actions](#actions)
   - [Hover Effects](#hover-effects)
   - [Conditional Logic](#conditional-logic)

---

## Introduction
ModernMenus brings modern UI design to Minecraft. Instead of generic inventory GUIs, you can place distinct, pixel-perfect screens in your world. These screens support:
- **High-resolution images**
- **Touch interaction** (Click detection)
- **Hover effects** (Visual feedback on cursor movement)
- **Dynamic Content** (Player-specific views using Placeholders)

---

## Installation

### Dependencies
ModernMenus requires the following plugins to function:
1. **InteractiveScreens** (Core library for screen rendering)
2. **PlaceholderAPI** (Optional, for dynamic values and conditionals)
4. **PacketEvents** (Required by InteractiveScreens)

### Setup Steps
1. Download `ModernMenus.jar` and `InteractiveScreens.jar`.
2. Place them in your server's `plugins` folder.
3. Restart your server, let the ModernMenus and InteractiveScreens generate configs in which then you put your license.
4. After putting in the license, restart again, then verify with `/plugins` (Look for ModernMenus in green).

---

## Getting Started

### Creating Your First Screen
1. **Define a Screen Config**:
   Create a file in `plugins/ModernMenus/screens/default_screen.yml`:
   ```yaml
   width: 4
   height: 3
    ```
   This defines a screen that is 4 blocks wide and 3 blocks tall.

2. **Place the Screen**:
   Stand in-game where you want the screen.
   Run:
   ```
   /modernmenus create my_first_screen default_screen
   ```
   - `my_first_screen`: The unique ID for this instance.
   - `default_screen`: The config ID (filename without .yml) you created.

3. **Enjoy**: The screen should appear! It will show the default menu defined in the config.

---

## Commands & Permissions

| Command | Permission | Description |
|---------|------------|-------------|
| `/modernmenus create <id> <configId>` | `modernmenus.admin` | Creates a new screen at your location. |
| `/modernmenus remove <id>` | `modernmenus.admin` | Permanently removes a screen. |
| `/modernmenus restart <id>` | `modernmenus.admin` | Restarts/Respawns a specific screen. |
| `/modernmenus tp <id>` | `modernmenus.admin` | Teleports you to the location of a screen. |
| `/modernmenus list` | `modernmenus.admin` | Lists all active screens. |
| `/modernmenus near` | `modernmenus.admin` | Lists screens near your location sorted by distance. |
| `/modernmenus reload` | `modernmenus.admin` | Reloads all configurations. |

---

## Configuration

### Screen Configuration
Located in `plugins/ModernMenus/screens/`. Defines physical properties.

**Example (`large_display.yml`):**
```yaml
# NOTE: Each block is 128x128 pixels, meaning 6x4 blocks
# is 768x512 pixels
width: 6         # Width in blocks
height: 4        # Height in blocks
default_menu: "main_menu"  # The menu ID to load by default
interaction_range: 10      # Max distance to interact
```

### Menu Configuration
Located in `plugins/ModernMenus/menus/`. Defines content (buttons, background).
All images and fonts are located in the ModernMenus/assets/ folder

**Example (`main_menu.yml`):**
```yaml
background: "backgrounds/lobby.png"  # Path in plugins/ModernMenus/assets/backgrounds/lobby.png

buttons:
  play_button:
    x: 100
    y: 50
    width: 200
    height: 60
    
    actions:
      - "[message] &aJoining game..."
      - "[console] warp survival %player_name%"
    
    layers:
      - type: shape
        fill: "#00AA00"
        stroke: 2
        radius: 5
      - type: text
        text: "PLAY"
        size: 32
        color: "#FFFFFF"
        x: 80
        y: 40
```

---

## Features

### Button Layers
Buttons are built using layers. Rendered from top to bottom.

#### 1. Shape Layer
Draws rectangles or rounded rectangles.
```yaml
- type: shape
  fill: "#FF0000"    # Hex color
  outline: "#FFFFFF" # Border color
  stroke: 2          # Border width
  radius: 10         # Corner radius (0 for sharp corners)
```

#### 2. Image Layer
Draws an image from the `images` folder.
```yaml
- type: image
  path: "icons/sword.png"
  width: 32
  height: 32
  offsetX: 10        # Offset from button X
  offsetY: 10        # Offset from button Y
```

#### 3. Text Layer
Draws text.
```yaml
- type: text
  text: "Click Me"
  font: "Arial"
  style: "BOLD"      # PLAIN, BOLD, ITALIC
  size: 24
  color: "#FFFFFF"
  align: "CENTER"    # LEFT, CENTER, RIGHT
  offsetX: 50
  offsetY: 30
```

#### 4. Conditional Image Layer
Changes the image based on PlaceholderAPI conditions.
```yaml
- type: conditional_image
  default: "status/offline.png"
  conditions:
    - condition: "%player_online_status%=yes"
      path: "status/online.png"
```
#### 5. Leaderboard Layer
Draws multiple rows of text to create dynamic leaderboards. Automatically updates if placeholders change.

```yaml
- type: leaderboard
  start_rank: 1      # Starting rank number (e.g. 1)
  end_rank: 10       # Ending rank number (e.g. 10)
  row_height: 45     # Pixels height per row
  
  columns:
    # Column 1: Rank Number
    - text: "#{rank}"
      x: 0
      font: "fonts/Kenney Future.ttf"
      size: 24
      color: "#8a0126" # Default color
      rank_colors:     # Override color for specific ranks
        1: "#f5d611"   # Gold
        2: "#94938f"   # Silver
        3: "#967429"   # Bronze

    # Column 2: Player Name (using PlaceholderAPI)
    - text: "%fish_top_name_{rank}%"
      x: 110
      font: "fonts/Kenney Future.ttf"
      size: 24
      color: "#FFFFFF"
      
    # Column 3: Score
    - text: "%fish_top_score_{rank}%"
      x: 450
      font: "fonts/Kenney Future.ttf"
      size: 24
      color: "#FFFFFF"
      centered: true   # Centers text at the X position
```

### Actions
Triggered when a player clicks a button.
- `[message] <text>`: Send chat message.
- `[console] <cmd>`: Run console command.
- `[player] <cmd>`: Run player command.
- `[sound] <sound>`: Play sound (e.g., `ENTITY_EXPERIENCE_ORB_PICKUP`).
- `[open] <menu_id>`: Switch this screen to another menu.
- `[close]`: Clear the screen (show background only).

### Hover Effects

There are two ways to add hover effects to buttons: **Simple Properties** and **Hover Layers**.

#### 1. Simple Properties
Perfect for quickly changing colors of existing shapes. These apply to any `ShapeLayer` residing in the main `layers` list.
```yaml
buttons:
  my_btn:
    # ... positioning ...
    hover_fill: "#00FF00"     # changes shape background
    hover_outline: "#FFFF00"  # changes shape border
    hover_stroke: 4           # changes border thickness
```

#### 2. Hover Layers (Advanced)
For more complex effects, use `hover_layers`. These layers are **only** rendered when the player hovers over the button. They draw effectively "on top" of the standard layers.

This allows for things like:
- Showing text only on hover
- Overlaying a tint
- Showing a specific icon

```yaml
buttons:
   my_btn:
      x: 100
      y: 100
      width: 200
      height: 80

      # Standard layers (Always visible)
      layers:
         - type: shape
           fill: "#333333"
           radius: 12

      # Hover layers (Visible only on hover)
      hover_layers:
         # 1. Semi-transparent tint overlay
         - type: shape
           fill: "#801e001e" # ARGB generic format often supported, or just standard hex
           radius: 12
           width: 200
           height: 80

         # 2. Text that appears on hover
         - type: text
           text: "CLICK TO OPEN"
           font: "fonts/Kenney Future.ttf"
           size: 18
           color: "#FFFFFF"
           align: "CENTER"
           offsetY: 30
```

### Conditional Logic
Execute actions or change visuals based on data.

#### Conditional Actions
```yaml
actions:
   - "[if] %vault_eco_balance%>=1000"
   - "[message] &aPurchase successful!"
   - "[console] eco take %player_name% 1000"
   - "[else]"
   - "[message] &cNot enough money!"
   - "[endif]"
```

#### Supported Operators
- `=`: Equals (Case insensitive)
- `!=`: Not Equals
- `>`, `<`, `>=`, `<=`: Numeric comparison
- `contains`, `!contains`: String search

Make sure to always close blocks with `[endif]`.
