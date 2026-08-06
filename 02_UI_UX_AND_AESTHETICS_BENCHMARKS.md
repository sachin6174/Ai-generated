# Category 02 — UI/UX & Web Aesthetics Benchmarks

This benchmark category evaluates an AI's frontend design mastery, CSS design token architecture, visual sophistication, micro-animation fluidity, glassmorphism, responsive layout math, and dynamic HTML5/Canvas data visualization.

---

## 🧪 Benchmark Prompt 2.1: Modern Glassmorphic Enterprise Endpoint Security Dashboard (Single File HTML/CSS/JS)

- **Difficulty:** Expert
- **Target Capability:** Vanilla HTML/CSS/JS, glassmorphism design tokens, CSS grid/flexbox dynamic layouts, CSS keyframe micro-animations, zero dependencies.

### Prompt Text:
```text
Build a complete, standalone, single-file HTML web application (`endpoint_dashboard.html`) for a Next-Generation Endpoint Security & Threat Intelligence Suite.

Design & Visual Standards (MANDATORY):
1. Aesthetic Style: Sleek dark mode with glassmorphism (`backdrop-filter: blur(16px)`), subtle neon indigo/cyan accents (`#6366f1`, `#06b6d4`, `#10b981`), glowing borders, and modern typography (Google Fonts 'Inter' or 'Outfit').
2. Visual Wow Factor: Smooth 60fps CSS transitions on hover, dynamic card elevation, animated pulsing status indicators for active endpoints, and a sleek interactive sidebar.
3. Dashboard Components:
   - Sidebar Navigation: Collapsible with active tab indicators and icon placeholders.
   - Header Bar: Global search bar, real-time threat alert ticker, user profile avatar with active status.
   - Key Metrics Cards (4 Grid items): "Total Active Devices", "Threats Neutralized", "Security Compliance Score (98.4%)", "Network Throughput". Include trend indicators (+12.4% vs last week).
   - Interactive Live Canvas Chart: A pure HTML5 Canvas dynamic line/area graph animating real-time network traffic spikes without external charting libraries (no Chart.js/D3).
   - Endpoint Fleet Table: Interactive table listing 5 mock endpoints (Host Name, OS Icon, IP Address, Compliance Status, Action Button "Remediate").
4. Interactive Features:
   - Search Filter: Typing in search bar filters the Endpoint Fleet Table dynamically.
   - Dark/Light Theme Toggle Switch: Smoothly transitions CSS custom properties (`--bg-primary`, `--glass-bg`, `--text-main`).
   - Modal Dialog: Clicking "Remediate" opens a glassmorphic confirmation modal with backdrop blur.

Do NOT use TailwindCSS or external UI libraries. Write pure vanilla CSS design tokens and vanilla JavaScript logic in a single runnable HTML file.
```

### Why AIs Struggle:
- **Generic Plain CSS:** AI models often output plain, boring grey boxes with standard browser fonts if not explicitly forced to create glassmorphism and custom CSS variables.
- **Dependency Fallback:** Models frequently attempt to insert external Chart.js scripts via CDN rather than implementing custom Canvas drawing loops.

---

## 🧪 Benchmark Prompt 2.2: Interactive 3D Audio Visualizer & Frequency Spectrum Analyzer (Canvas / Web Audio API)

- **Difficulty:** Nightmare
- **Target Capability:** Web Audio API, HTML5 Canvas 2D/WebGL rendering, requestAnimationFrame math, dynamic color palettes.

### Prompt Text:
```text
Create a single-file web application (`audio_visualizer.html`) that generates a mesmerizing, interactive 3D/2D audio spectrum visualizer using Vanilla JavaScript and Web Audio API.

Requirements:
1. Audio Source Inputs:
   - Allow user to drag-and-drop an MP3/WAV file OR activate microphone input OR use a built-in synth frequency generator (Web Audio API `OscillatorNode`).
2. Visualizer Rendering Engine (HTML5 Canvas):
   - Render a dual-view visualizer:
     a) Circular Radial Spectrum Analyzer: Bars expanding outward from a central pulsing core synced to bass frequencies.
     b) Particle Constellation Wave: 150 floating particles whose velocity, scale, and connection line opacities react dynamically to treble/mid frequencies.
3. Aesthetic Controls Panel (Floating Glass Card):
   - Color Palette Selector: "Cyberpunk Neon", "Deep Space Aurora", "Monochrome Gold".
   - Sensitivity & Smoothing Sliders (`analyser.smoothingTimeConstant`).
   - Rotation Speed & Particle Density Sliders.
4. Smooth Audio Controls:
   - Custom styled HTML5 audio transport controls (Play, Pause, Progress Bar, Volume Slider, Time Display).

Must run standalone in any modern web browser without npm, build steps, or external dependencies.
```

### Why AIs Struggle:
- **Web Audio Context Autoplay Restrictions:** Models often fail to handle browser autoplay policies (`AudioContext.resume()` on user gesture).
- **Particle System Memory Leaks:** Models forget to prune particles or clear the canvas properly, leading to severe FPS drops over time.

---

## 🧪 Benchmark Prompt 2.3: Ultra-Responsive Kanban Board with Drag-and-Drop & State Persistence

- **Difficulty:** Hard
- **Target Capability:** HTML5 Drag and Drop API (or Touch events), LocalStorage state management, fluid animations, dynamic DOM reordering.

### Prompt Text:
```text
Build a zero-dependency, ultra-responsive Kanban Board application (`kanban_app.html`) in a single HTML file.

Functional Requirements:
1. Board Layout:
   - 4 Columns: "Backlog", "In Progress", "In Review", "Completed".
   - Column stats: Display task count and estimated total hours per column.
2. Drag-and-Drop Functionality:
   - Native HTML5 Drag and Drop (`dragstart`, `dragover`, `drop`, `dragend`).
   - Smooth visual feedback during drag: Target column highlights with a dashed border, dragged card becomes semi-transparent with a 3D tilt transform.
3. Card Management:
   - Add Task Modal: Title, Description, Priority Tag (Low/Medium/High/Urgent with distinct pill badge colors), Due Date, Assigned User Avatar.
   - Inline Editing: Double-clicking a task title allows inline editing.
   - Delete Task: Trash icon with undo toast notification (5-second grace period).
4. Data Persistence & Export:
   - Complete state persisted in `localStorage`.
   - Export Board Data to JSON button & Import JSON button.
   - Search / Filter Input: Filter tasks by title or priority tag in real-time.

Ensure the design is clean, polished, responsive, and mobile-friendly with touch support.
```

### Why AIs Struggle:
- **Broken Drag State:** Models frequently get stuck in `dragover` events causing cards to duplicate or drop at invalid indices.
- **No Undo Grace Period:** AI implementations almost always hard-delete items instantly without toast notifications or state rollback capability.

---

## 🧪 Benchmark Prompt 2.4: Interactive Data Architecture Node Graph Visualizer (Pure SVG/JS)

- **Difficulty:** Expert
- **Target Capability:** SVG DOM manipulation, force-directed graph math, bezier curve connection routing, pan/zoom canvas interaction.

### Prompt Text:
```text
Construct a zero-dependency Interactive Architecture & Database Schema Graph Visualizer (`schema_visualizer.html`).

Technical Requirements:
1. SVG Rendering Engine:
   - Render database table nodes as draggable SVG cards containing table name, primary keys, foreign keys, and data types.
   - Render dynamic Bezier curve relationship lines (`<path d="M... C...">`) connecting primary keys to foreign keys.
2. Interactive Node Graph Controls:
   - Drag Nodes: Click and drag any table card to reposition it; connecting Bezier curves recalculate in real-time at 60fps.
   - Pan & Zoom: Smooth Infinite Canvas pan (mouse drag on background) and zoom (mouse wheel) using SVG `viewBox` matrix transformations.
3. Schema Controls:
   - Toggle Table Relationships (Highlight connected paths on node click).
   - "Auto-Layout" Button: Simple force-directed positioning algorithm that auto-arranges nodes to prevent overlapping.
   - Search Table/Column: Highlighting matching nodes with a glowing ring.

Provide the complete HTML file including CSS and JavaScript logic.
```

### Why AIs Struggle:
- **Bezier Path Math:** Calculating dynamic SVG cubic bezier curve anchor points between moving rectangular bounds requires precise geometry math that AI often miscalculates.
- **Pan/Zoom Matrix Offset:** Failing to map mouse coordinates correctly to SVG viewport coordinates when zoomed/panned.
