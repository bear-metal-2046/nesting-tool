# 2046 Vector Nesting Tool

A free, browser-based nesting tool from **Bear Metal 2046** (Tahoma High School robotics).
Drag in DXF, SVG, PDF or Illustrator part files, choose how many of each, and the tool packs them onto a sheet of 1/8″ plywood, ready to save as a PDF for a Trotec laser (Ruby).

**▶ Open the tool:** https://YOUR-ORG.github.io/YOUR-REPO/

## Features
- DXF, SVG, PDF and AI files as cut parts; red lines cut, black/gray engrave
- True-shape nesting with automatic rotation and pattern layouts
- Standard 12″ × 12″ sheet, custom sizes up to 29″ × 17″
- Scrap-wood mode: photograph used pieces and nest on what's left
- Engraved text (vector outlines), outline art, drawings and pictures
- Saves PDF or SVG with red 0.001″ hairline cuts and kerf compensation
- Runs entirely in the browser. Nothing is uploaded anywhere.

## Example parts
The `examples/` folder has 8 practice DXF files. The same parts are built into the tool's **Examples** menu.

## Running offline
Download `index.html` and open it in Chrome or Edge. It works with no internet connection.

## Version history
See [CHANGELOG.md](CHANGELOG.md).

## Credits and licenses
Built for Bear Metal 2046. The page bundles open-source libraries (jsPDF and others, MIT license) and open-license fonts (SIL Open Font License). Library license notices are kept inside `index.html`.
