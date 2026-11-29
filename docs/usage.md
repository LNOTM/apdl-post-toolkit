# APDL Post Toolkit —— 宏参数与命令参考

[English](usage.en.md) | 中文

所有宏为纯 APDL，进入 `/POST1` 并加载结果文件后调用。

> **宏加载方式（实测 ANSYS 2022 R1）**：把 `.mac` 文件**复制到当前工作目录**（或在宏目录下运行）
> 即可按名字调用（如 `extract_set`）。实测 `INCLUDE` 命令、`$APDL_PATH`+`$INCLUDE`、
> `/PSEARCH` 在此版本**均不能**从非工作目录加载宏；网页控制台因此改用**完全内联**命令，
> 不依赖宏文件。

---

## `plotfmt.mac` —— 云图布局设置

一次性调用（进入 `/POST1`、`FILE`、`SET,LAST` 之后，第一张图之前）。保证其后每张云图：**不遮挡 / 不满铺 / 居中**。

可选参数（调用前设置，均有默认值）：

| 参数 | 默认 | 含义 |
|---|---|---|
| `PF_DIST` | `1.15` | 边距放大倍数（`/DIST,1,PF_DIST,1`；>1 缩小留白） |
| `PF_UPN` | `1` | 竖直轴：1=Z  2=Y  3=X（`/VUP`） |
| `PF_VX/PF_VY/PF_VZ` | `1 1 1` | 默认等轴视图向量（`/VIEW`） |
| `PF_GFILE` | `1600` | PNG 像素高 |
| `PF_EFACET` | `4` | 曲面细分（16 面/边） |
| `PF_BG` | `0` | 背景：0=白底  1=黑底 |

调用后单图：

```apdl
/TITLE,Residual von Mises stress [MPa]
PLNSOL,S,EQV        ! 或 TEMP / U,SUM / S,X / S,Z / U,Z / TG,Z / TF,Z / EPEL,EQV ...
```

换视角/切面/放大时，在 `PLNSOL` 前重设 `VIEW/VUP/FOCUS/AUTO/DIST`（见文件内注释模板）。

---

## `extract_path.mac` —— 沿路径提取 -> CSV

```apdl
extract_path, x1,y1,z1, x2,y2,z2, npts
```

可选参数（调用前设置，**字符串必须加单引号**）：

| 参数 | 默认 | 含义 |
|---|---|---|
| `EP_ITEM` | `'S'` | 结果项（`'S'`/`'U'`/`'TEMP'`…） |
| `EP_COMP` | `'EQV'` | 分量（`'EQV'`/`'X'`/`'Y'`/`'Z'`/`'SUM'`；`'TEMP'` 留空 `''`） |
| `EP_FILE` | `'path_result'` | 输出 CSV 基名（→ `path_result.csv`） |
| `EP_NDIV` | `100` | 路径子分段数（`ARG7` 非零时用 `ARG7`） |

输出 CSV 列：`x,y,z,dist,value`（`dist` = 沿路径的弧长，起于路径起点；旧的 4 列 `x,y,z,value` 仍可被网页解析，`dist` 自动按折线累加）。

---

## `extract_set.mac` —— 选中节点/单元结果表

先 `NSEL`/`ESEL` 选择，再调用：

```apdl
extract_set
```

| 参数 | 默认 | 含义 |
|---|---|---|
| `ES_ITEM` | `'S'` | 结果项 |
| `ES_COMP` | `'COMP'` | 分量（`'COMP'` 全部分量 / `'SUM'` / `'X'`；`'TEMP'` 留空 `''`） |
| `ES_FILE` | `'set_result'` | 输出基名（→ `set_result.txt`，另存 `.csv`） |
| `ES_TYPE` | `0` | 0=节点（`PRNSOL`）  1=单元（`PRETAB`） |

> `'COMP'` 列出全部分量（如 6 个应力分量），是稳健默认；部分结果文件只接受 `'COMP'` 的单分量列出（单个 `PRNSOL,S,X` 可能报 "third argument not recognized"）。

---

## `multi_plot.mac` —— 批量云图

需先 `plotfmt`。输出编号 PNG（ANSYS 按运行顺序编号）：

`MPOST000` SEQV · `001` SX · `002` SY · `003` SZ · `004` USUM · `005` UZ · `006` TEMP

> 重跑前删除旧 `MPOST*.png`（ANSYS 不覆盖顺延编号）。TEMP 需热学文件；无该结果的项会告警，按需编辑宏内列表。

---

## 网页控制台 `web/apdl_plot_console.html`

浏览器打开即用；左栏调参、中间实时 3D 预览、右栏导出 APDL。顶部三个状态灯实时校验**不遮挡 / 不满铺 / 居中**。导出的"布局宏"与 `plotfmt.mac` 一致，"绘图块"为单张 `PLNSOL` 命令。右栏命令按类别衬**半透明色带**：**结果加载 / 阶段、输出设备 / 图形、图例 / 画布 / 背景、视图 / 布局、切面 / 裁剪、数据提取 / 选择**；每条色带仅用**背景色**区分模块（颜色对应见图例），**不带任何说明文字**；代码连续不断块，因此手动全选或点"复制"都是纯 APDL 命令。02 节可开启**自定义切面**：给 3 个点（或 原点+法向）定义任意平面，导出 `WPLANE`+`/CPLANE,1`，中央 3D 预览同步裁剪。

### 控件 → 导出命令 对应关系

| 界面控件 | 导出 APDL |
|---|---|
| 结果阶段（最后一步 / 第一步 / 指定步-子步） | `SET,LAST` / `SET,ON` / `SET,ON,<step>,<sub>` |
| 结果分量 PLNSOL | `PLNSOL,<item>[,<comp>]`；结果项可选：应力 `S`(EQV/X/Y/Z)、位移 `U`(SUM/Z)、温度 `TEMP`、温度梯度 `TG`(X/Y/Z/SUM)、热流密度 `TF`(X/Y/Z/SUM)、弹性应变 `EPEL`(EQV)、总应变 `EPTO`(EQV) |
| 结果文件 Jobname + rst/rth | `FILE,<job>,<file>` |
| 视角 / 竖直轴 / 边距 / 聚焦高度 | `/VIEW` `/VUP` `/DIST` `/FOCUS` |
| 图例（右置 / 底部 / 关闭） | `/PLOPTS,LEG1..LEG3` |
| 极值标注、图框、标题、坐标三轴 | `/PLOPTS,MINM` `/FRAME` `/TITLE` `/TRIAD` |
| 背板颜色（自由选色） | `/RGB,INDEX,<R>,<G>,<B>, 0`（按明暗自动配文字色） |
| 分辨率 / 曲面细分 / 消隐线 | `/GFILE` `/EFACET` `/TYPE,1,4` |
| 输出格式 / 图形模式 | `/SHOW,PNG\|JPEG\|TIFF\|PSCR,,0` ／ `/GRAPHICS,POWER\|BASIC` |
| 生死单元 计数（开/关） | 绘图块里 `ESEL,S,LIVE` + `*GET,NLIVE,..,COUNT` + `ESEL,INVE` + `*GET,NDEAD,..,COUNT` |
| 生死单元 仅活单元（全部/只取活） | 绘图块：`ESEL,S,LIVE` 前置；提取块：`ESEL,R,LIVE`（单元）或 `ESEL,S,LIVE`+`NSLE,R`（节点） |
| 切面（自定义平面，02 节） | 开：`WPCSYS,-1` + `WPLANE,1,…`（3 点或 原点+法向）+ `/CPLANE,1` + `/TYPE,1,SECT`；关：`/CPLANE,0`。3D 预览同步裁剪 |
| 角度标注 / 自动缩放 / 图形窗口 | `/ANG` `/AUTO` `/PLOPTS,WINS` |
| 输出类型（出图 / 数据，左侧面板顶部开关） | 切换导出块：云图块 或 数据提取块；并按模式隐藏无关分区 |

### 数据提取命令块

右上角切到"数据提取"标签，生成提取命令（路径 / 选集两种模式）：

| 设置 | 导出 |
|---|---|
| 提取模式 | 路径：`PATH`+`PDEF`+`PAGET`+`*CFWRITE` ／ 选集：`/OUTPUT`+`PRNSOL`/`PRETAB` |
| 结果项（数据类型）+ 分量 | `ITEM='S'` + `COMP='EQV'`（TEMP 自动留空） |
| 输出文件基名 | `*CFOPEN,<名>,csv` ／ `/OUTPUT,<名>,csv` → `<名>.csv` |
| 路径起点/终点 + 采样点数 | `PATH,EXTRP,2,10,n` + `PPATH,1,,x1,y1,z1` + `PPATH,2,,x2,y2,z2` |
| 曲线横轴（路径长度 / X / Y / Z） | 仅影响预览：曲线按所选方向取值（选集 SET 常按 Z 看每层） |
| 节点/单元 + 选择方式 | `NSEL,ESEL,S,LOC,Z,min,max`（或 `R,EXT`） |

> 命令块为**完全内联**的 APDL，**不依赖宏文件或 `$APDL_PATH`**——直接粘贴进 ANSYS 后处理即可运行。
> 宏（`extract_path.mac` / `extract_set.mac`）仍可在批处理中单独调用；ANSYS 2022 R1 的 `INCLUDE`
> 命令在 `/POST1` 下不被识别，故控制台不再使用它。
> 选集输出的 `/OUTPUT` 窗口内不含任何 `*IF` 分支——否则 ANSYS 会把分支回显写进 CSV（实测确认）。

### 输出类型：出图 / 数据点 + 曲线

**左侧面板顶部**的开关决定中央预览、右栏导出块，以及面板里显示哪些分区：

| 选项 | 中央预览 | 右栏导出 | 左侧可见分区 |
|---|---|---|---|
| **出图** | 3D 云图布局（三约束灯） | 绘图块 / 布局宏 | 01 模型几何 · 02 视图/布局 · 03 图例/画布 · 04 输出结果/设备 · 05 图形输出/高级 |
| **数据** | 1-D 曲线（值 vs 路径长度 / X / Y / Z）+ 数据点 | 数据提取块 | 仅 04（结果阶段 + 结果文件 + 生死单元仅活单元）· 06 数据提取 |

> 切到「数据」时面板从 5 节缩到 2 节、高度约减一半——无关分区直接隐藏而不是折叠，
> 避免为了找一个参数上下滚很久。被隐藏的输入框仍在 DOM 里，导出命令读取的仍是它们的值。

曲线的数据来源有两档，右上角徽章会标明当前用的是哪一档：

- **示意场**：未上传数据时，用与 3D 预览**同一套假想场**沿路径采样，形状只是示意；
- **实测 CSV**：把 APDL 导出的 `<名>.csv` **拖到曲线预览区**（松开时高亮提示）或**点击预览区底部的「拖入实测 CSV」胶囊**选择文件，曲线换成实测值。
  解析器只接受含 4 个以上数字字段的行，因此 ANSYS 标题行、横幅行、表头行都会被自动跳过。

> 曲线由本页面绘制，**ANSYS 2022 R1 的 `/POST1` 没有可用的 1-D 曲线命令**（实测）：
> `SCAT` / `PREDIR` 报 "not a recognized POST1 command"；`PLPATH` 被接受但写出空文件；
> `PLNSOL` 重画的是**整个模型**而非路径曲线。导出的提取块末尾附有注释说明与可选的
> 路径云图两行命令（`/SHOW,PNG,,0` + `PLNSOL`，输出自动命名 `fileNNN.png`）。

### 生死单元（出生-死亡）

增材/焊接里「已出生 vs 未出生」单元用 `ESEL,S,LIVE` / `ESEL,INVE` 区分，04 节里两个开关：

| 开关 | 作用 | 导出 |
|---|---|---|
| **生死单元 计数** | 在当前 `SET` 统计活/死单元数（仅出图模式） | `ESEL,S,LIVE` + `*GET,NLIVE,ELEM,0,COUNT` + `ESEL,INVE` + `*GET,NDEAD,ELEM,0,COUNT` + `ESEL,ALL` |
| **生死单元 仅活单元** | 只画 / 只取「已出生」部分（出图 + 数据都生效） | 出图：`ESEL,S,LIVE` 前置到 `PLNSOL`；数据选集：单元 `ESEL,R,LIVE`，节点 `ESEL,S,LIVE` + `NSLE,R` |

实测（2022 R1，SLM 结果文件，总 8224 单元）说明：

- `*GET,..,ELEM,0,COUNT,LIVE` / `..,COUNT,DEAD` **不合法**——`DEAD` 标签会报
  "Unknown label in field 6"，所以计数用 `ESEL,S,LIVE`/`ESEL,INVE` + 普通 `COUNT` 实现。
- 活单元筛选生效：节点选集经 `NSLE,R` 后从 **9895 → 1614**（第一步，仅基座已出生）；
  顶板 338 个节点在第一步**全部是死单元**，筛选后为 0，`PRNSOL` 如实报 "no data"。
- 仅活单元云图（`ESEL,S,LIVE` + `PLNSOL`）在末步输出 **7200 活 / 1024 死**，图形只剩已出生部分。

### 背景色：为何用 `/RGB,INDEX` 而不是 `/SHOW,...,REV`

ANSYS 的 `/SHOW` 确实有 `REV`（反色，黑↔白）选项，但同一文档注明：

> *This option is ignored if a previously specified color map table (`/CMAP` or `/RGB`) is in effect.*

实测（Mechanical APDL 2022 R1，批处理 PNG）：`/SHOW,PNG,REV` 会被接受（命令回显出现
`- REVERSE VIDEO`），但输出 PNG 的背景**仍是纯白 (255,255,255)**，云图颜色也完全不变——
PNG 输出自带内置色彩表，导致 `REV` 被忽略。

因此控制台用 `/RGB,INDEX,<R>,<G>,<B>, 0` 设置背景索引色：只改背景、不影响云图配色，
并按背景明暗自动切换文字/图例色（索引 13/14/15）。

### 输出格式的实测范围

`/SHOW` 的 Fname 无 `PDF` 关键字：传 `PDF` 会被当成**文件名**（生成名为 `PDF` 的图形文件，
既非 PDF 也非 PNG）。实测可用的真实格式：

| 选项 | 命令 | 实测产物 |
|---|---|---|
| PNG | `/SHOW,PNG,,0` | `*.png`（`89 50 4E 47` 签名） |
| JPEG | `/SHOW,JPEG,,0` | `*.jpg`（`FF D8 FF` 签名） |
| TIFF | `/SHOW,TIFF,,0` | `*.tif`（`49 49 2A 00` 签名） |
| PSCR | `/SHOW,PSCR,,0` | `*.eps` 矢量（`%!PS-Ado` 签名） |

> **不要给 `/SHOW` 第 1 字段自定义文件名**：`/SHOW,<名>,PNG,,0` 产出的文件 magic 是 `40 66 66 65`
> （`@ffe`，ANSYS ENI 编码），**不是真 PNG**（实测 2022 R1）；`SHOWFILE` 参数也被忽略。
> 只有 `Fname` 留空、让 ANSYS 自动命名（`file000.png`, `file001.png`, …）才产出真 PNG。
> 控制台所有 `/SHOW` 均用 `,,0` 写法，导出的路径云图注释块也遵循此规则。

> 结果阶段在预览区左下角以徽标显示（如 `SET,ON,2,3`），与导出的 `SET` 命令一致；选"指定步-子步"时才显示步/子步输入框。

---

## 网页命令库 `web/apdl_cmd_library.html`

独立页面（与网页控制台同款浅色主题），浏览器打开即用：

- **检索**：顶部输入框按命令名 / 语法 / 说明 / 示例 / 备注关键字过滤（多关键字空格分隔，全部命中才显示）；
- **类别筛选**：结果加载 / 选择 / 路径 / 显示 / 视图·布局 / 图例·标题·设备 / 工作平面·切面 / 变量·IO / 通用（每个类别有固定色带颜色）；
- **来源筛选**：全部 / 内建 / 自定义；
- **内建 47 条**：以后处理为主（FILE、SET、NSEL、ESEL、PATH、PPATH、PDEF、PLNSOL、PRNSOL、VIEW、/CPLANE、*GET、*CFWRITE 等），含实测结论备注（如 `/CPLANE` 有效、`SENE` 无效、`/SHOW,PNG,,0` 真 PNG）；
- **自定义命令**：点「添加自定义命令」填写命令名/类别/语法/说明/示例/备注，保存到 **localStorage**（键 `apdlCmdLib.custom`），与内建合并展示；自定义条目可编辑/删除；内建条目只读；
- **复制**：详情页「复制语法 / 复制示例」一键复制（`navigator.clipboard`，失败降级 `execCommand`）。

> 命令库仅做查阅与自定义维护，不执行 APDL；实际命令由网页控制台导出后粘贴进 ANSYS 运行。
