# APDL Post Toolkit

[English](README.en.md) | 中文

通用 **ANSYS Mechanical APDL 后处理工具包**：从求解结果文件（`.rst` / `.rth`）中**提取数据**、**保存数据表格**、**批量输出多种云图**，并用一个**交互式网页控制台**可视化调整云图细节（视图/布局/图例/背景/标题）后一键导出 APDL 命令。

与具体仿真（如 SLM/LPBF 工艺）无关，直接复用；所有宏均为纯 APDL，无第三方依赖。

---

## 功能一览

| 能力 | 入口 | 说明 |
|---|---|---|
| **数据提取** | `macros/extract_path.mac` | 沿任意直线路径提取标量结果（PATH/PPATH/PDEF） |
| **数据提取** | `macros/extract_set.mac` | 提取当前选中节点/单元的完整结果表（PRNSOL/PRETAB） |
| **数据表格保存** | 上述两个宏 | 输出 CSV / 文本表（`*CFOPEN`/`*VWRITE`、`/OUTPUT`） |
| **多种云图输出** | `macros/multi_plot.mac` | 一次批量输出 SEQV/SX/SY/SZ/USUM/UZ/TEMP 共 7 张 PNG |
| **云图细节设置** | `macros/plotfmt.mac` | 布局宏：**不遮挡**（图例右置不压模型）、**不满铺**（留白边距）、**居中**（质心对中） |
| **云图细节设置** | `web/apdl_plot_console.html` | 网页配置台：实时 3D 预览 + 三约束自动校验 + 结果阶段/分量/背板选色/输出格式等全套参数，实时导出 APDL 命令；命令面板按类别衬**半透明色带**区分模块（颜色对应见图例），无内嵌说明文字，复制/下载得到纯 APDL；支持**自定义切面**（3 点或原点+法向定义任意平面，`WPLANE`+`/CPLANE`，3D 预览同步裁剪）；结果项覆盖应力/位移/温度/温度梯度/热流密度/应变 |
| **数据提取（网页）** | `web/apdl_plot_console.html` | 左侧面板顶部开关：**出图**（云图）／ **数据点 + 曲线**（1-D 曲线预览），并按模式隐藏无关分区。提取块为路径 PATH / 选集 SET 两种模式，选数据类型+分量，导出**完全内联**的提取命令（不依赖宏文件）；可上传导出的 CSV 让曲线换成实测值 |
| **生死单元** | `web/apdl_plot_console.html` | 04 节两个开关：**计数**（`ESEL,S,LIVE`+`*GET` 统计活/死单元，仅出图）与 **仅活单元**（出图前置 `ESEL,S,LIVE`，数据选集 `ESEL,R,LIVE` / `NSLE,R`，只画/只取已出生部分） |
| **命令检索库** | `web/apdl_cmd_library.html` | 检索/筛选 APDL 命令（后处理为主，内建 47 条）；可**自定义增删改**命令条目（localStorage 持久化）；点击条目看语法/参数/示例，一键复制 |

三条云图布局硬性约束（由 `plotfmt.mac` 与网页控制台保证）：

1. **不能遮挡** —— `/PLOPTS,INFO,3` + `/PLOPTS,WINS,ON` 把图例列放到模型窗口右侧之外，永不覆盖模型；
2. **不能满铺到图片** —— `/AUTO,1` 后接 `/DIST,1,PF_DIST,1`（默认 1.15）缩小 15%，四周留白；
3. **模型处于中心区域** —— `/FOCUS,1,AUTO` 锁定模型质心，窗口关于模型对称。

---

## 目录结构

```
APDL_post_toolkit/
  macros/
    plotfmt.mac        云图布局设置（不遮挡/不满铺/居中）——每张图前调用一次
    extract_path.mac   沿路径提取结果 -> CSV
    extract_set.mac    选中节点/单元结果表 -> 文本/CSV
    multi_plot.mac     批量输出 7 种常用云图 PNG
  web/
    apdl_plot_console.html   交互式网页配置台（实时预览 + 导出 APDL）
    apdl_cmd_library.html    命令检索库（内建后处理命令 + 自定义增删改）
  examples/
    demo_plot.inp      云图输出示例（plotfmt + PLNSOL + multi_plot）
    demo_extract.inp   数据提取示例（extract_path + extract_set）
  docs/
    usage.md           宏参数与命令参考（中文）
    usage.en.md        宏参数与命令参考（English）
  LICENSE              MIT
  README.md            （中文）
  README.en.md         （English）
```

---

## 快速开始

### 1) 网页配置台（推荐入口，可交互调参）

用浏览器打开 `web/apdl_plot_console.html`：

1. 填模型几何（基座 / 部件尺寸，缺省为某 3×3×3 mm 算例，可改）；
2. 调视角、边距 `PF_DIST`、图例、背景、标题、结果分量（`S,EQV`/`S,X`/`U,SUM`/`TEMP`…）；
3. 右侧实时生成 APDL 命令，三个状态灯自动校验 **不遮挡 / 不满铺 / 居中**；
4. 点 **复制** 或 **下载 .mac** 得到命令块，粘贴进 ANSYS 后处理。

### 2) 纯宏方式（批处理）

```apdl
/POST1
FILE,myjob,rst            ! 结构结果；热学用 ,rth
SET,LAST
plotfmt                   ! 布局设置（默认等轴、15% 边距、白底）
/TITLE,Residual von Mises stress [MPa]
PLNSOL,S,EQV
```

批量输出 7 张常用云图：

```apdl
/POST1
FILE,myjob,rst
SET,LAST
plotfmt
multi_plot
```

---

## 复现环境

- ANSYS Mechanical APDL（任一较新版本；宏使用命令均为长期稳定命令）
- 可选：浏览器（Chrome/Edge/Firefox）打开网页控制台；Three.js 与字体经 CDN 加载（需联网）

---

## 许可

[MIT](LICENSE)。可自由使用、修改、再分发（保留版权声明）。
