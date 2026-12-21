# PCB ANSYS Material & Stack-up Generator
# PCB 材料 ANSYS 热-力耦合参数与多叠层等效生成器

[中文说明](#中文说明) | [English Documentation](#english-documentation) [![Online Demo](https://shields.io)](https://<lvwan-w>.github.io/pcb-ansys-material-generator/)


---

<a id="中文说明"></a>
## 中文说明

### 1. 项目简介
**PCB ANSYS Material & Stack-up Generator** 是一款零依赖、纯前端的单文件离线网页工具（`index.html`），专为电子封装与硬件结构/热仿真工程师设计。

在实际工程中，PCB 板材规格书（Datasheet / TDS）通常仅提供 T<sub>g</sub>、面内热膨胀系数（CTE<sub>xy</sub>）以及常温弯曲模量或弯曲强度，缺少仿真所需的全温度段正交各向异性弹性常数、Z 向 CTE 跳变及温变热物性。本工具可基于有限的 TDS 数据自动推算完整材料库，内置温变曲线可视化与多叠层（Stack-up）等效计算器，并支持一键导出 **ANSYS Engineering Data** 可用的 `.xml` 与 `.csv` 文件。

### 2. 核心功能
* **智能参数补全**：支持由 X/Y 双向（经向/纬向）弯曲模量或弯曲强度反推常温正交各向异性刚度，自动补全缺失方向的 CTE、导热系数与比热容。
* **以 T<sub>g</sub> 为锚点的温变建模**：自动生成 -40°C ~ 260°C 关键温度节点数据，在 T<sub>g</sub> ± 10°C 区间平滑过渡，内置 ANSYS 刚度矩阵正定性校验，防止高温段求解器奇异报错。
* **原生 SVG 交互式曲线**：实时绘制弹性模量 E(T)、热膨胀系数 CTE(T)、导热系数 K(T) 与比热容 C<sub>p</sub>(T) 随温度变化曲线，并标注 T<sub>g</sub> 参考线。
* **多叠层整板等效（CLT）**：基于经典层合板理论，按各层厚度与铺铜率计算整板等效面内模量、等效弯曲模量、等效 CTE 与导热系数。
* **多格式一键导出**：支持制表符复制（直接 `Ctrl+V` 粘贴进 ANSYS/Excel）、下载 `.csv` 表格及导出 MatML `.xml` 文件。

### 3. 物理推算与等效公式说明

#### 3.1 常温纯介质正交各向异性刚度
* **面内弹性模量（E<sub>x</sub>, E<sub>y</sub>）**：优先取 TDS 弯曲模量；若仅提供弯曲强度 σ<sub>flex</sub>，按环氧玻纤经验比估算：
  > E<sub>x,y</sub> ≈ 50 × σ<sub>flex</sub>

* **面外与剪切模量**：取面内几何平均模量 E<sub>xy</sub> = √(E<sub>x</sub> · E<sub>y</sub>)，按细观力学经验比例推算：
  > E<sub>z</sub> = 0.42 · E<sub>xy</sub> &nbsp;&nbsp;|&nbsp;&nbsp; G<sub>xy</sub> = 0.38 · E<sub>xy</sub> &nbsp;&nbsp;|&nbsp;&nbsp; G<sub>xz</sub> = G<sub>yz</sub> = 0.36 · E<sub>z</sub>

#### 3.2 热膨胀系数（CTE）与热物性补全
* **Z 向 CTE 推算**：当 TDS 缺失 Z 向数据时，基于玻璃化转变前后的体积膨胀守恒规律估算：
  > CTE<sub>z</sub>(&lt; T<sub>g</sub>) ≈ 4.1 × (CTE<sub>x</sub> + CTE<sub>y</sub>) / 2
  > 
  > CTE<sub>z</sub>(&gt; T<sub>g</sub>) ≈ 5.0 × CTE<sub>z</sub>(&lt; T<sub>g</sub>)

* **面内导热系数**：若仅提供面外导热 K<sub>z</sub>，考虑玻纤布连续纤维的轴向导热增强，取：
  > K<sub>x</sub> = K<sub>y</sub> ≈ 2.6 · K<sub>z</sub>

#### 3.3 单层铺铜等效与多叠层层合板等效（CLT）
对于含铜体积分数为 V<sub>Cu</sub> 的单层，面内刚度与面内导热采用并联模型（Voigt），面外刚度与面外导热采用串联模型（Reuss）：
> E<sub>x,layer</sub> = V<sub>Cu</sub> · E<sub>Cu</sub> + (1 - V<sub>Cu</sub>) · E<sub>x,d</sub>
> 
> E<sub>z,layer</sub> = [ V<sub>Cu</sub> / E<sub>Cu</sub> + (1 - V<sub>Cu</sub>) / E<sub>z,d</sub> ]<sup>-1</sup>

对于总厚度为 H = ∑ h<sub>k</sub> 的多叠层板，整板等效面内模量与等效弯曲模量分别为：
> E<sub>x,eq</sub> = (1 / H) · ∑<sub>k=1..n</sub> (E<sub>x,k</sub> · h<sub>k</sub>)
> 
> E<sub>flex,x</sub> = (12 / H<sup>3</sup>) · ∑<sub>k=1..n</sub> [ E<sub>x,k</sub> · (z<sub>k</sub><sup>3</sup> - z<sub>k-1</sub><sup>3</sup>) / 3 ]

### 4. 内置板材预设清单

| 预设型号 | 树脂体系/类型 | T<sub>g</sub> (°C) | 弯曲模量 E<sub>x</sub> / E<sub>y</sub> (GPa) | 面内 CTE<sub>x/y</sub> (ppm/°C) | Z向 CTE &lt;T<sub>g</sub> / &gt;T<sub>g</sub> (ppm/°C) | 面外导热 K<sub>z</sub> (W/m·K) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Shengyi S1000-2M** | 高 T<sub>g</sub> 无铅 FR-4 | 180 | 25.0 / 22.5 | 13.5 / 15.0 | 48 / 235 | 0.35 |
| **ITEQ IT-180A** | 高速无铅 FR-4 | 175 | 24.5 / 22.0 | 13.0 / 14.5 | 45 / 230 | 0.36 |
| **Isola FR408HR** | 低损耗中高速板材 | 190 | 24.0 / 21.5 | 13.0 / 14.0 | 46 / 220 | 0.40 |
| **Rogers RO4350B** | 高频碳氢陶瓷基板 | 280 | 16.5 / 15.5 | 10.0 / 12.0 | 32 / 45 | 0.69 |
| **Standard FR-4** | 常规消费电子 FR-4 | 135 | 21.0 / 19.0 | 15.0 / 17.0 | 60 / 280 | 0.28 |

### 5. ANSYS Engineering Data 导入步骤
* **方法一：导入 MatML XML（推荐）**
  1. 在工具页面点击 **下载 ANSYS MatML XML**，获得 `*_ANSYS_Import.xml`。
  2. 打开 ANSYS Workbench，双击进入 **Engineering Data**。
  3. 点击顶部菜单栏 `File` -> `Import Engineering Data`，选择下载的 `.xml` 文件即可自动载入随温度变化的 `Orthotropic Elasticity`、`Orthotropic CTE`、`Orthotropic Thermal Conductivity` 与 `Specific Heat`。
* **方法二：表格直接复制粘贴**
  1. 点击 **复制表格**，将生成的制表符数据复制到剪贴板（或打开导出的 `.csv` 文件）。
  2. 在 ANSYS Engineering Data 中新建材料并拖入 `Orthotropic Elasticity` 等属性，选中对应列后按 `Ctrl + V` 粘贴即可。

---

<a id="english-documentation"></a>
## English Documentation

### 1. Overview
**PCB ANSYS Material & Stack-up Generator** is a zero-dependency, single-file offline web tool (`index.html`) built for electronics packaging, thermal, and structural FEA engineers.

Standard PCB laminate datasheets (TDS) typically only specify T<sub>g</sub>, in-plane CTE (CTE<sub>xy</sub>), and room-temperature flexural modulus or strength—omitting temperature-dependent orthotropic elastic constants, out-of-plane CTE jumps above T<sub>g</sub>, and temperature-varying thermal properties. This tool reconstructs full temperature-dependent orthotropic material cards from sparse datasheet values, renders interactive SVG property curves, calculates homogenized multi-layer stack-up properties, and exports ready-to-use `.xml` and `.csv` files for **ANSYS Engineering Data**.

### 2. Key Features
* **Smart Property Reconstruction**: Derives room-temperature 3D orthotropic stiffness from bi-directional (Warp/Fill) flexural modulus or flexural strength, and automatically estimates missing out-of-plane CTE, thermal conductivity, and specific heat.
* **T<sub>g</sub>-Anchored Temperature Scaling**: Generates multi-temperature data points from -40°C to 260°C with smooth transitions across T<sub>g</sub> ± 10°C, including automatic positive-definiteness checks on the orthotropic elasticity matrix to prevent ANSYS solver errors.
* **Native SVG Property Curves**: Real-time interactive plots for Young's Modulus E(T), CTE(T), Thermal Conductivity K(T), and Specific Heat C<sub>p</sub>(T) with T<sub>g</sub> reference markers.
* **Multi-Layer Stack-up Homogenization (CLT)**: Computes effective in-plane modulus, equivalent flexural modulus, directional CTEs, and thermal conductivities based on Classical Laminate Theory.
* **One-Click ANSYS Export**: Copy TSV directly to clipboard for pasting into ANSYS/Excel, download `.csv` tables, or export MatML `.xml` libraries.

### 3. Physical Estimation & Homogenization Formulas

#### 3.1 Room-Temperature Orthotropic Stiffness (Pure Dielectric)
* **In-Plane Moduli (E<sub>x</sub>, E<sub>y</sub>)**: Taken directly from flexural modulus when available; if only flexural strength σ<sub>flex</sub> is provided, estimated via:
  > E<sub>x,y</sub> ≈ 50 × σ<sub>flex</sub>

* **Out-of-Plane & Shear Moduli**: Using geometric mean E<sub>xy</sub> = √(E<sub>x</sub> · E<sub>y</sub>):
  > E<sub>z</sub> = 0.42 · E<sub>xy</sub> &nbsp;&nbsp;|&nbsp;&nbsp; G<sub>xy</sub> = 0.38 · E<sub>xy</sub> &nbsp;&nbsp;|&nbsp;&nbsp; G<sub>xz</sub> = G<sub>yz</sub> = 0.36 · E<sub>z</sub>

#### 3.2 Out-of-Plane CTE & Thermal Properties
* **Z-Axis CTE**: Estimated from volumetric thermal expansion conservation below and above T<sub>g</sub>:
  > CTE<sub>z</sub>(&lt; T<sub>g</sub>) ≈ 4.1 × (CTE<sub>x</sub> + CTE<sub>y</sub>) / 2
  > 
  > CTE<sub>z</sub>(&gt; T<sub>g</sub>) ≈ 5.0 × CTE<sub>z</sub>(&lt; T<sub>g</sub>)

* **In-Plane Thermal Conductivity**: When only through-plane K<sub>z</sub> is specified, continuous glass-fiber weave conduction is estimated via:
  > K<sub>x</sub> = K<sub>y</sub> ≈ 2.6 · K<sub>z</sub>

#### 3.3 Copper Rule of Mixtures & Stack-up CLT Homogenization
For a layer with copper volume fraction V<sub>Cu</sub>, Voigt (parallel) and Reuss (series) mixing rules are applied:
> E<sub>x,layer</sub> = V<sub>Cu</sub> · E<sub>Cu</sub> + (1 - V<sub>Cu</sub>) · E<sub>x,d</sub>
> 
> E<sub>z,layer</sub> = [ V<sub>Cu</sub> / E<sub>Cu</sub> + (1 - V<sub>Cu</sub>) / E<sub>z,d</sub> ]<sup>-1</sup>

For a multi-layer stack-up of total thickness H = ∑ h<sub>k</sub>, effective in-plane and flexural moduli are computed as:
> E<sub>x,eq</sub> = (1 / H) · ∑<sub>k=1..n</sub> (E<sub>x,k</sub> · h<sub>k</sub>)
> 
> E<sub>flex,x</sub> = (12 / H<sup>3</sup>) · ∑<sub>k=1..n</sub> [ E<sub>x,k</sub> · (z<sub>k</sub><sup>3</sup> - z<sub>k-1</sub><sup>3</sup>) / 3 ]

### 4. Built-in Material Presets

| Preset Name | Resin / Laminate Type | T<sub>g</sub> (°C) | Flexural E<sub>x</sub> / E<sub>y</sub> (GPa) | In-Plane CTE<sub>x/y</sub> (ppm/°C) | Z-Axis CTE &lt;T<sub>g</sub> / &gt;T<sub>g</sub> (ppm/°C) | Through-Plane K<sub>z</sub> (W/m·K) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Shengyi S1000-2M** | High-T<sub>g</sub> Lead-Free FR-4 | 180 | 25.0 / 22.5 | 13.5 / 15.0 | 48 / 235 | 0.35 |
| **ITEQ IT-180A** | High-Speed Lead-Free FR-4 | 175 | 24.5 / 22.0 | 13.0 / 14.5 | 45 / 230 | 0.36 |
| **Isola FR408HR** | Low-Loss High-Speed Laminate | 190 | 24.0 / 21.5 | 13.0 / 14.0 | 46 / 220 | 0.40 |
| **Rogers RO4350B** | Hydrocarbon Ceramic High-Freq | 280 | 16.5 / 15.5 | 10.0 / 12.0 | 32 / 45 | 0.69 |
| **Standard FR-4** | General Consumer FR-4 | 135 | 21.0 / 19.0 | 15.0 / 17.0 | 60 / 280 | 0.28 |

### 5. Importing into ANSYS Engineering Data
* **Option 1: Import MatML XML (Recommended)**
  1. Click **Download ANSYS MatML XML** in the web tool to save `*_ANSYS_Import.xml`.
  2. Open **ANSYS Workbench** and double-click **Engineering Data**.
  3. Navigate to `File` -> `Import Engineering Data` and select the `.xml` file to load temperature-dependent `Orthotropic Elasticity`, `Orthotropic CTE`, `Orthotropic Thermal Conductivity`, and `Specific Heat`.
* **Option 2: Direct Copy & Paste**
  1. Click **Copy Table** to copy tab-separated values to your clipboard (or open the exported `.csv` file).
  2. Create a new material in ANSYS Engineering Data, add the target orthotropic properties, and paste (`Ctrl + V`) directly into the property table.
