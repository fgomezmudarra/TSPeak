# ChemPath

A lightweight, zero-dependency browser tool for plotting chemical reaction energy profiles with multi-panel layouts, independent label/value/barrier controls, and `SVG`, `PNG`, and `JSON` export.

## Features

* **No external dependencies:** Single self-contained HTML file (`chempath.html`) built with pure HTML, CSS, JavaScript, and inline SVG.
* **Multi-panel layouts:** Supports `1x1`, `1x2`, `2x1`, and `2x2` grids with individual panel tags and legend placement.
* **Multiple pathways per panel:** Compare reaction pathways with customizable colors and line styles (`solid`, `dashed`, `dotted`).
* **Granular label and value control:** Toggle visibility and customize colors for state labels, energy values, and step barriers at both the panel and individual stationary-state level, plus per-state `dx`/`dy` label offsets.
* **Chemical notation formatting:** Supports subscript (`_{...}`) and superscript (`^{...}`) syntax in labels, legends, and axis titles.
* **Data & figure export:** Save and reload full project states as `.json`, paste or copy CSV rows (`Label, Energy, PosX`), and export vector `.svg` or high-resolution `.png` figures.
* **Flexible workspace:** Toggle between standard and wide (`780px`) control panels, switch between side-by-side and stacked layouts, or hide the sidebar for full-width inspection.

## Usage

1. Download or clone the repository from `https://github.com/frank25gm/chempath`.
2. Open `chempath.html` in any modern web browser.
3. Configure your layout, axes, pathways, and stationary states in the control panel (or load an existing `.json` project file).
4. Export your figure as `.svg` or `.png`, and save your session as `.json` to revisit or edit later.

## CSV Input Format

When using **Paste CSV**, enter one stationary state per line using commas, semicolons, or tabs:

```text
R, 0.0, 0
Int_{1}, -5.0, 1
TS_{1}^{‡}, 12.0, 2
P, -15.0, 3
