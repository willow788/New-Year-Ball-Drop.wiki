<div align="center">

# 🎨 Color Schemes Guide

### Transform Your Animation with Beautiful Color Palettes! 

</div>

---

## 🌈 Understanding the Color System

The New Year Ball Drop uses **RGB color mode** with values from 0-255.

```python
# Color format
(Red, Green, Blue)
(255,   0,   0)  # Pure Red
(  0, 255,   0)  # Pure Green
(  0,   0, 255)  # Pure Blue
```

---

## 🎨 Default Color Scheme

### Ball Colors

```python
BASE_OUTER = (55, 8, 18)       # Deep holiday red
BASE_INNER = (245, 55, 75)     # Bright red core
HIGHLIGHT = (255, 210, 220)    # Warm glossy highlight
OUTLINE = (255, 235, 240)      # Soft light rim
```

**Visual Preview:**
```
        ╔═══════════╗
       ╔╝ OUTLINE   ╚╗  ← (255, 235, 240)
      ║  HIGHLIGHT   ║  ← (255, 210, 220)
      ║ BASE_INNER   ║  ← (245, 55, 75)
      ╚═ BASE_OUTER ═╝  ← (55, 8, 18)
```

---

### LED Light Colors

```python
LED_PALETTE = [
    (255,  70,  70),  # 🔴 Red
    ( 80, 255, 150),  # 🟢 Green
    ( 90, 160, 255),  # 🔵 Blue
    (255, 230, 120),  # 🟡 Yellow
    (210, 140, 255),  # 🟣 Purple
    (255, 160,  70),  # 🟠 Orange
]
```

---

## 🎭 Pre-Made Color Schemes

### 1. 🔥 Classic Red (Default)

```python
BASE_OUTER = (55, 8, 18)
BASE_INNER = (245, 55, 75)
HIGHLIGHT = (255, 210, 220)
OUTLINE = (255, 235, 240)

LED_PALETTE = [
    (255, 70, 70),
    (80, 255, 150),
    (90, 160, 255),
    (255, 230, 120),
    (210, 140, 255),
    (255, 160, 70),
]
```

**Best For:** Traditional New Year's Eve celebrations 🎊

---

### 2. 💎 Icy Blue Diamond

```python
BASE_OUTER = (10, 30, 60)       # Deep ocean blue
BASE_INNER = (100, 180, 255)    # Bright sky blue
HIGHLIGHT = (220, 240, 255)     # Ice white
OUTLINE = (240, 250, 255)       # Crystal white

LED_PALETTE = [
    (100, 200, 255),  # Light blue
    (200, 230, 255),  # Pale blue
    (150, 220, 255),  # Sky blue
    (255, 255, 255),  # Pure white
    (180, 210, 255),  # Soft blue
    (120, 190, 255),  # Ocean blue
]
```

**Best For:** Winter wonderland theme ❄️

---

### 3. 🌅 Golden Sunset

```python
BASE_OUTER = (80, 30, 10)       # Deep amber
BASE_INNER = (255, 180, 50)     # Bright gold
HIGHLIGHT = (255, 230, 180)     # Pale gold
OUTLINE = (255, 245, 220)       # Cream

LED_PALETTE = [
    (255, 140, 40),   # Orange
    (255, 200, 80),   # Gold
    (255, 100, 60),   # Tangerine
    (255, 220, 100),  # Yellow-gold
    (255, 160, 50),   # Amber
    (255, 180, 70),   # Honey
]
```

**Best For:** Warm, festive celebrations 🌟

---

### 4. 💚 Emerald Forest

```python
BASE_OUTER = (5, 40, 20)        # Deep forest green
BASE_INNER = (50, 255, 120)     # Bright emerald
HIGHLIGHT = (180, 255, 200)     # Mint highlight
OUTLINE = (220, 255, 230)       # Pale mint

LED_PALETTE = [
    (60, 255, 100),   # Spring green
    (40, 200, 80),    # Forest green
    (100, 255, 150),  # Light green
    (80, 230, 120),   # Emerald
    (120, 255, 170),  # Pale green
    (70, 210, 110),   # Dark green
]
```

**Best For:** Nature-themed celebrations 🌲

---

### 5. 🌸 Rose Quartz

```python
BASE_OUTER = (60, 20, 40)       # Deep plum
BASE_INNER = (255, 120, 180)    # Hot pink
HIGHLIGHT = (255, 200, 220)     # Soft pink
OUTLINE = (255, 235, 245)       # Pale rose

LED_PALETTE = [
    (255, 100, 160),  # Rose
    (230, 120, 200),  # Pink
    (255, 150, 180),  # Blush
    (200, 100, 150),  # Mauve
    (255, 130, 190),  # Coral pink
    (220, 110, 170),  # Deep rose
]
```

**Best For:** Elegant, romantic themes 💕

---

### 6. 🌌 Cosmic Purple

```python
BASE_OUTER = (30, 10, 50)       # Deep space purple
BASE_INNER = (180, 80, 255)     # Bright violet
HIGHLIGHT = (220, 180, 255)     # Lavender
OUTLINE = (240, 220, 255)       # Pale purple

LED_PALETTE = [
    (150, 70, 255),   # Purple
    (200, 120, 255),  # Light purple
    (120, 50, 200),   # Deep violet
    (180, 100, 255),  # Violet
    (210, 140, 255),  # Lavender
    (160, 80, 230),   # Royal purple
]
```

**Best For:** Mystical, cosmic themes 🌠

---

### 7. 🎃 Halloween Orange

```python
BASE_OUTER = (60, 20, 0)        # Dark pumpkin
BASE_INNER = (255, 120, 20)     # Bright orange
HIGHLIGHT = (255, 200, 140)     # Peach
OUTLINE = (255, 230, 200)       # Cream

LED_PALETTE = [
    (255, 100, 0),    # Pure orange
    (200, 80, 10),    # Dark orange
    (255, 140, 40),   # Light orange
    (230, 110, 20),   # Pumpkin
    (255, 160, 60),   # Tangerine
    (210, 90, 15),    # Burnt orange
]
```

**Best For:** October/Halloween celebrations 🎃

---

### 8. 🌊 Ocean Teal

```python
BASE_OUTER = (10, 40, 45)       # Deep sea
BASE_INNER = (50, 220, 200)     # Bright teal
HIGHLIGHT = (180, 255, 240)     # Aqua
OUTLINE = (220, 255, 250)       # Pale aqua

LED_PALETTE = [
    (40, 200, 180),   # Teal
    (60, 230, 210),   # Turquoise
    (80, 255, 230),   # Cyan
    (50, 210, 190),   # Sea green
    (70, 240, 220),   # Aquamarine
    (45, 190, 170),   # Deep teal
]
```

**Best For:** Ocean-themed celebrations 🌊

---

## 🛠️ How to Apply Color Schemes

### Step 1: Open the Script

```bash
nano "Python Main Code/NewYearBall.py"
# or use your favorite text editor
```

---

### Step 2: Find the Color Section

Look for these lines (around line 60-80):

```python
# Visual params
BALL_RADIUS = 105
BALL_CENTER_X = 0
BALL_START_Y = 260
BALL_GROUND_Y = -40
STRING_TOP_Y = 315

BASE_OUTER = (55, 8, 18)       # ← CHANGE THESE
BASE_INNER = (245, 55, 75)     # ← CHANGE THESE
HIGHLIGHT = (255, 210, 220)    # ← CHANGE THESE
OUTLINE = (255, 235, 240)      # ← CHANGE THESE

LED_PALETTE = [                # ← CHANGE THESE
    (255, 70, 70),
    (80, 255, 150),
    # ... 
]
```

---

### Step 3: Replace Values

Copy your chosen color scheme and paste it: 

```python
# Example:  Applying Icy Blue Diamond
BASE_OUTER = (10, 30, 60)
BASE_INNER = (100, 180, 255)
HIGHLIGHT = (220, 240, 255)
OUTLINE = (240, 250, 255)

LED_PALETTE = [
    (100, 200, 255),
    (200, 230, 255),
    (150, 220, 255),
    (255, 255, 255),
    (180, 210, 255),
    (120, 190, 255),
]
```

---

### Step 4: Save and Run

```bash
python "Python Main Code/NewYearBall.py"
```

---

## 🎨 Creating Custom Colors

### Color Picker Tools

1. **Google Color Picker** → Search "color picker" on Google
2. **ColorHexa** → [colorhexa.com](https://www.colorhexa.com/)
3. **Adobe Color** → [color.adobe. com](https://color.adobe.com/)

---

### Color Theory Tips

#### 🎯 Contrast is Key
```python
# Good contrast
BASE_OUTER = (20, 20, 20)    # Dark
BASE_INNER = (255, 200, 50)  # Bright

# Poor contrast
BASE_OUTER = (150, 150, 150)  # Medium
BASE_INNER = (180, 180, 180)  # Also medium
```

---

#### 🌈 Complementary Colors
```python
# Red + Green (opposites on color wheel)
BASE_INNER = (255, 50, 50)
LED_PALETTE = [(50, 255, 50), ...]

# Blue + Orange
BASE_INNER = (50, 50, 255)
LED_PALETTE = [(255, 140, 50), ...]
```

---

#### 🎨 Analogous Colors
```python
# Shades of blue (neighbors on color wheel)
LED_PALETTE = [
    (50, 150, 255),   # Sky blue
    (100, 200, 255),  # Light blue
    (0, 100, 200),    # Deep blue
]
```

---

## 💡 Advanced Techniques

### Gradient Layers

The ball uses **4 color layers** that blend together:

```
Layer 1: OUTLINE   ─────────┐
Layer 2: HIGHLIGHT ─────┐   │  Blend
Layer 3: BASE_INNER ─┐  │   │  Together
Layer 4: BASE_OUTER  │  │   │  ↓
                     ↓  ↓   ↓  
                   🔴 Final Ball
```

**Pro Tip:** Keep colors in the same family for smooth gradients! 

```python
# Good gradient (blue family)
BASE_OUTER = (10, 20, 80)
BASE_INNER = (80, 140, 255)
HIGHLIGHT = (180, 210, 255)
OUTLINE = (230, 240, 255)

# Harsh gradient (mixed families)
BASE_OUTER = (255, 0, 0)    # Red
BASE_INNER = (0, 255, 0)    # Green - jarring!
```

---

### Dynamic LED Patterns

Want LEDs to follow a theme? 

```python
# Monochrome (shades of one color)
LED_PALETTE = [
    (255, 200, 200),  # Light red
    (255, 100, 100),  # Medium red
    (200, 50, 50),    # Dark red
    (255, 150, 150),  # Soft red
    (180, 80, 80),    # Deep red
    (255, 120, 120),  # Bright red
]

# Rainbow (ROYGBIV)
LED_PALETTE = [
    (255, 0, 0),      # Red
    (255, 127, 0),    # Orange
    (255, 255, 0),    # Yellow
    (0, 255, 0),      # Green
    (0, 0, 255),      # Blue
    (148, 0, 211),    # Violet
]
```

---

## 📸 Community Color Schemes

Share your custom schemes!  Add them to [Community Showcase](Community-Showcase).

---

## 🎯 Quick Reference Table

| Theme | BASE_INNER | LED Primary | Mood |
|-------|-----------|-------------|------|
| Classic Red | `(245, 55, 75)` | Multicolor | 🎊 Festive |
| Icy Blue | `(100, 180, 255)` | Blues/Whites | ❄️ Cool |
| Golden | `(255, 180, 50)` | Golds/Yellows | 🌟 Warm |
| Emerald | `(50, 255, 120)` | Greens | 🌲 Natural |
| Rose | `(255, 120, 180)` | Pinks | 💕 Romantic |
| Cosmic | `(180, 80, 255)` | Purples | 🌌 Mystical |
| Orange | `(255, 120, 20)` | Oranges | 🎃 Bold |
| Teal | `(50, 220, 200)` | Teals/Cyans | 🌊 Calm |

---

<div align="center">

### 🎨 Get Creative! 

**Share your color schemes** → [Community Showcase](Community-Showcase)  
**Need inspiration?** → [Advanced Parameters](Advanced-Parameters)

🌈 **Happy Customizing!** ✨

</div>