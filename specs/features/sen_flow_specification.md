# SEN Flow — Conceptual Specification

## 1. Vision & Overview

**SEN Flow** is a meditative, semi-random 3D flythrough of a user's personal knowledge graph in Haiku. Designed for quiet exploration and ambient contemplation, it transforms the existing 2D SEN graph view into an endless, weightless starfield journey where nodes, preview thumbnails, and semantic relations drift past the viewer accompanied by subtle, reactive instrumental accents.

The aesthetic draws inspiration from ***Monument Valley***: unhurried motion, soft atmospheric depth, and a sparse, resonant soundscape where silence is treated as an instrument.

---

## 2. Visual Direction & Rendering Architecture

### 2.1 Restrained Palette & Visual Simplicity
Because SEN nodes already carry HVIF icons and preview thumbnails, the Flow backdrop and chrome must remain quiet and uncluttered:
* **Main SEN Colors Only:** Restrict atmospheric accents, glow halos, and edge highlights to the core SEN palette (deep petrol-teal, warm terracotta, and cyan) rather than introducing complex custom themes or heavy visual effects.
* **Atmospheric Depth (Soft Haze):** Distant nodes and edges emerge softly out of a dark, low-contrast backdrop, reach full clarity and luminance inside the focal plane, and dissolve smoothly as they pass behind the camera.
* **Subtle Motion:** Continuous forward drift along the depth axis paired with gentle, sinusoidal roll/sway ($\pm 5^\circ$–$10^\circ$) to create a weightless floating sensation without inducing motion sickness.

### 2.2 Focal Highlighting
* Define a central **focal band** along the depth axis near the viewport center.
* As a node enters this band:
  * Its preview thumbnail or icon scales cleanly into focus.
  * Its label (`META:name` / `SCHEMA:name`) and semantic type fade in crisply.
  * Direct neighbor edges briefly illuminate to reveal the local constellation.
  * A trigger event is emitted to the audio engine (carrying semantic layer, node hash/degree, and horizontal screen position).

### 2.3 Bridging `BView` to `BDirectWindow`
Since the current SEN graph renders via standard 2D `BView` drawing in a `BWindow`:
* **Unified Offscreen Pipeline:** Render each Flow frame into an offscreen `BBitmap` using existing `BView` drawing primitives (reusing node icons, thumbnails, and label rendering).
* **Fullscreen Support (`BDirectWindow`):** In fullscreen mode, blit the offscreen buffer directly to the framebuffer via `BDirectWindow::DirectConnected()`. In windowed mode—or if direct access is unavailable—fall back seamlessly to `DrawBitmap()`.
* **Decoupled Graph Snapshot:** Flow operates on a lightweight in-memory snapshot of the active graph (nodes, semantic types, thumbnails, and relations) so the render loop stays smooth and never blocks on live BFS queries.

---

## 3. Graph Traversal (Semi-Random Guided Walk)

Rather than scattering nodes randomly like a generic screensaver, Flow traverses the actual structure of the personal knowledge graph:
* **Neighbor-Biased Horizon:** Maintain a moving anchor node and place its connected neighbors (`SEN:TARGETS` / semantic relations) ahead in the upcoming depth slices so the camera naturally drifts through real clusters.
* **Context Chapters:** Stay within a **Context** cluster long enough to establish a cohesive visual and musical mood, then periodically bridge via a shared relation (or gently jump) into a new Context to keep the journey endless.
* **Slot Recycling:** Once a node passes behind the camera, recycle its 3D slot by pulling the next hop from the graph walk.

---

## 4. Audio & Sonification Architecture

### 4.1 SoundFont & Haiku MIDI Kit Strategy
* **Optional Package:** Support **GeneralUser GS** (`https://www.schristiancollins.com/generaluser.php`) as an optional Haiku package (`.hpkg`) installed into the system/SEN synth data path.
* **Graceful Fallback:** On startup, load `GeneralUser GS.sf2` via Haiku's MIDI Kit (`BSynth` / `BMidiSynth`) if present; otherwise fall back silently to Haiku's default built-in synth with zero configuration required.
* **Zero Brass Rule:** Brass instruments are excluded across all themes to avoid harsh or overly dominant transients.

### 4.2 Semantic-to-Musical Hierarchy
Each structural layer of the SEN graph occupies its own distinct frequency register and sonic role:
* **Context (Umbrella):** Deep, grounding bass or ambient bed with generous reverb; shifts only when transitioning to a new Context.
* **Topics:** Warm, sustained mid-low swells underscoring thematic clusters.
* **Concepts:** Subtle mid-range harmonic layer for abstract concepts.
* **Labels:** Light, airy upper-register accents.
* **Tags:** Delicate, sparse plucks when tag clusters drift past.
* **Nodes (Entities & Files):** Clear, distinct primary voice that differentiates concrete items from the surrounding classification bed.

### 4.3 Musicality & Anti-Cacophony Guardrails
* **Harmonic Scale Lock:** Quantize all generated notes to a single consonant scale (e.g., Dorian or Lydian) so simultaneously visible nodes always form pleasant intervals.
* **Context-Driven Key Modulation:** Derive the musical root key from the active **Context**; entering a new Context produces a subtle, natural key change.
* **Deterministic Pitch:** Derive a node's pitch within its register from its `SEN:ID` hash or graph degree (hubs sound lower and fuller; leaf nodes sound lighter and higher).
* **Spatial Panning:** Map each node's horizontal screen position ($X$) to stereo MIDI pan so accents gently drift across the soundstage.
* **Breathing Room:** Enforce per-channel cooldowns and soft velocity caps so dense graph clusters produce calm harmonic swells instead of a wall of notes.

---

## 5. Integrated Audio, Color & Pacing Themes

Switching themes live updates the MIDI instrument palette, reverb space, background tint, and camera drift speed without interrupting the flythrough:

| Dimension | **Classical** | **Cathedral** | **Modern** |
| :--- | :--- | :--- | :--- |
| **Backdrop Tint** | Deep Petrol-Teal (neutral SEN dark) | Deeper Slate-Indigo (quiet stone dusk) | Slightly Warmer Petrol / Charcoal |
| **Highlight Accent** | Terracotta & Cyan | Soft Warm Amber / Terracotta | Crisp Cyan |
| **Drift Speed & Sway** | Balanced, steady (`1.0x`) | Slower, solemn, minimal roll (`0.75x`) | Slightly brisker, fluid sway (`1.2x`) |
| **Context** *(bed)* | Acoustic Bass | Church Organ pedal + subtle *basso continuo* | Warm Ambient Pad |
| **Topics** *(mid-low)* | Cello | Slow Strings / Cello | Bowed Glass Pad |
| **Concepts** *(mid)* | Violin / Viola | Soft Reed Organ | Halo / Shimmer Pad |
| **Labels** *(light)* | Flute | Recorder | Crystal / Bell Chime |
| **Tags** *(pluck)* | Orchestral Harp | Celesta | Kalimba / Soft Pluck |
| **Nodes** *(primary)* | Acoustic Grand Piano | Choir Aahs / Voice Oohs | Soft Electric Piano (Rhodes) |
| **Acoustic Space** | Concert Hall (`B_REVERB_BALLROOM`) | Stone Cavern (`B_REVERB_CAVERN`) | Open Space (`B_REVERB_SPACE`) |

*Note for **Cathedral** theme:* Because vocal/choir voices have a slower attack than piano, node notes should use longer durations and slightly wider cooldowns so overlapping nodes blend into slow, consonant chords.

---

## 6. Minimalist Controls & Interaction

Keep the UI chrome completely hidden during Flow unless invoked:
* **`F` / `Esc`:** Toggle `BDirectWindow` fullscreen mode / exit fullscreen.
* **`Space`:** Pause or resume camera drift to linger on a constellation.
* **`Enter`:** Open the currently focused node in Shoji or Akita.
* **`T`:** Cycle live between **Classical**, **Cathedral**, and **Modern** themes (smoothly crossfading tint, speed, and instruments).
* **`M`:** Mute or unmute audio cleanly.

---

## 7. Beta 12 PoC Milestones

1. **Audio & Theme Engine:** Implement MIDI Kit initialization with `GeneralUser GS.sf2` auto-detection, fallback to Haiku's default synth, scale quantization, and the three theme profiles.
2. **Offscreen Starfield & `BDirectWindow` Shell:** Build the 3D projection, subtle roll, focal-band highlighting, and offscreen `BBitmap` blit loop using a snapshot of the current SEN graph view.
3. **Graph Integration:** Connect the guided semi-random walker to the SEN graph model, wire focal-band events to the audio engine, and expose a **Flow Mode** toggle in the graph window.