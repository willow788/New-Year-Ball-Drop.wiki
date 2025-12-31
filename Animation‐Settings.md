<div align="center">

# ⚙️ Animation Settings

### Complete Guide to Customizing Your Animation

</div>

---

## 📑 Table of Contents

- [Ball Properties](#-ball-properties)
- [Physics Settings](#-physics-settings)
- [Visual Effects](#-visual-effects)
- [Performance Tuning](#-performance-tuning)
- [Advanced Customization](#-advanced-customization)

---

## 🎱 Ball Properties

### Ball Size

#### Setting:  `BALL_RADIUS`

**Location:** Line ~58  
**Type:** `int`  
**Default:** `105`  
**Range:** `20` to `200`

```python
BALL_RADIUS = 105  # Default

# Variations:
BALL_RADIUS = 50   # Tiny ball
BALL_RADIUS = 80   # Small ball
BALL_RADIUS = 105  # Default (recommended)
BALL_RADIUS = 150  # Large ball
BALL_RADIUS = 200  # Huge ball
```

#### Visual Comparison
```
  50px    80px    105px   150px   200px
   ●       ●        ●        ●       ●
 Tiny   Small   Default  Large   Huge
```

#### Effects on Performance
| Size | FPS Impact | Rendering Time |
|------|------------|----------------|
| 50px | Minimal | ~5ms/frame |
| 105px | Low | ~10ms/frame |
| 150px | Moderate | ~20ms/frame |
| 200px | High | ~35ms/frame |

---

### Ball Position

#### Starting Position

```python
BALL_START_Y = 260  # Starting height
BALL_CENTER_X = 0   # Horizontal center
```

**Coordinate System:**
```
              Y
              ▲
     400      │
     300   START (260)
     200      │
     100      │
       0 ─────┼─────► X
    -100      │
    -200   GROUND (-40)
    -300      │
```

#### Customizations

```python
# Higher start
BALL_START_Y = 320  # Longer fall

# Lower start
BALL_START_Y = 150  # Shorter fall

# Off-center start
BALL_CENTER_X = -100  # Start left
BALL_CENTER_X = 100   # Start right
```

---

### Landing Position

```python
BALL_GROUND_Y = -40  # Where ball stops
```

**Variations:**
```python
BALL_GROUND_Y = 0     # Stop at center
BALL_GROUND_Y = -100  # Stop lower
BALL_GROUND_Y = 50    # Stop higher (mid-air)
```

---

### String Attachment

```python
STRING_TOP_Y = 315  # Top of suspension string
```

**Visual:**
```
    STRING_TOP (315)
         │
         ╱─╲  ← String attachment
        │   │
         ─┬─
          🔴  ← Ball
```

**Customization:**
```python
STRING_TOP_Y = 350  # Longer string
STRING_TOP_Y = 280  # Shorter string
```

---

## ⚡ Physics Settings

### Gravity

The animation uses a physics-based fall system. 

#### Finding the Gravity Setting

Look for the animation loop (usually around line 200+):

```python
# In the main animation loop
velocity = 0
gravity = 0.5  # ← Change this

while ball_y > BALL_GROUND_Y: 
    velocity += gravity
    ball_y -= velocity
```

#### Gravity Values

```python
# Very slow (floaty)
gravity = 0.1

# Slow (gentle)
gravity = 0.3

# Normal (default)
gravity = 0.5

# Fast (dramatic)
gravity = 0.8

# Very fast (instant)
gravity = 1.2
```

#### Fall Time Comparison

| Gravity | Approximate Fall Time | Feel |
|---------|----------------------|------|
| 0.1 | ~12 seconds | Slow motion |
| 0.3 | ~7 seconds | Gentle |
| 0.5 | ~4 seconds | Natural |
| 0.8 | ~3 seconds | Quick |
| 1.2 | ~2 seconds | Rapid |

---

### Bounce (Optional)

Add a bounce effect when the ball hits the ground:

```python
# In animation loop
if ball_y <= BALL_GROUND_Y: 
    velocity = -velocity * 0.6  # Bounce with 60% energy
    ball_y = BALL_GROUND_Y
```

**Bounce Coefficient:**
```python
* 0.9  # High bounce (90% energy retained)
* 0.6  # Medium bounce
* 0.3  # Small bounce
* 0.0  # No bounce (stop immediately)
```

---

### Easing Functions

Make the fall more cinematic with easing:

```python
# Linear (default)
ball_y -= velocity

# Ease-in (slow start, fast end)
t = (BALL_START_Y - ball_y) / (BALL_START_Y - BALL_GROUND_Y)
eased_velocity = velocity * (t * t)
ball_y -= eased_velocity

# Ease-out (fast start, slow end)
eased_velocity = velocity * (1 - (1 - t) * (1 - t))
ball_y -= eased_velocity
```

---

## ✨ Visual Effects

### LED Lights

#### Number of Lights

Find the LED drawing section: 

```python
# Default: 6 lights
led_count = 6

# Variations:
led_count = 4   # Fewer lights
led_count = 8   # More lights
led_count = 12  # Many lights
```

#### LED Size

```python
led_size = 8  # Default

# Variations:
led_size = 4   # Tiny lights
led_size = 12  # Large lights
led_size = 16  # Huge lights
```

#### LED Animation Speed

```python
# Rotating LEDs
rotation_speed = 2  # Degrees per frame

# Variations:
rotation_speed = 1   # Slow rotation
rotation_speed = 5   # Fast rotation
rotation_speed = 10  # Very fast
rotation_speed = 0   # Static (no rotation)
```

#### LED Distance from Ball

```python
led_distance = BALL_RADIUS + 15  # Default

# Variations:
led_distance = BALL_RADIUS + 5   # Close to ball
led_distance = BALL_RADIUS + 30  # Far from ball
```

---

### Sparkles & Effects

#### Sparkle Density

```python
# Particles per frame
sparkle_count = 3  # Default

# Variations: 
sparkle_count = 1   # Minimal sparkles
sparkle_count = 5   # Moderate sparkles
sparkle_count = 10  # Heavy sparkles
```

#### Sparkle Size Range

```python
min_sparkle_size = 2
max_sparkle_size = 5

# More variation:
min_sparkle_size = 1
max_sparkle_size = 10
```

#### Sparkle Colors

```python
# Random from palette
sparkle_color = random.choice(LED_PALETTE)

# Always white
sparkle_color = (255, 255, 255)

# Brighten ball color
sparkle_color = brighten(BASE_INNER, 0.8)
```

---

### Snow

#### Snowflake Count

```python
snowflake_count = 30  # Default

# Variations: 
snowflake_count = 10   # Light snow
snowflake_count = 50   # Heavy snow
snowflake_count = 100  # Blizzard! 
```

#### Snow Fall Speed

```python
snow_speed = 1  # Pixels per frame

# Variations: 
snow_speed = 0.5  # Slow fall
snow_speed = 2    # Fast fall
snow_speed = 3    # Very fast
```

#### Snow Size

```python
snowflake_size = 3  # Default

# Variations: 
snowflake_size = 2   # Small flakes
snowflake_size = 5   # Large flakes
snowflake_size = 8   # Huge flakes
```

---

### Fireworks (Celebration)

#### Burst Size

```python
# In celebration function
burst_particles = 20  # Default

# Variations: 
burst_particles = 10   # Small burst
burst_particles = 30   # Large burst
burst_particles = 50   # Huge explosion
```

#### Burst Speed

```python
# Particle velocity
burst_speed = 5  # Default

# Variations: 
burst_speed = 3   # Slow explosion
burst_speed = 8   # Fast explosion
burst_speed = 12  # Very fast
```

#### Burst Colors

```python
# Multi-color (default)
colors = LED_PALETTE

# Single color
colors = [(255, 0, 0)]  # Red only

# Custom palette
colors = [
    (255, 215, 0),   # Gold
    (255, 255, 255), # White
    (200, 200, 255), # Light blue
]
```

---

## 🖥️ Performance Tuning

### Frame Rate

#### Update Speed

```python
# Control how often screen updates
screen. tracer(1)  # Update every frame (smooth, slower)
screen.tracer(2)  # Update every 2 frames (faster)
screen.tracer(5)  # Update every 5 frames (much faster)
screen.tracer(0)  # Manual updates only (maximum control)
```

#### Manual Update Pattern

```python
screen.tracer(0)  # Disable auto-update

while animating:
    # ...  draw everything ...
    screen.update()  # Manual update
    time.sleep(0.016)  # ~60 FPS
```

---

### Render Quality

#### Circle Quality

```python
# Turtle drawing speed
turtle. speed(0)      # Fastest (no animation)
turtle.speed('fast') # Fast
turtle.speed('slow') # Slow (smoother circles)
```

#### Resolution

```python
# Screen size
screen.setup(width=980, height=720)  # Default

# Lower resolution (better performance)
screen.setup(width=640, height=480)

# Higher resolution (better quality)
screen.setup(width=1280, height=720)
screen.setup(width=1920, height=1080)
```

---

### Optimization Strategies

#### Strategy 1: Reduce Complexity

```python
# ✅ Good for performance
BALL_RADIUS = 80
snowflake_count = 20
sparkle_count = 2
led_count = 4

# ❌ Bad for performance
BALL_RADIUS = 200
snowflake_count = 100
sparkle_count = 15
led_count = 16
```

#### Strategy 2: Simplify Gradients

```python
# Fast:  Solid color
draw_simple_circle()

# Slow: Complex gradient
draw_gradient_sphere_with_shading()
```

#### Strategy 3: Limit Updates

```python
# Update only what changes
ball_layer.clear()    # Clear only ball
# Don't clear bg_layer (static stars)
```

---

## 🎨 Advanced Customization

### Custom Ball Gradient

Create your own gradient pattern:

```python
def draw_custom_ball(layer, y_pos):
    """Draw ball with custom gradient."""
    layer.goto(0, y_pos)
    
    # Outer glow
    for i in range(5):
        size = BALL_RADIUS + (5 - i) * 10
        t = i / 4
        color = lerp_color(BASE_OUTER, (0, 0, 0), t)
        layer.dot(size * 2, color)
    
    # Main ball (gradient from center out)
    steps = 20
    for i in range(steps):
        t = i / steps
        radius = BALL_RADIUS * t
        color = lerp_color(BASE_INNER, BASE_OUTER, t)
        layer.dot(radius * 2, color)
    
    # Highlight
    layer.goto(BALL_RADIUS * 0.3, y_pos + BALL_RADIUS * 0.3)
    layer.dot(BALL_RADIUS * 0.4, HIGHLIGHT)
```

---

### Animated LED Patterns

Create pulsing or chasing LED effects:

```python
def draw_animated_leds(layer, y_pos, frame):
    """Draw LEDs with animation."""
    led_count = 6
    
    for i in range(led_count):
        angle = (360 / led_count) * i + frame * 2  # Rotate
        rad = math.radians(angle)
        
        # Position
        distance = BALL_RADIUS + 15
        x = distance * math.cos(rad)
        y = y_pos + distance * math.sin(rad)
        
        # Pulsing size
        pulse = math.sin(math.radians(frame * 5 + i * 60)) * 0.3 + 0.7
        size = 8 * pulse
        
        # Color
        color = LED_PALETTE[i % len(LED_PALETTE)]
        
        layer.goto(x, y)
        layer.dot(size, color)
```

---

### Dynamic Background

Change stars during animation:

```python
def twinkling_stars(bg_layer, stars, frame):
    """Make stars twinkle."""
    bg_layer.clear()
    
    for x, y, size, base_color in stars:
        # Vary brightness
        twinkle = math.sin(math.radians(frame * 3 + x + y)) * 0.3 + 0.7
        brightness = int(base_color[0] * twinkle)
        color = (brightness, brightness, brightness)
        
        bg_layer.goto(x, y)
        bg_layer.dot(size, color)
```

---

### Custom Celebration Text

Modify the "Happy New Year" message:

```python
def draw_celebration_text(layer):
    """Custom celebration message."""
    layer.goto(0, 0)
    layer.color(255, 215, 0)  # Gold
    
    # Custom font
    layer.write("HAPPY\nNEW YEAR!", 
                align="center",
                font=("Arial", 48, "bold"))
    
    # Alternative messages: 
    # "2026!" 
    # "Celebrate!"
    # Custom name/message
```

---

### Trail Effect

Add a motion trail behind the ball:

```python
# Store recent positions
trail_positions = []

# In animation loop: 
trail_positions.append(ball_y)
if len(trail_positions) > 20:
    trail_positions. pop(0)

# Draw trail
for i, y in enumerate(trail_positions):
    t = i / len(trail_positions)
    alpha_color = lerp_color((100, 100, 100), BASE_INNER, t)
    size = BALL_RADIUS * t
    ball_layer.goto(0, y)
    ball_layer.dot(size, alpha_color)
```

---

## 📋 Quick Settings Reference

### Common Configurations

#### Minimal (Best Performance)
```python
BALL_RADIUS = 60
snowflake_count = 10
sparkle_count = 1
led_count = 4
gravity = 0.8
screen. setup(width=640, height=480)
screen.tracer(3)
```

#### Balanced (Recommended)
```python
BALL_RADIUS = 105
snowflake_count = 30
sparkle_count = 3