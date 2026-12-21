<div align="center">

# plotatelier

**Publication-Ready *Nature* / *Science* / *Cell* Multi-Panel Figure Studio.**

A local-first, Figma-inspired scientific figure composer in your browser. Paste experimental CSV data, combine 6 pure-vector SVG chart types into journal-width multi-panel artboards (`89mm` / `183mm`), simulate colorblindness live, and export crisp **Vector SVG**, **300-DPI PNG**, or **LaTeX `\begin{figure}`** snippets.

[![CI](https://github.com/yokelyaooooo/plotatelier/actions/workflows/ci.yml/badge.svg)](https://github.com/yokelyaooooo/plotatelier/actions/workflows/ci.yml)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0f766e.svg)](https://yokelyaooooo.github.io/plotatelier/)
[![License: MIT](https://img.shields.io/badge/license-MIT-0f766e.svg)](./LICENSE)
[![Zero Deps](https://img.shields.io/badge/runtime%20deps-0-0f766e.svg)](./package.json)

**[🚀 Open Figure Studio](https://yokelyaooooo.github.io/plotatelier/)** · **English** · [简体中文](./README.zh-CN.md)

</div>

---

<div align="center">
  <img src="./assets/hero-studio.png" alt="plotatelier publication figure studio" width="100%" />
</div>

<br />

## Live Motion

<div align="center">
  <img src="./assets/demo.gif" alt="plotatelier palette switching, layout reflow, colorblind simulation, and export demo" width="100%" />
</div>

---

## Key Capabilities

- **6 Pure-Vector Scientific Chart Types** — Grouped Bar + Error Bars (SD / SEM / 95% CI) with jittered raw dots & significance brackets (`*`, `**`, `***`, `ns`), Box Plot (quartiles + 1.5×IQR whiskers + outliers), Scatter + OLS Regression + shaded 95% CI band + `R²` & `p`, Correlation Heatmap (Pearson `r`), Multi-Model ROC Curve (trapezoidal `AUC`), and Line Plot with shaded ribbon.
- **Real Journal Specs & Colorblind-Safe Palettes** — *Nature*, *Science*, *Cell*, and *NeurIPS* typography/tick presets; *NPG*, *Okabe-Ito*, *Viridis*, *Lancet*, and *Muted Monochrome* palettes; true millimeter artboards (`89mm` single-col, `183mm` double-col).
- **Built-in Colorblindness Simulation** — live Deuteranopia / Protanopia SVG `<feColorMatrix>` filter across the entire artboard.
- **Live Inline CSV Editor** — edit any panel's rows, title, axes, or chart type and see vector updates at 60fps.
- **Publication Exports** — standalone editable **SVG**, true **300-DPI PNG**, and copy-ready **LaTeX `\begin{figure}`** snippet.

## Screenshots

<table>
  <tr>
    <td width="50%">
      <img src="./assets/figure-export.png" alt="Clean exported 4-panel Nature vector figure" width="100%" />
      <p align="center"><sub><strong>Exported Vector Figure</strong> — ready for Illustrator, Inkscape, or Overleaf</sub></p>
    </td>
    <td width="50%">
      <img src="./assets/colorblind-dark.png" alt="Dark studio with Okabe-Ito palette and colorblind simulation" width="100%" />
      <p align="center"><sub><strong>Dark Studio + CVD Check</strong> — Okabe-Ito accessibility verification</sub></p>
    </td>
  </tr>
</table>

## Run Locally & Test

```bash
git clone https://github.com/yokelyaooooo/plotatelier.git
cd plotatelier
python -m http.server 8080
npm test
```

## License

[MIT](./LICENSE) © 2026 [yokelyaooooo](https://github.com/yokelyaooooo)
