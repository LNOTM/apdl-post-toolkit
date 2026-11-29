# APDL Post Toolkit — Macro Parameters and Command Reference

English | [中文](usage.md)

All macros are pure APDL; enter `/POST1` and load the result file before calling them.

> **Macro loading (tested on ANSYS 2022 R1)**: copy the `.mac` file **into the current working directory**
> (or run from within the macro directory) to invoke it by name (e.g. `extract_set`). Tested: `INCLUDE`,
> `$APDL_PATH`+`$INCLUDE`, and `/PSEARCH` **all fail** to load macros from a non-working directory in this
> version; the web console therefore uses **fully inline** commands instead of relying on macro files.

---

## `plotfmt.mac` — Contour Layout Setup

Call once (after entering `/POST1`, `FILE`, `SET,LAST`, and before the first plot). Guarantees every subsequent contour is: **no occlusion / not full-bleed / centered**.

Optional parameters (set before calling; all have defaults):

| Parameter | Default | Meaning |
|---|---|---|
| `PF_DIST` | `1.15` | Margin scale factor (`/DIST,1,PF_DIST,1`; >1 shrinks whitespace) |
| `PF_UPN` | `1` | Vertical axis: 1=Z  2=Y  3=X (`/VUP`) |
| `PF_VX/PF_VY/PF_VZ` | `1 1 1` | Default isometric view vector (`/VIEW`) |
| `PF_GFILE` | `1600` | PNG pixel height |
| `PF_EFACET` | `4` | Surface tessellation (16 faces/edge) |
| `PF_BG` | `0` | Background: 0=white  1=black |

Single plot after calling:

```apdl
/TITLE,Residual von Mises stress [MPa]
PLNSOL,S,EQV        ! or TEMP / U,SUM / S,X / S,Z / U,Z / TG,Z / TF,Z / EPEL,EQV ...
```

When changing view/section/zoom, re-set `VIEW/VUP/FOCUS/AUTO/DIST` before `PLNSOL` (see the comment template in the file).

---

## `extract_path.mac` — Path Extraction -> CSV

```apdl
extract_path, x1,y1,z1, x2,y2,z2, npts
```

Optional parameters (set before calling; **strings must be single-quoted**):

| Parameter | Default | Meaning |
|---|---|---|
| `EP_ITEM` | `'S'` | Result item (`'S'`/`'U'`/`'TEMP'`…) |
| `EP_COMP` | `'EQV'` | Component (`'EQV'`/`'X'`/`'Y'`/`'Z'`/`'SUM'`; leave `''` for `'TEMP'`) |
| `EP_FILE` | `'path_result'` | Output CSV basename (→ `path_result.csv`) |
| `EP_NDIV` | `100` | Number of path subdivisions (uses `ARG7` if nonzero) |

Output CSV columns: `x,y,z,dist,value` (`dist` = arc length along the path, starting from the path origin; the old 4-column `x,y,z,value` is still parseable by the web page, with `dist` auto-accumulated along the polyline).

---

## `extract_set.mac` — Selected Node/Element Result Table

First `NSEL`/`ESEL` to select, then call:

```apdl
extract_set
```

| Parameter | Default | Meaning |
|---|---|---|
| `ES_ITEM` | `'S'` | Result item |
| `ES_COMP` | `'COMP'` | Component (`'COMP'` all components / `'SUM'` / `'X'`; leave `''` for `'TEMP'`) |
| `ES_FILE` | `'set_result'` | Output basename (→ `set_result.txt`, also saved as `.csv`) |
| `ES_TYPE` | `0` | 0=nodes (`PRNSOL`)  1=elements (`PRETAB`) |

> `'COMP'` lists all components (e.g. all 6 stress components) and is the robust default; some result files
> only accept single-component listing with `'COMP'` (a single `PRNSOL,S,X` may report "third argument not recognized").

---

## `multi_plot.mac` — Batch Contours

Requires `plotfmt` first. Outputs numbered PNGs (ANSYS numbers by run order):

`MPOST000` SEQV · `001` SX · `002` SY · `003` SZ · `004` USUM · `005` UZ · `006` TEMP

> Delete old `MPOST*.png` before re-running (ANSYS continues numbering instead of overwriting). TEMP needs a
> thermal file; items without that result warn, edit the list in the macro as needed.

---

## Web Console `web/apdl_plot_console.html`

Open in a browser and use: left column tunes parameters, center shows a real-time 3D preview, right column exports APDL. Three status lights at the top validate **no occlusion / not full-bleed / centered** in real time. The exported "layout macro" matches `plotfmt.mac`, and the "plot block" is a single `PLNSOL` command. The right column groups commands by category with **semi-transparent color bands**: **result load / stage, output device / graphics, legend / canvas / background, view / layout, section / clipping, data extraction / selection**; each band distinguishes modules only by **background color** (colors match the legend), **with no explanatory text**; the code is one continuous block, so manual select-all or clicking "Copy" yields pure APDL. Section 02 can enable a **custom section plane**: define an arbitrary plane with 3 points (or origin+normal), export `WPLANE`+`/CPLANE,1`, and the center 3D preview crops synchronously.

### Control -> Exported Command Mapping

| UI control | Exported APDL |
|---|---|
| Result stage (last step / first step / specified step-substep) | `SET,LAST` / `SET,ON` / `SET,ON,<step>,<sub>` |
| Result component PLNSOL | `PLNSOL,<item>[,<comp>]`; result items: stress `S`(EQV/X/Y/Z), displacement `U`(SUM/Z), temperature `TEMP`, temperature gradient `TG`(X/Y/Z/SUM), heat flux `TF`(X/Y/Z/SUM), elastic strain `EPEL`(EQV), total strain `EPTO`(EQV) |
| Result file Jobname + rst/rth | `FILE,<job>,<file>` |
| View / vertical axis / margin / focus height | `/VIEW` `/VUP` `/DIST` `/FOCUS` |
| Legend (right / bottom / off) | `/PLOPTS,LEG1..LEG3` |
| Extremum labels, frame, title, coordinate triad | `/PLOPTS,MINM` `/FRAME` `/TITLE` `/TRIAD` |
| Background color (free pick) | `/RGB,INDEX,<R>,<G>,<B>, 0` (auto-picks text color by brightness) |
| Resolution / surface tessellation / hidden lines | `/GFILE` `/EFACET` `/TYPE,1,4` |
| Output format / graphics mode | `/SHOW,PNG\|JPEG\|TIFF\|PSCR,,0` ／ `/GRAPHICS,POWER\|BASIC` |
| Birth & death count (on/off) | In plot block: `ESEL,S,LIVE` + `*GET,NLIVE,..,COUNT` + `ESEL,INVE` + `*GET,NDEAD,..,COUNT` |
| Birth & death live-only (all / live only) | Plot block: `ESEL,S,LIVE` prepended; extract block: `ESEL,R,LIVE` (elements) or `ESEL,S,LIVE`+`NSLE,R` (nodes) |
| Section plane (custom, section 02) | On: `WPCSYS,-1` + `WPLANE,1,…` (3 points or origin+normal) + `/CPLANE,1` + `/TYPE,1,SECT`; off: `/CPLANE,0`. 3D preview crops synchronously |
| Angle labels / auto-zoom / graphics window | `/ANG` `/AUTO` `/PLOPTS,WINS` |
| Output type (plot / data, top toggle of left panel) | Switches export block: contour block or data-extract block; hides unrelated sections per mode |

### Data-Extraction Command Block

Switch to the "Data Extraction" tab in the top right to generate extract commands (path / selection modes):

| Setting | Export |
|---|---|
| Extract mode | Path: `PATH`+`PDEF`+`PAGET`+`*CFWRITE` ／ Selection: `/OUTPUT`+`PRNSOL`/`PRETAB` |
| Result item (data type) + component | `ITEM='S'` + `COMP='EQV'` (TEMP auto-left blank) |
| Output file basename | `*CFOPEN,<name>,csv` ／ `/OUTPUT,<name>,csv` → `<name>.csv` |
| Path start/end + sample count | `PATH,EXTRP,2,10,n` + `PPATH,1,,x1,y1,z1` + `PPATH,2,,x2,y2,z2` |
| Curve X-axis (path length / X / Y / Z) | Only affects preview: curve plotted against the chosen direction (selection SET usually views Z per layer) |
| Nodes/elements + selection method | `NSEL,ESEL,S,LOC,Z,min,max` (or `R,EXT`) |

> The command block is **fully inline** APDL, **independent of macro files or `$APDL_PATH`** — paste directly into
> ANSYS post-processing to run.
> Macros (`extract_path.mac` / `extract_set.mac`) can still be called separately in batch; in ANSYS 2022 R1 the
> `INCLUDE` command is not recognized under `/POST1`, so the console no longer uses it.
> The selection-mode `/OUTPUT` window contains **no `*IF` branches** — otherwise ANSYS echoes the branches into the CSV (tested).

### Output Type: Plot / Data Points + Curve

The **top toggle of the left panel** decides the center preview, the right export block, and which sections show in the panel:

| Option | Center preview | Right export | Left visible sections |
|---|---|---|---|
| **Plot** | 3D contour layout (three-constraint lights) | Plot block / layout macro | 01 model geometry · 02 view/layout · 03 legend/canvas · 04 output result/device · 05 graphics output/advanced |
| **Data** | 1-D curve (value vs path length / X / Y / Z) + data points | Data-extract block | only 04 (result stage + result file + birth & death live-only) · 06 data extraction |

> Switching to "Data" shrinks the panel from 5 sections to 2, about half the height — unrelated sections are
> hidden rather than collapsed, to avoid scrolling a long way for one parameter. Hidden inputs remain in the DOM,
> and the exported commands still read their values.

The curve data source has two levels; the badge in the top right shows which is currently in use:

- **Synthetic field**: when no data is uploaded, sample the **same synthetic field as the 3D preview** along the path; the shape is only illustrative;
- **Measured CSV**: **drag** the APDL-exported `<name>.csv` **into the curve preview area** (highlights on release) or **click the "Drop measured CSV" capsule** at the bottom of the preview to choose the file; the curve becomes measured values.
   The parser only accepts lines with 4+ numeric fields, so ANSYS title lines, banner lines, and header lines are auto-skipped.

> The curve is drawn by this page; **ANSYS 2022 R1 `/POST1` has no usable 1-D curve command** (tested):
> `SCAT` / `PREDIR` report "not a recognized POST1 command"; `PLPATH` is accepted but writes an empty file;
> `PLNSOL` re-plots the **whole model** rather than a path curve. The exported extract block ends with a comment
> and two optional path-contour lines (`/SHOW,PNG,,0` + `PLNSOL`, output auto-named `fileNNN.png`).

### Birth & Death

In additive manufacturing / welding, "born vs not-yet-born" elements are distinguished with `ESEL,S,LIVE` / `ESEL,INVE`; two toggles in section 04:

| Toggle | Effect | Export |
|---|---|---|
| **Birth & death count** | Count live/dead elements in the current `SET` (plot mode only) | `ESEL,S,LIVE` + `*GET,NLIVE,ELEM,0,COUNT` + `ESEL,INVE` + `*GET,NDEAD,ELEM,0,COUNT` + `ESEL,ALL` |
| **Birth & death live-only** | Only plot / only read the "already born" part (both plot and data) | Plot: `ESEL,S,LIVE` prepended to `PLNSOL`; data selection: elements `ESEL,R,LIVE`, nodes `ESEL,S,LIVE` + `NSLE,R` |

Tested (2022 R1, SLM result file, 8224 total elements):

- `*GET,..,ELEM,0,COUNT,LIVE` / `..,COUNT,DEAD` **are invalid** — the `DEAD` label reports
  "Unknown label in field 6", so counting uses `ESEL,S,LIVE`/`ESEL,INVE` + plain `COUNT`.
- Live filtering works: node selection after `NSLE,R` drops from **9895 → 1614** (first step, only the base is born);
  all 338 top-plate nodes are **dead** at the first step, filter to 0, and `PRNSOL` honestly reports "no data".
- Live-only contour (`ESEL,S,LIVE` + `PLNSOL`) at the last step outputs **7200 live / 1024 dead**, the graphic showing only the born part.

### Background Color: Why `/RGB,INDEX` Instead of `/SHOW,...,REV`

ANSYS `/SHOW` does have a `REV` (reverse video, black↔white) option, but the same documentation notes:

> *This option is ignored if a previously specified color map table (`/CMAP` or `/RGB`) is in effect.*

Tested (Mechanical APDL 2022 R1, batch PNG): `/SHOW,PNG,REV` is accepted (the echo shows
`- REVERSE VIDEO`), but the output PNG background is **still pure white (255,255,255)** and the contour colors
do not change — PNG output uses a built-in color table, so `REV` is ignored.

Therefore the console uses `/RGB,INDEX,<R>,<G>,<B>, 0` to set the background index color: it only changes the
background, does not affect contour colors, and auto-switches the text/legend color (indices 13/14/15) by background brightness.

### Tested Range of Output Formats

`/SHOW`'s Fname has no `PDF` keyword: passing `PDF` is treated as a **filename** (producing a graphics file named
`PDF`, neither PDF nor PNG). Real formats tested as usable:

| Option | Command | Tested artifact |
|---|---|---|
| PNG | `/SHOW,PNG,,0` | `*.png` (`89 50 4E 47` signature) |
| JPEG | `/SHOW,JPEG,,0` | `*.jpg` (`FF D8 FF` signature) |
| TIFF | `/SHOW,TIFF,,0` | `*.tif` (`49 49 2A 00` signature) |
| PSCR | `/SHOW,PSCR,,0` | `*.eps` vector (`%!PS-Ado` signature) |

> **Do not give `/SHOW` field 1 a custom filename**: `/SHOW,<name>,PNG,,0` produces a file whose magic is `40 66 66 65`
> (`@ffe`, ANSYS ENI encoding), **not a real PNG** (tested 2022 R1); the `SHOWFILE` parameter is also ignored.
> Only leaving `Fname` blank and letting ANSYS auto-name (`file000.png`, `file001.png`, …) produces a real PNG.
> All `/SHOW` in the console use the `,,0` form; the exported path-contour comment block follows this rule too.

> The result stage is shown as a badge in the lower-left of the preview (e.g. `SET,ON,2,3`), matching the exported
> `SET` command; step/substep inputs appear only when "specified step-substep" is selected.

---

## Web Command Library `web/apdl_cmd_library.html`

A standalone page (same light theme as the web console), open in a browser:

- **Search**: filter by command name / syntax / description / example / note keywords (space-separated, all must match);
- **Category filter**: result load / selection / path / display / view·layout / legend·title·device / workplane·section / variable·IO / general (each category has a fixed band color);
- **Source filter**: all / built-in / custom;
- **47 built-in commands**: post-processing focused (FILE, SET, NSEL, ESEL, PATH, PPATH, PDEF, PLNSOL, PRNSOL, VIEW, /CPLANE, *GET, *CFWRITE, etc.), with tested-notes (e.g. `/CPLANE` valid, `SENE` invalid, `/SHOW,PNG,,0` real PNG);
- **Custom commands**: click "Add custom command", fill name/category/syntax/description/example/note, saved to **localStorage** (key `apdlCmdLib.custom`), merged with built-ins; custom entries can be edited/deleted; built-ins are read-only;
- **Copy**: "Copy syntax / Copy example" in detail view copies with one click (`navigator.clipboard`, falls back to `execCommand`).

> The library is only for lookup and custom maintenance; it does not run APDL. Actual commands are exported by
> the web console and pasted into ANSYS.
