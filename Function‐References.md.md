<div align="center">

# 📚 Function Reference

### Complete API Documentation for All Functions

</div>

---

## 📑 Table of Contents

- [Utility Functions](#-utility-functions)
  - [clamp()](#clamp)
  - [lerp()](#lerp)
  - [lerp_color()](#lerp_color)
  - [brighten()](#brighten)
- [Layer Management](#-layer-management)
  - [make_layer()](#make_layer)
- [Scene Generation](#-scene-generation)
  - [build_stars()](#build_stars)
- [Usage Examples](#-usage-examples)

---

## 🛠️ Utility Functions

### `clamp()`

Constrains a value within a specified range.

#### Signature
```python
def clamp(value:  float, low: float, high: float) -> float
```

#### Parameters

| Parameter | Type | Description | Required |
|-----------|------|-------------|----------|
| `value` | `float` | The value to constrain | ✅ Yes |
| `low` | `float` | Minimum allowed value | ✅ Yes |
| `high` | `float` | Maximum allowed value | ✅ Yes |

#### Returns
- **Type:** `float`
- **Description:** The input value bounded by `low` and `high`

#### Behavior
```python
if value < low:
    return low
elif value > high:
    return high
else:
    return value
```

#### Examples

```python
# Example 1: Value within range
result = clamp(50, 0, 100)
print(result)  # Output: 50

# Example 2: Value below range
result = clamp(-10, 0, 100)
print(result)  # Output: 0

# Example 3: Value above range
result = clamp(150, 0, 100)
print(result)  # Output: 100

# Example 4: Decimal values
result = clamp(3.7, 0.0, 5.0)
print(result)  # Output: 3.7

# Example 5: Negative ranges
result = clamp(-5, -10, -2)
print(result)  # Output: -5
```

#### Use Cases
- ✅ Preventing color values from exceeding 0-255
- ✅ Keeping animation positions within screen bounds
- ✅ Ensuring interpolation factors stay in 0-1 range
- ✅ Validating user input

#### Visual Representation
```
    low          value          high
     0             50            100
     │─────────────●─────────────│
     
Returns:  50 (unchanged)


    low                       value (150)
     0                         100
     │─────────────────────────│→●
     
Returns: 100 (clamped)
```

---

### `lerp()`

Performs linear interpolation between two values.

#### Signature
```python
def lerp(a: float, b: float, t: float) -> float
```

#### Parameters

| Parameter | Type | Description | Required |
|-----------|------|-------------|----------|
| `a` | `float` | Start value | ✅ Yes |
| `b` | `float` | End value | ✅ Yes |
| `t` | `float` | Interpolation factor (0.0 to 1.0) | ✅ Yes |

#### Returns
- **Type:** `float`
- **Description:** Interpolated value between `a` and `b`

#### Formula
```
result = a + (b - a) × t
```

#### Examples

```python
# Example 1: Halfway interpolation
result = lerp(0, 100, 0.5)
print(result)  # Output: 50.0

# Example 2: Quarter way
result = lerp(0, 100, 0.25)
print(result)  # Output: 25.0

# Example 3: At start
result = lerp(10, 20, 0.0)
print(result)  # Output: 10.0

# Example 4: At end
result = lerp(10, 20, 1.0)
print(result)  # Output: 20.0

# Example 5: Beyond range (extrapolation)
result = lerp(0, 100, 1.5)
print(result)  # Output: 150.0

# Example 6: Negative values
result = lerp(-10, 10, 0.5)
print(result)  # Output: 0.0

# Example 7: Decreasing interpolation
result = lerp(100, 0, 0.3)
print(result)  # Output: 70.0
```

#### Use Cases
- ✅ Creating smooth color transitions
- ✅ Animating position changes
- ✅ Easing functions
- ✅ Gradient generation

#### Visual Representation
```
t = 0.0         t = 0.5         t = 1.0
  ↓               ↓               ↓
  a───────────────●───────────────b
  0              50              100
  
Result at t=0.5: 50
```

#### Interpolation Table

| `t` | `lerp(0, 100, t)` | Position |
|-----|-------------------|----------|
| 0.0 | 0 | Start |
| 0.1 | 10 | 10% |
| 0.25 | 25 | Quarter |
| 0.5 | 50 | Half |
| 0.75 | 75 | Three-quarters |
| 0.9 | 90 | 90% |
| 1.0 | 100 | End |

---

### `lerp_color()`

Interpolates between two RGB colors.

#### Signature
```python
def lerp_color(c1: tuple[int, int, int], 
               c2: tuple[int, int, int], 
               t: float) -> tuple[int, int, int]
```

#### Parameters

| Parameter | Type | Description | Required |
|-----------|------|-------------|----------|
| `c1` | `tuple[int, int, int]` | Start color (R, G, B) | ✅ Yes |
| `c2` | `tuple[int, int, int]` | End color (R, G, B) | ✅ Yes |
| `t` | `float` | Interpolation factor (0.0 to 1.0) | ✅ Yes |

#### Returns
- **Type:** `tuple[int, int, int]`
- **Description:** Interpolated RGB color

#### Algorithm
```python
t = clamp(t, 0.0, 1.0)  # Ensure t is in valid range
r = int(lerp(c1[0], c2[0], t))
g = int(lerp(c1[1], c2[1], t))
b = int(lerp(c1[2], c2[2], t))
return (r, g, b)
```

#### Examples

```python
# Example 1: Red to Blue
red = (255, 0, 0)
blue = (0, 0, 255)
result = lerp_color(red, blue, 0.5)
print(result)  # Output: (127, 0, 127) - Purple

# Example 2: Black to White
black = (0, 0, 0)
white = (255, 255, 255)
result = lerp_color(black, white, 0.5)
print(result)  # Output: (127, 127, 127) - Gray

# Example 3: Gradient at different points
start = (255, 0, 0)  # Red
end = (0, 255, 0)    # Green

lerp_color(start, end, 0.0)   # (255, 0, 0)   - Pure red
lerp_color(start, end, 0.25)  # (191, 63, 0)  - Red-orange
lerp_color(start, end, 0.5)   # (127, 127, 0) - Yellow
lerp_color(start, end, 0.75)  # (63, 191, 0)  - Yellow-green
lerp_color(start, end, 1.0)   # (0, 255, 0)   - Pure green

# Example 4: Subtle variation
base = (200, 100, 50)
target = (220, 120, 70)
result = lerp_color(base, target, 0.3)
print(result)  # Output: (206, 106, 56)
```

#### Use Cases
- ✅ Creating gradients on the ball
- ✅ Color transitions for LED lights
- ✅ Fading effects
- ✅ Smooth color animations

#### Visual Representation
```
Red (255, 0, 0)                    Blue (0, 0, 255)
      ●──────────────────────────────●
      │                              │
t=0.0 │     t=0.25    t=0.5   t=0.75 │ t=1.0
      │       │         │        │    │
      🔴──────🟣────────🟣────────🔵──🔵
   Red    Reddish   Purple   Blueish  Blue
           Purple             Purple
```

#### Color Gradient Table

| `t` | `lerp_color((255,0,0), (0,0,255), t)` | Color Name |
|-----|---------------------------------------|------------|
| 0.0 | (255, 0, 0) | Pure Red |
| 0.25 | (191, 0, 63) | Red-Violet |
| 0.5 | (127, 0, 127) | Purple |
| 0.75 | (63, 0, 191) | Blue-Violet |
| 1.0 | (0, 0, 255) | Pure Blue |

---

### `brighten()`

Lightens a color by pushing it toward white.

#### Signature
```python
def brighten(color:  tuple[int, int, int], 
             amount: float) -> tuple[int, int, int]
```

#### Parameters

| Parameter | Type | Description | Required |
|-----------|------|-------------|----------|
| `color` | `tuple[int, int, int]` | Input RGB color | ✅ Yes |
| `amount` | `float` | Brightness increase (0.0 to 1.0) | ✅ Yes |

#### Returns
- **Type:** `tuple[int, int, int]`
- **Description:** Brightened RGB color

#### Formula
```python
amount = clamp(amount, 0.0, 1.0)
new_r = color[0] + (255 - color[0]) × amount
new_g = color[1] + (255 - color[1]) × amount
new_b = color[2] + (255 - color[2]) × amount
return (int(new_r), int(new_g), int(new_b))
```

#### Examples

```python
# Example 1: Brighten dark blue
dark_blue = (0, 0, 100)
result = brighten(dark_blue, 0.5)
print(result)  # Output: (127, 127, 177)

# Example 2: No brightening
red = (255, 0, 0)
result = brighten(red, 0.0)
print(result)  # Output: (255, 0, 0) - Unchanged

# Example 3: Maximum brightening
red = (255, 0, 0)
result = brighten(red, 1.0)
print(result)  # Output: (255, 255, 255) - White

# Example 4: Partial brightening
gray = (100, 100, 100)
result = brighten(gray, 0.3)
print(result)  # Output: (146, 146, 146)

# Example 5: Progressive brightening
base = (200, 50, 50)
brighten(base, 0.0)   # (200, 50, 50)  - Original
brighten(base, 0.25)  # (213, 101, 101)
brighten(base, 0.5)   # (227, 152, 152)
brighten(base, 0.75)  # (241, 203, 203)
brighten(base, 1.0)   # (255, 255, 255) - White
```

#### Use Cases
- ✅ Creating glossy highlights on the ball
- ✅ Sparkle/glow effects
- ✅ LED light brightness variations
- ✅ Lightening colors without changing hue

#### Visual Representation
```
Original Color:  (100, 50, 50)
                    ↓
         amount = 0.0    0.25    0.5     0.75    1.0
                    │      │      │       │      │
                    ●──────●──────●───────●──────●
                 (100,50,50)           (255,255,255)
                  Dark Red              Pure White
```

#### Brightness Comparison Table

| Amount | `brighten((100, 0, 0), amount)` | Visual |
|--------|---------------------------------|--------|
| 0.0 | (100, 0, 0) | 🔴 Dark red |
| 0.2 | (131, 51, 51) | 🔴 Red |
| 0.4 | (162, 102, 102) | 🔴 Light red |
| 0.6 | (193, 153, 153) | 🔴 Pink-red |
| 0.8 | (224, 204, 204) | 🔴 Pale pink |
| 1.0 | (255, 255, 255) | ⚪ White |

---

## 🎨 Layer Management

### `make_layer()`

Creates a new turtle graphics layer for independent rendering.

#### Signature
```python
def make_layer() -> turtle. Turtle
```

#### Parameters
None

#### Returns
- **Type:** `turtle.Turtle`
- **Description:** Configured turtle object for drawing

#### Configuration
```python
t = turtle.Turtle(visible=False)  # Hide initial cursor
t.speed(0)                        # Fastest speed (no animation)
t.penup()                         # Don't draw while moving
t.hideturtle()                    # Hide turtle icon
return t
```

#### Examples

```python
# Example 1: Create background layer
bg_layer = make_layer()
bg_layer.goto(0, 0)
bg_layer.dot(10, "white")

# Example 2: Create multiple layers
ball_layer = make_layer()
fx_layer = make_layer()
text_layer = make_layer()

# Example 3: Draw on specific layer
def draw_star(layer, x, y):
    layer.goto(x, y)
    layer.dot(3, "yellow")

star_layer = make_layer()
draw_star(star_layer, 100, 100)

# Example 4: Clear individual layer
effects = make_layer()
# ... draw effects ...
effects.clear()  # Only clears this layer

# Example 5: Use in animation loop
frame_layer = make_layer()
while animating:
    frame_layer. clear()
    # ... draw new frame ...
    screen.update()
```

#### Use Cases
- ✅ Separating static and dynamic content
- ✅ Organizing complex scenes
- ✅ Efficient partial updates
- ✅ Independent layer clearing

#### Layer System Diagram
```
┌─────────────────────────────────┐
│  Layer 5:  text_layer            │  ← Created 5th
│  ┌────────────────────────┐     │
│  │ HAPPY NEW YEAR!        │     │
│  └────────────────────────┘     │
├─────────────────────────────────┤
│  Layer 4: snow_layer            │  ← Created 4th
│  ❄️ ❄️ ❄️                      │
├─────────────────────────────────┤
│  Layer 3: fx_layer              │  ← Created 3rd
│  ✨ ⭐ ✨                       │
├─────────────────────────────────┤
│  Layer 2: lights_layer          │  ← Created 2nd
│  💡 💡 💡                       │
├─────────────────────────────────┤
│  Layer 1: ball_layer            │  ← Created 1st
│      🔴                         │
├─────────────────────────────────┤
│  Layer 0: bg                    │  ← Created first
│  🌟 ⭐ ✨                       │
└─────────────────────────────────┘

Creation Order:
bg = make_layer()           # First
ball_layer = make_layer()   # Second
lights_layer = make_layer() # Third
fx_layer = make_layer()     # Fourth
snow_layer = make_layer()   # Fifth
text_layer = make_layer()   # Sixth
```

#### Properties

| Property | Value | Purpose |
|----------|-------|---------|
| `visible` | `False` | Hide turtle during creation |
| `speed` | `0` | Maximum drawing speed |
| `penup` | Active | No line drawing during movement |
| `hideturtle` | Active | Hide cursor icon |

---

## 🌟 Scene Generation

### `build_stars()`

Generates a starfield with random positions, sizes, and brightness.

#### Signature
```python
def build_stars(count:  int = 220, seed: int = 7) -> list[tuple[int, int, int, tuple[int, int, int]]]
```

#### Parameters

| Parameter | Type | Default | Description | Required |
|-----------|------|---------|-------------|----------|
| `count` | `int` | `220` | Number of stars to generate | ❌ No |
| `seed` | `int` | `7` | Random seed for reproducibility | ❌ No |

#### Returns
- **Type:** `list[tuple[int, int, int, tuple[int, int, int]]]`
- **Description:** List of stars, each containing:
  - `x`: X coordinate (-480 to 480)
  - `y`: Y coordinate (-320 to 340)
  - `size`: Diameter in pixels (1, 2, or 3)
  - `color`: RGB tuple for brightness

#### Structure
```python
[
    (x1, y1, size1, (r1, g1, b1)),
    (x2, y2, size2, (r2, g2, b2)),
    # ... more stars
]
```

#### Algorithm
```python
rng = random.Random(seed)
stars = []

for _ in range(count):
    x = rng.randint(-480, 480)
    y = rng.randint(-320, 340)
    
    # Skip exclusion zone (ball drop path)
    if y < -120 and abs(x) < 240:
        continue
    
    size = rng.choice([1, 1, 1, 2, 2, 3])  # Weighted:  more small stars
    brightness = rng.randint(180, 255)
    color = (brightness, brightness, brightness)
    
    stars.append((x, y, size, color))

return stars
```

#### Examples

```python
# Example 1: Default starfield
stars = build_stars()
print(len(stars))  # ~220 stars (some excluded by zone)

# Example 2: Sparse starfield
sparse = build_stars(count=50)
for star in sparse:
    print(star)
# Output:  (x, y, size, color) tuples

# Example 3: Dense starfield
dense = build_stars(count=500)

# Example 4: Reproducible pattern
stars_a = build_stars(count=100, seed=42)
stars_b = build_stars(count=100, seed=42)
# stars_a == stars_b (identical!)

# Example 5: Different pattern
stars_c = build_stars(count=100, seed=99)
# stars_c != stars_a (different seed)

# Example 6: Drawing the stars
stars = build_stars()
layer = make_layer()
for x, y, size, color in stars:
    layer.goto(x, y)
    layer.dot(size, color)
```

#### Use Cases
- ✅ Creating background starfields
- ✅ Reproducible random patterns
- ✅ Performance optimization (pre-generation)
- ✅ Customizable star density

#### Exclusion Zone
```
Screen Bounds: 980×720 (-490 to 490, -360 to 360)

┌────────────────────────────────────────┐
│ ⭐  ✨  🌟  ⭐  ✨  🌟  ⭐          │
│  ✨  🌟  ⭐  ✨  🌟  ⭐  ✨         │
│ 🌟  ⭐  ✨  🌟  ⭐  ✨  🌟          │
│  ⭐  ✨  🌟  [EXCLUSION]  ⭐  ✨   │  y > -120
├─────────────────┤  ZONE     ├──────────┤
│                 └──────────┘           │
│  ⭐  ✨   No stars in this area  🌟   │  y < -120
│                 (ball drop path)       │  AND
│  🌟  ⭐                          ✨   │  |x| < 240
│                                        │
└────────────────────────────────────────┘
         x:  -240          240
         
Keep ball drop zone clear! 
```

#### Size Distribution
```
Size 1: ███████████████ (45% chance)
Size 2: ██████████ (30% chance)
Size 3: █████ (15% chance)

Weighted choice:  [1, 1, 1, 2, 2, 3]
```

#### Brightness Range
```
Minimum: 180 ──────────── Maximum: 255
             Darker           Brighter
             
(180, 180, 180) ─────→ (255, 255, 255)
      Gray                  White
```

#### Star Statistics

| Property | Range | Notes |
|----------|-------|-------|
| X Position | -480 to 480 | Full screen width |
| Y Position | -320 to 340 | Full screen height |
| Size | 1, 2, or 3 pixels | Weighted toward smaller |
| Brightness | 180-255 | Grayscale (equal R, G, B) |
| Exclusion | y<-120 AND |x|<240 | Ball drop path |

---

## 💡 Usage Examples

### Example 1: Create Custom Gradient

```python
def create_gradient(start_color, end_color, steps):
    """Generate a color gradient with specified steps."""
    gradient = []
    for i in range(steps):
        t = i / (steps - 1)  # 0.0 to 1.0
        color = lerp_color(start_color, end_color, t)
        gradient.append(color)
    return gradient

# Create 10-color gradient from red to blue
red = (255, 0, 0)
blue = (0, 0, 255)
gradient = create_gradient(red, blue, 10)

# Result: 
# [(255, 0, 0), (226, 0, 28), (198, 0, 56), ...]
```

---

### Example 2: Animated Color Transition

```python
import time

def animate_color_change(layer, start, end, duration):
    """Smoothly transition from one color to another."""
    start_time = time.time()
    
    while True:
        elapsed = time.time() - start_time
        t = min(elapsed / duration, 1.0)
        
        current_color = lerp_color(start, end, t)
        
        # Draw with current color
        layer.clear()
        layer.dot(100, current_color)
        screen.update()
        
        if t >= 1.0:
            break

# Usage:
ball = make_layer()
animate_color_change(ball, (255, 0, 0), (0, 0, 255), 2.0)
```

---

### Example 3: Create Glowing Effect

```python
def draw_glow(layer, x, y, base_color, intensity):
    """Draw a glowing circle with brightened center."""
    layer.goto(x, y)
    
    # Draw multiple layers with increasing brightness
    for i in range(5):
        t = i / 4  # 0.0 to 1.0
        size = 50 - (i * 8)
        color = brighten(base_color, t * intensity)
        layer.dot(size, color)

# Usage:
glow = make_layer()
draw_glow(glow, 0, 0, (255, 100, 0), 0.8)
```

---

### Example 4: Bounded Animation

```python
def bounce_ball(layer):
    """Animate a ball bouncing with clamped position."""
    y = 100
    velocity = 0
    gravity = 0.5
    
    while True:
        # Physics
        velocity += gravity
        y -= velocity
        
        # Clamp to screen bounds
        y = clamp(y, -300, 300)
        
        # Bounce at bottom
        if y <= -300:
            velocity = -abs(velocity) * 0.8
        
        # Draw
        layer.clear()
        layer.goto(0, y)
        layer.dot(30, "red")
        screen.update()

# Usage:
ball = make_layer()
bounce_ball(ball)
```

---

### Example 5: Multi-Layer Scene

```python
def create_scene():
    """Build a complete scene with multiple layers."""
    # Background
    bg = make_layer()
    stars = build_stars(count=300, seed=42)
    for x, y, size, color in stars:
        bg.goto(x, y)
        bg.dot(size, color)
    
    # Main subject
    subject = make_layer()
    subject.goto(0, 0)
    subject.dot(100, (255, 100, 100))
    
    # Effects
    fx = make_layer()
    for angle in range(0, 360, 30):
        rad = math.radians(angle)
        x = 80 * math.cos(rad)
        y = 80 * math.sin(rad)
        fx.goto(x, y)
        sparkle_color = brighten((255, 200, 0), 0.5)
        fx.dot(5, sparkle_color)
    
    screen.update()

create_scene()
```

---

## 🎯 Function Comparison

### Color Manipulation

| Function | Purpose | Input | Output | Use Case |
|----------|---------|-------|--------|----------|
| `lerp_color()` | Blend two colors | 2 colors + factor | Blended color | Gradients |
| `brighten()` | Lighten color | 1 color + amount | Lighter color | Highlights |

### Value Manipulation

| Function | Purpose | Input | Output | Use Case |
|----------|---------|-------|--------|----------|
| `lerp()` | Interpolate values | 2 values + factor | Interpolated value | Smooth transitions |
| `clamp()` | Constrain value | Value + min + max | Bounded value | Validation |

---

## 📊 Performance Notes

### Time Complexity

| Function | Complexity | Notes |
|----------|-----------|-------|
| `clamp()` | O(1) | Constant time |
| `lerp()` | O(1) | Single arithmetic operation |
| `lerp_color()` | O(1) | Three lerp calls |
| `brighten()` | O(1) | Single calculation per channel |
| `make_layer()` | O(1) | Turtle object creation |
| `build_stars()` | O(n) | Linear in star count |

### Optimization Tips

```python
# ✅ Good:  Pre-generate stars once
stars = build_stars(220, seed=7)
for x, y, size, color in stars:
    bg.dot(...)

# ❌ Bad: Generate stars every frame
while animating:
    stars = build_stars(220, seed=7)  # Wasteful! 
    for star in stars:
        ... 
```

---

<div align="center">

### 📚 Function Reference Complete!  

**Learn architecture** → [Code Architecture](Code-Architecture)  
**See examples** → [Animation Settings](Animation-Settings)

🎓 **Happy Coding!** 💻

</div>