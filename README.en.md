# APDL Post Toolkit

English | [中文](README.md)

A general-purpose **ANSYS Mechanical APDL post-processing toolkit**: it **extracts data** from solution result files (`.rst` / `.rth`), **saves data tables**, **batch-outputs multiple contour plots**, and uses an **interactive web console** to visually fine-tune contour details (view / layout / legend / background / title) before exporting APDL commands with one click.

It is independent of any specific simulation (e.g. SLM/LPBF process) and can be reused directly; all macros are pure APDL with no third-party dependencies.

---

## Feature Overview

| Capability | Entry point | Description |
|---|---|---|
| **Data extraction** | `macros/extract_path.mac` | Extract scalar results along any straight path (PATH/PPATH/PDEF) |
| **Data extraction** | `macros/extract_set.mac` | Extract full result tables for currently selected nodes/elements (PRNSOL/PRETAB) |
| **Data table saving** | the two macros above | Output CSV / text tables (`*CFOPEN`/`*VWRITE`, `/OUTPUT`) |
| **Multiple contour outputs** | `macros/multi_plot.mac` | Batch-output 7 PNGs: SEQV/SX/SY/SZ/USUM/UZ/TEMP |
| **Contour detail setup** | `macros/plotfmt.mac` | Layout macro: **no occlusion** (legend right-aligned, not covering the model), **not full-bleed** (keeps margins), **centered** (centroid-centered) |
| **Contour detail setup** | `web/apdl_plot_console.html` | Web config console: real-time 3D preview + three-constraint auto validation + full parameter set (result stage/component/background color/output format), real-time APDL export; command panel is grouped by category with **semi-transparent color bands** (colors match the legend), no inline explanatory text, copy/download yields pure APDL; supports **custom section planes** (arbitrary plane defined by 3 points or origin+normal, via `WPLANE`+`/CPLANE`, 3D preview crops synchronously); result items cover stress/displacement/temperature/temperature gradient/heat flux/strain |
| **Data extraction (web)** | `web/apdl_plot_console.html` | Top toggle on the left panel: **plot** (contour) ／ **data points + curve** (1-D curve preview), hiding unrelated sections per mode. Extract block supports two modes: path PATH / selection SET; choose data type+component, export **fully inline** extraction commands (no macro dependency); upload exported CSV to replace the curve with measured values |
| **Birth & death** | `web/apdl_plot_console.html` | Two toggles in section 04: **count** (`ESEL,S,LIVE`+`*GET` counting live/dead elements, plot mode only) and **live-only** (`ESEL,S,LIVE` before plot; `ESEL,R,LIVE` / `NSLE,R` for data selection; only draws/reads the already-born part) |
| **Command library** | `web/apdl_cmd_library.html` | Search/filter APDL commands (post-processing focused, 47 built-in); **custom add/edit/delete** entries (localStorage persisted); click an entry to see syntax/parameters/example, one-click copy |

Three hard layout constraints (guaranteed by `plotfmt.mac` and the web console):

1. **No occlusion** — `/PLOPTS,INFO,3` + `/PLOPTS,WINS,ON` places the legend outside the model window to the right, never covering the model;
2. **Not full-bleed** — `/AUTO,1` followed by `/DIST,1,PF_DIST,1` (default 1.15) shrinks by 15%, leaving margins on all sides;
3. **Model centered** — `/FOCUS,1,AUTO` locks the model centroid, making the window symmetric about the model.

---

## Directory Structure

```
APDL_post_toolkit/
  macros/
    plotfmt.mac        Contour layout setup (no occlusion / not full-bleed / centered) — call once before each plot
    extract_path.mac   Extract results along a path -> CSV
    extract_set.mac    Selected node/element result table -> text/CSV
    multi_plot.mac     Batch-output 7 common contour PNGs
  web/
    apdl_plot_console.html   Interactive web config console (real-time preview + APDL export)
    apdl_cmd_library.html    Command library (built-in post-processing commands + custom add/edit/delete)
  examples/
    demo_plot.inp      Contour output example (plotfmt + PLNSOL + multi_plot)
    demo_extract.inp   Data extraction example (extract_path + extract_set)
  docs/
    usage.md           Macro parameters and command reference (Chinese)
    usage.en.md        Macro parameters and command reference (English)
  LICENSE              MIT
  README.md            (Chinese)
  README.en.md         (English)
```

---

## Quick Start

### 1) Web config console (recommended entry, interactive tuning)

Open `web/apdl_plot_console.html` in a browser:

1. Fill in model geometry (base / part dimensions; defaults are a 3×3×3 mm case, editable);
2. Adjust view, margin `PF_DIST`, legend, background, title, result component (`S,EQV`/`S,X`/`U,SUM`/`TEMP`…);
3. The right panel generates APDL commands in real time; three status lights auto-validate **no occlusion / not full-bleed / centered**;
4. Click **Copy** or **Download .mac** to get the command block, then paste into ANSYS post-processing.

### 2) Pure macro approach (batch)

```apdl
/POST1
FILE,myjob,rst            ! structural results; use ,rth for thermal
SET,LAST
plotfmt                   ! layout setup (default isometric, 15% margin, white background)
/TITLE,Residual von Mises stress [MPa]
PLNSOL,S,EQV
```

Batch-output 7 common contours:

```apdl
/POST1
FILE,myjob,rst
SET,LAST
plotfmt
multi_plot
```

---

## Reproduction Environment

- ANSYS Mechanical APDL (any reasonably recent version; all macro commands are long-stable commands)
- Optional: open the web console in a browser (Chrome/Edge/Firefox); Three.js and fonts load via CDN (requires internet)

---

## License

[MIT](LICENSE). Free to use, modify, and redistribute (retain the copyright notice).
