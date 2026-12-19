# Changelog: 2046 Vector Nesting Tool

All notable changes to the 2046 Vector Nesting Tool are listed here, newest first.
Version numbers follow `MAJOR.MINOR`: bump the minor number (1.1, 1.2 …) for new features and fixes, and the major number for big redesigns.

---

## [V1.0] – 2026-12-19 · First public release

First version published on GitHub Pages for Bear Metal 2046 and Tahoma robotics/engineering classes.
Everything below the line was built and tested during development (Dec 15–19, 2026) and ships in V1.0.

### What's in V1.0, by area

**Bringing in parts**
- Drag and drop or pick **DXF, SVG, PDF and Illustrator (.ai)** files as cut parts.
- Units detected automatically (DXF units setting; SVG mm/cm/in/pt/px; PDF/AI points).
- Files with several separate shapes become separate parts.
- **Colors are kept** from AI, PDF and SVG files: red lines cut, black and gray stay as engraving and travel with their part.
- **Examples** menu with 8 built-in practice parts (coaster, keychain tag, gusset plate, L bracket, spur gear, bearing plate, star ornament, finger-joint box).
- **Recent** menu keeps the last 10 part files opened on that computer.

**Nesting**
- True-shape nesting (parts nest by their real outlines, not bounding boxes), with automatic rotation.
- Pattern layouts for repeated parts: straight rows, staggered rows and flipped pairs.
- Locked pairs, several placement rules and shuffled orders, keeping the layout that fits the most.
- Exact-spacing finishing pass so parts sit at the set gap.
- Quick drop-in when parts are added; **Re-nest** button (turns yellow after changes) runs the full best-fit search.
- Warnings when not all parts fit ("Only X of Y fit"), and when a single part is too big for the sheet.
- Defaults: 0.025″ gap between parts, 0.05″ edge margin, 0.004″ laser kerf compensation in saved files.

**Sheets and scrap wood**
- Standard 12″ × 12″ sheet selected by default; custom size up to 29″ × 17″ (Speedy 300 bed).
- **Scrap piece** mode: photograph up to 4 scraps at a time (up to 12 per session); the app finds each piece and its corners automatically, then nests only on the remaining wood.
- Each scrap can have its own full size (12 × 12, 12 × 18, 12 × 24 or typed in), and saves as its own numbered PDF (‑01, ‑02 …).

**Engraving**
- **Add text** box (replaces the old name/period fields) with Place on selected part, Place on sheet, and Put on every part.
- Arial Bold–style default (Liberation Sans) plus 10 open-license fonts such as Xolonium and Saira Stencil, all saved as vector outlines so Ruby never needs the font; Engrave or Cut letters option.
- Text shapes: straight, curved on an arc, or following the part's edge.
- Text placed automatically in the most open spot on a part.
- Outline art built from each part's shape (10 styles: line, double, dashes, dots, zigzag, waves, scallops, flames, stars, solid) with inset, ring count, hole clearance and line weight.
- Basic drawing tools.
- **Add a picture** (JPG, PNG, GIF, WebP, BMP, SVG): trace to vector outlines or engrave as a grayscale photo.
- Rotate pictures, drawings and text by 90° buttons, an angle box or a drag handle.
- Word filter on typed text and file names, with a per-computer teacher log at `#teacher`.

**Saving for the Trotec Speedy 300 / Ruby**
- PDF (default) and SVG export. Cuts are pure red (255,0,0) 0.001″ hairlines; engraving is black/gray.
- "Save this sheet as…" / "Save all sheets as…" open the Windows Save As window (Chrome/Edge) so students can pick the thumb drive; file name prefilled from the first line of text.

**Everyday use**
- Undo/Redo buttons plus Ctrl+Z / Ctrl+Y (last 60 steps).
- Zoom buttons, Ctrl+scroll and pinch zoom.
- Bear Metal look matching the Bend Simulator; light and dark mode; runs fully offline from one HTML file.

---

## Development history (before V1.0)

### 2026-12-19
- Added Examples menu (8 parts) and limited Recent to 10 files.
- Adding parts is now instant; the full best-fit search runs when Re-nest is clicked.
- Default spacing tightened to 0.025″ between parts and 0.05″ edge margin; added exact-spacing finishing pass.
- New pattern layouts (rows, staggered rows, flipped pairs): the 3.5″ coaster now fits 9 on a 12×12 instead of 8.
- AI, PDF and SVG files keep their colors: red cuts, black/gray engraves.
- Read PDF and Illustrator (.ai) files directly as cut parts.
- Replaced the name and period boxes with a general **Add text** box.
- Fixed header font so every letter of "Vector Nesting Tool" uses the same font.

### 2026-12-18
- SVG files import as cut parts.
- Renamed to **2046 Vector Nesting Tool V1.0** with the Bend Simulator–style header.
- Each scrap piece can have its own full size.

### 2026-12-17
- Better nesting: locked pairs, more placement rules and shuffled orders (up to 4 more parts per crowded sheet).
- Curved text (arc and follow-the-edge) and smarter text placement.
- Free rotation for pictures, drawings and text; zoom in/out.
- Picture import with vector tracing or grayscale photo.
- 10 built-in fonts saved as outlines.
- Up to 12 scrap pieces per session, 4 per photo, with photo tips.
- Laser kerf compensation in saved files.

### 2026-12-15
- Scrap piece mode with automatic piece and corner detection from a photo; several scraps per photo; each scrap saves as its own numbered PDF.
- Undo and Redo.
- Outline art from part shapes, and basic drawing tools (replacing the earlier clip-art library).
- Save As window with student-named files.
- Word filter and teacher log.
- Removed PNG and DXF export (PDF and SVG only).
- Recent files list, part-too-big warning, "only X of Y fit" warnings.
- Opens on a blank 12×12 sheet; rotation always on; simplified controls.
- Bear Metal styling.
- First build: DXF drag-and-drop, quantities, true-shape nesting, red hairline cuts, engraved text, PDF export for Trotec Ruby.

---

<!-- Template for the next release: copy this block above the V1.0 section.

## [V1.1] – YYYY-MM-DD
### Added
- 
### Changed
- 
### Fixed
- 
-->
