# ⛏️ Interactive Mine Planner

A drag-and-drop mine layout optimizer for planning mine and booster placement with real-time coverage visualization.

## 🎮 [**Live Demo**](https://YOUR-USERNAME.github.io/mine-planner/interactive_mine_planner.html)
*(Replace with your actual GitHub Pages URL)*

## ✨ Features

- **Drag & Drop** - Move mines and boosters around the 45×20 field
- **Real-time Coverage** - See booster effect ranges (7-stud radius circles)
- **Collision Detection** - Prevents overlapping buildings
- **Visual Feedback** - Track which mines have booster coverage
- **Keyboard Shortcuts** - Fast workflow with hotkeys
- **Smart Suggestions** - Load optimized layouts instantly
- **Live Stats** - Track coverage percentage and building counts

## 🎯 Quick Start

1. **Open** `interactive_mine_planner.html` in any browser
2. **Click** "Load Suggested Layout" for optimized setup
3. **Drag** items to customize
4. **Ensure** all mines are within booster range!

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `1` | Add Mine (4×4) |
| `2` | Add Booster (2×3) |
| `R` | Toggle booster range circles |
| `Delete/Backspace` | Delete selected item |
| `Escape` | Cancel/Deselect |

## 🏗️ How to Use

1. **Place Mines**: Press `1` or click "Add Mine", then click canvas to place 4×4 mines
2. **Place Boosters**: Press `2` or click "Add Booster", then place 2×3 boosters
3. **Move Buildings**: Click and drag any mine or booster to reposition
4. **Delete Buildings**: Click to select (green outline), press Delete
5. **View Coverage**: Toggle ranges with R key to see 7-stud booster circles
6. **Optimize**: Adjust until all mines are covered by boosters!

## 📊 Building Specs

- **Mine**: 4×4 footprint, **no range effect** (just produces resources)
- **Booster**: 2×3 footprint, **7-stud effect radius** (boosts nearby mines)
- **Field Size**: 45 studs × 20 studs
- **Goal**: Every mine must be within at least one booster's 7-stud range

## 💡 Strategy Tips

- Place boosters centrally to cover multiple mines
- Each booster can cover mines within 7 studs from its center
- Maximize efficiency by overlapping booster coverage areas
- Aim for 100% mine coverage with minimum boosters

## 🎨 Visual Guide

- **Gold buildings (M)** = Mines (4×4)
- **Blue buildings (B)** = Boosters (2×3)
- **Blue circles** = Booster coverage area (7-stud radius)
- **Green outline** = Selected building
- **Red flash** = Invalid placement (collision)

## 🛠️ Technical Details

- Pure HTML/CSS/JavaScript (no dependencies)
- Canvas-based rendering with grid overlay
- Real-time collision detection
- Coverage tracking: Mines covered vs total mines

## 📝 License

Free to use and modify!

## 🤝 Contributing

Feel free to fork and submit PRs!

---

Made with ❤️ for optimal mining operations
