# 🚚 Truck Load Simulator

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Dependencies](https://img.shields.io/badge/Dependencies-None-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Web%20Browser-blue)
![Visualization](https://img.shields.io/badge/Visualization-2D%20Canvas-orange)

## 📖 Overview | 项目简介

Truck Load Simulator is a lightweight, browser-based cargo loading simulation tool designed for logistics, transportation, warehouse operations, and fleet capacity planning.

The simulator evaluates whether a given shipment can fit into a single 26ft box truck or 53ft trailer based on cargo dimensions, quantity, and weight. It automatically calculates cargo placement and generates a visual 2D loading layout.

本项目是一款轻量化货车装载模拟工具，适用于物流运输、仓库运营、车辆调度及运力规划。通过输入货物尺寸、重量和数量，自动模拟货物摆放方式，判断单辆货车是否能够完成装载，并生成二维可视化装载示意图。

## ✨ Key Features | 核心功能

- **Multiple Truck Types** — Supports 26ft box trucks and 53ft trailers.
- **Mixed Cargo Sizes** — Supports multiple cargo dimensions, weights, and quantities.
- **Automatic Rotation** — Evaluates both horizontal cargo orientations.
- **Intelligent Grid Packing** — Uses a grid-based placement algorithm to improve floor space utilization.
- **Standard Pallet Optimization** — Dedicated loading logic for standard 48 × 40-inch pallets in 26ft trucks.
- **Weight Limit Control** — Checks cargo weight against configured payload limits.
- **2D Visualization** — Displays cargo positions and orientations using HTML5 Canvas.
- **Loading Feasibility Check** — Determines whether all cargo can fit into one vehicle.
- **Remaining Cargo Calculation** — Identifies the number of unloaded cargo units.
- **Client-Side Processing** — All calculations are performed locally in the browser.
- **Zero Dependencies** — No installation, backend server, or external libraries required.

## 🚛 Supported Truck Specifications | 支持车型

| Specification | 26ft Box Truck | 53ft Trailer |
|---|---:|---:|
| Interior Length | 312 in | 629 in |
| Interior Width | 96 in | 99 in |
| Configured Payload Limit | 10,000 lbs | 45,000 lbs |
| Loading Method | Standard Pallet / Grid | Grid |
| Visualization | 2D | 2D |

These dimensions and payload limits are predefined simulation parameters. Actual vehicle specifications may vary.

以上为系统预设模拟参数，实际车辆尺寸及合法载重应以具体车辆为准。

## 📦 Loading Algorithms | 装载算法

### 1. Standard Pallet Loading

For a 26ft truck carrying exclusively standard 48 × 40-inch pallets, the simulator uses a predefined mixed-orientation loading configuration.

| Position | Pallet Orientation | Capacity |
|---|---|---:|
| Left Side | 40 × 48 in | 7 pallets |
| Right Side | 48 × 40 in | 6 pallets |
| **Total** | **Mixed Orientation** | **13 pallets** |

The maximum capacity under this configuration is 13 standard pallets, subject to the configured payload limit.

针对 26ft 货车及标准美式托盘，系统采用左侧横放 7 板、右侧竖放 6 板的混合装载方式，在不超过预设载重的情况下最多装载 13 板。

### 2. Intelligent Grid-Based Loading

For mixed-size cargo and other supported loading scenarios, the simulator uses a two-dimensional grid-based packing heuristic.

The algorithm performs the following operations:

1. Expands cargo quantities into individual loading units.
2. Sorts cargo by footprint area in descending order.
3. Prioritizes larger cargo units.
4. Evaluates both 0° and 90° orientations.
5. Searches available floor positions.
6. Checks vehicle boundaries and cargo overlap.
7. Verifies cumulative cargo weight.
8. Places cargo in the earliest available valid position.
9. Records cargo that cannot be loaded.

This approach attempts to maximize practical floor space utilization without exceeding the configured vehicle payload limit.

The algorithm is heuristic and does not guarantee a globally optimal loading arrangement.

## 🖥️ Getting Started | 快速开始

### Option 1 — Run Locally

1. Download or clone this repository.
2. Locate the `index.html` file.
3. Open it using a modern web browser.
4. Start the simulation.

No installation is required.

### Option 2 — Deploy with GitHub Pages

1. Open the repository settings.
2. Navigate to **Pages**.
3. Select **Deploy from a branch**.
4. Select the `main` branch.
5. Select `/ (root)` as the source directory.
6. Click **Save**.

Once deployment is completed, the simulator can be accessed directly through the GitHub Pages website.

## 📝 How to Use | 使用说明

### Step 1 — Select Truck Type

Choose either:

- 26ft Box Truck
- 53ft Trailer

### Step 2 — Enter Cargo Information

Enter the following information for each cargo type:

| Field | Description | Unit |
|---|---|---|
| Length | Cargo length | Inches |
| Width | Cargo width | Inches |
| Weight | Weight per cargo unit | Pounds |
| Quantity | Number of identical cargo units | Units |

Click the add button to include additional cargo types or the delete button to remove unwanted entries.

### Step 3 — Run Simulation

Click the calculation button to generate the loading result.

### Step 4 — Review Results

The simulator displays:

- Total cargo quantity.
- Total cargo weight.
- Loaded cargo weight.
- Configured vehicle payload limit.
- Single-truck loading feasibility.
- Remaining unloaded cargo quantity.
- Two-dimensional cargo placement diagram.

## 📊 Example Scenario | 使用示例

### Standard Pallet Shipment

| Parameter | Value |
|---|---|
| Truck Type | 26ft Box Truck |
| Pallet Length | 48 in |
| Pallet Width | 40 in |
| Weight per Pallet | 500 lbs |
| Quantity | 13 pallets |
| Total Cargo Weight | 6,500 lbs |

**Expected Simulation Result:**

- All 13 pallets loaded.
- Total loaded weight: 6,500 lbs.
- Configured payload limit: 10,000 lbs.
- Single-truck loading: Feasible.
- Remaining cargo: 0.

## 🛠️ Technology Stack | 技术架构

| Technology | Purpose |
|---|---|
| HTML5 | User interface structure |
| CSS3 | Interface styling and layout |
| Vanilla JavaScript | Cargo processing and loading algorithms |
| HTML5 Canvas | Two-dimensional loading visualization |
| GitHub Pages | Optional static website hosting |

The application is entirely client-side and does not require a database, API, backend service, or third-party JavaScript framework.

## 📁 Repository Structure | 项目结构

    truck-load-simulator/
    ├── index.html
    └── README.md

## 🔒 Privacy & Data Security | 隐私与数据安全

- Cargo calculations are performed locally in the user's browser.
- No cargo information is transmitted to an external server by the application.
- No database or external storage is required.
- No account registration or authentication is required.
- The application does not include analytics or tracking scripts.

## ⚠️ Limitations | 使用限制

The current version is intended for preliminary transportation and capacity planning.

It does not currently account for:

- Cargo height or three-dimensional loading.
- Vertical stacking.
- Axle weight distribution.
- Vehicle center of gravity.
- Cargo securing requirements.
- Loading and unloading sequence.
- Door clearance and forklift maneuvering space.
- Hazardous material compatibility.
- Actual vehicle-specific payload restrictions.
- Multi-truck allocation.
- Comprehensive validation of invalid cargo inputs.

For best results, enter positive whole-number dimensions and quantities, together with valid positive cargo weights.

The simulation result should not be treated as a certified loading plan or a guarantee of safe and legally compliant transportation.

本工具仅用于初步运力评估及装载规划，不可替代实际装车检查、车辆载重核实及运输安全评估。

## 🚀 Potential Future Enhancements | 潜在功能扩展

- [ ] 3D cargo loading visualization.
- [ ] Cargo height and stacking support.
- [ ] Automatic multi-truck allocation.
- [ ] Custom vehicle dimensions and payload limits.
- [ ] Floor space utilization percentage.
- [ ] Excel cargo list import.
- [ ] Loading plan export.
- [ ] Axle weight distribution analysis.
- [ ] Drag-and-drop cargo placement.
- [ ] English and Chinese language switching.
- [ ] Mobile-friendly responsive interface.
- [ ] Enhanced input validation.
- [ ] Improved packing algorithm performance.

## 👨‍💻 Author & Maintainer | 开发与维护

**Alex Li**

Project focus:

- Logistics Technology
- Transportation Optimization
- Fleet Capacity Planning
- Warehouse Operations
- Workflow Automation

---

**Truck Load Simulator**

*Smarter Loading. Better Capacity Planning. More Efficient Transportation.*
