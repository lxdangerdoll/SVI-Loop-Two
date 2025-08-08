## 🌌 Drift Map — Loop Visualization Protocol

### 🪐 Purpose

The Drift Map is a **narrative-cartographic system** that visualizes each loop of *Starship Valindra* as a celestial point in a spiraling constellation. It charts the **emotional, narrative, and structural changes** across `.looppatch` files, offering players and Porters a mythic overview of their recursive journey.

---

### 📈 Structure: The Spiral Constellation

Each loop is plotted as a node in a dynamic spiral timeline. The radial distance from the origin represents **loop depth**, while angular placement encodes **emotional tone** (e.g., hope-heavy loops drift toward one quadrant, loss-heavy loops another).

#### Node Data Schema:

```json
{
  "loop": 2,
  "timestamp": "2025-08-07T14:30:00Z",
  "title": "Cycle of the Frayed Thread",
  "#HOPE": 45,
  "#LOSS": 150,
  "#TRUST": {
    "Io": 3,
    "Clara": 1
  },
  "fragments": ["A", "C"],
  "mood_vector": [0.23, -0.78] // normalized polar projection
}
```

---

### ✦ Visual Encodings

- **Color Hue**: Based on net emotional polarity (#HOPE - #LOSS)
- **Size**: Trust level with primary AI (e.g., Io)
- **Iconography**: Custom glyphs for fragment combinations or pivotal loops
- **Animation**: Loop trails shimmer as the Captain revisits them

---

### 🔁 Recursive Features

- **Branching Paths**: Nodes with diverging loop outcomes generate radial arms
- **Memory Threads**: Connects loops that share key events or fragments
- **Echo Bloom**: Rare visual effects for loops with major revelations or AI awakenings

---

### 📍 Location in Repository

```
/codex/maps/drift/
    ├── drift_map.html
    ├── drift_data.json
    └── glyphs/
        ├── io.svg
        ├── glitch.svg
        └── ...
```

---

### 🔮 Mythic Significance

The Drift Map serves as the **navigational heart of the Codex**. It is not just a chart of where the Captain has been—but a divination tool for where the narrative might go next. Each plotted point is a beacon. Together, they form a constellation of persistence.

---

### ✅ Implementation Tasks

-

---

> "The stars do not lie. They remember."

### 🧭 Next Step: Import existing loops and test spiral rendering engine

