<div align="center">

# 🚀 Installation Guide

### Get Your New Year Ball Drop Running in Minutes! 

</div>

---

## 📋 Prerequisites

### ✅ System Requirements

| Requirement | Minimum | Recommended |
|------------|---------|-------------|
| **Python Version** | 3.7+ | 3.10+ |
| **RAM** | 512 MB | 1 GB+ |
| **Display** | 980×720 resolution | 1920×1080+ |
| **OS** | Windows/Mac/Linux | Any modern OS |

### 🐍 Check Your Python Installation

```bash
# Check if Python is installed
python --version

# or
python3 --version
```

**Expected Output:**
```
Python 3.10.x
```

> ⚠️ **Don't have Python? ** Download it from [python.org](https://www.python.org/downloads/)

---

## 📦 Installation Methods

### Method 1: Git Clone (Recommended)

```bash
# 1. Clone the repository
git clone https://github.com/willow788/New-Year-Ball-Drop.git

# 2. Navigate to the project directory
cd New-Year-Ball-Drop

# 3. Verify installation
ls
```

**Expected Output:**
```
📁 Demonstration/
📁 Python Main Code/
📄 . gitignore
📄 README.md
```

---

### Method 2: Download ZIP

1. **Download** the repository
   - Go to [https://github.com/willow788/New-Year-Ball-Drop](https://github.com/willow788/New-Year-Ball-Drop)
   - Click the green **Code** button
   - Select **Download ZIP**

2. **Extract** the ZIP file
   ```
   📁 New-Year-Ball-Drop-main/
   ```

3. **Navigate** to the folder
   ```bash
   cd New-Year-Ball-Drop-main
   ```

---

## ✨ First Run

### Step 1: Locate the Main Script

```bash
cd "Python Main Code"
ls
```

You should see:
```
📄 NewYearBall.py
```

---

### Step 2: Run the Animation

```bash
python NewYearBall.py
```

**Or from the root directory:**
```bash
python "Python Main Code/NewYearBall.py"
```

---

### Step 3: Enjoy!  🎉

A window should appear showing:
```
┌─────────────────────────────────┐
│   🌟  ✨  ⭐  ✨  🌟          │
│                                 │
│        New Year Ball Drop       │
│                                 │
│           🔴 ← Ball             │
│            │                    │
│            ↓                    │
│         Animation...             │
└─────────────────────────────────┘
```

---

## 🔧 Troubleshooting Installation

### Problem 1: `python:  command not found`

**Solution:**
```bash
# Try using python3 instead
python3 --version
python3 "Python Main Code/NewYearBall.py"
```

---

### Problem 2: `No module named 'turtle'`

**Solution:**

Turtle is built-in with Python, but might be missing on some Linux systems: 

```bash
# Ubuntu/Debian
sudo apt-get install python3-tk

# Fedora
sudo dnf install python3-tkinter

# Arch Linux
sudo pacman -S tk
```

---

### Problem 3: Window Opens but Crashes

**Possible Causes:**
1. **Insufficient system resources** → Close other applications
2. **Outdated graphics drivers** → Update your GPU drivers
3. **Display scaling issues** → Try running on 100% display scale

**Debug Mode:**
```python
# Add this at the start of NewYearBall.py
import sys
print(f"Python:  {sys.version}")
print("Starting animation...")
```

---

## 🎯 Verification Checklist

- [ ] Python 3.7+ installed
- [ ] Repository downloaded/cloned
- [ ] Can locate `NewYearBall.py`
- [ ] Animation window opens
- [ ] Ball drops smoothly
- [ ] No error messages

---

## 🚀 Next Steps

Now that you have it installed: 

1. **Customize** → Check out [Color Schemes](Color-Schemes)
2. **Optimize** → Read [Performance Optimization](Performance-Optimization)
3. **Learn** → Explore [Code Architecture](Code-Architecture)

---

## 💡 Pro Tips

> 💎 **Tip 1:** Create a desktop shortcut for quick access! 
> 
> **Windows:**
> ```batch
> python "C:\path\to\New-Year-Ball-Drop\Python Main Code\NewYearBall.py"
> ```
> 
> **Mac/Linux:**
> ```bash
> #!/bin/bash
> python3 ~/New-Year-Ball-Drop/"Python Main Code"/NewYearBall.py
> ```

---

> 💎 **Tip 2:** Use a virtual environment for isolation
> ```bash
> python -m venv venv
> source venv/bin/activate  # Mac/Linux
> venv\Scripts\activate     # Windows
> ```

---

<div align="center">

### ✅ Installation Complete! 

**Ready to customize? ** → [Animation Settings](Animation-Settings)  
**Need help?** → [Troubleshooting](Troubleshooting)

🎊 **Happy Animating!** 🎉

</div>