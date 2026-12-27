---
title: "OR-Tools"
slug: google-or-tools
created: 2026-12-27
updated: 2026-12-27
stars: 15320
language: C++
topics: ["data-analysis", "operations-research", "optimization", "constraint-programming", "linear-programming"]
---

# OR-Tools

> ⭐15.3k · Google 開源的組合最佳化套件：CP-SAT 約束求解、Glop／PDLP 線性規劃、MPSolver／MathOpt 包裝商用與開源 MIP 求解器，外加 TSP／VRP 車輛路徑、背包、裝箱、最短路徑與網路流演算法；C++ 核心＋Python／Java／C# 綁定，Apache-2.0；非 LLM。

## 快速導航

- 📊 [[data-analysis\|資料分析]] — 排程、配置、路徑規劃等「決策最佳化」問題
- 🧮 [[jihe520-MathModelAgent\|MathModelAgent]] — 用 Agent 做數學建模，常需要背後的求解器
- 📈 [[agent-trading\|Agent 交易]] — 投資組合配置、再平衡可寫成最佳化問題
- ⚙️ [[workflow-automation\|工作流自動化]] — 人力／機台排班、job-shop scheduling

## 是什麼

OR-Tools（Google Optimization Tools）是 Google 從 2015 年開源至今的**作業研究（Operations Research）軟體套件**，專門解組合最佳化問題：在一大堆可能方案裡，找出滿足所有限制條件、又讓目標（成本、時間、距離）最好的那一個。典型場景包括物流車隊路徑（VRP）、員工排班、工廠排程、資源配置、裝箱與背包問題。

套件裡最有名的是 **CP-SAT**：一個結合約束規劃與 SAT／整數規劃技術的求解器，長年在 MiniZinc Challenge 拿下多項金牌，是目前開源界最強的排程／整數問題求解器之一。此外還有 Simplex 為基礎的 **Glop**、一階方法的大規模線性規劃 **PDLP**，以及 **MPSolver／MathOpt** 這層統一介面，能切換到 SCIP、HiGHS、Gurobi、CPLEX 等其他求解器。路由函式庫則專門處理 TSP 與帶時間窗、容量限制的 VRP。

它本身與 LLM 無關，但在 Agent 時代很實用：LLM 擅長把自然語言需求轉成模型（變數、限制、目標），卻不擅長真的去「搜尋最佳解」。讓 Agent 寫 OR-Tools 程式碼、由求解器保證可行與最佳性，是「LLM 建模＋確定性求解器」的典型分工。

## 核心特色

- **CP-SAT 約束求解器**：布林／整數變數、區間變數、NoOverlap、Cumulative 等全域約束，平行多工作者搜尋，排程與指派問題的強項。
- **線性規劃**：Glop（單純形法，高精度）與 PDLP（一階原始對偶法，可擴展到超大規模 LP）。
- **統一求解器介面**：MPSolver 與新一代 MathOpt 包裝 MIP／LP 求解器（SCIP、HiGHS、Gurobi、CPLEX、Xpress…），同一模型可換求解器。
- **路由函式庫**：TSP、VRP、帶時間窗（VRPTW）、容量限制、取送貨配對、多車場，附大量範例。
- **圖論演算法**：最短路徑、最小成本流、最大流、線性和指派（匈牙利法類問題）。
- **經典離散最佳化**：裝箱（bin packing）、集合覆蓋、背包問題專用演算法。
- **多語言與建置**：C++ 核心，官方 Python、Java、C#（.NET）綁定；CMake 與 Bazel 建置，PyPI／NuGet／Maven Central 皆有套件。

## 怎麼用

```bash
pip install ortools
```

最小 CP-SAT 範例：

```python
from ortools.sat.python import cp_model

model = cp_model.CpModel()
x = model.new_int_var(0, 10, "x")
y = model.new_int_var(0, 10, "y")
model.add(x + 2 * y <= 14)
model.add(3 * x - y >= 0)
model.maximize(3 * x + 4 * y)

solver = cp_model.CpSolver()
status = solver.solve(model)
if status == cp_model.OPTIMAL:
    print(solver.value(x), solver.value(y), solver.objective_value)
```

Java／.NET 分別用 Maven `com.google.ortools:ortools-java` 與 NuGet `Google.OrTools`；從原始碼建置看 `cmake/README.md` 或 `bazel/README.md`。官方入門教學在 developers.google.com/optimization，`examples/` 有 C++／Python／Java／.NET／Notebook 範例。範例程式依官方 API 慣例撰寫，本頁未實機測試。

## 跟其他方案的關係

| 方案 | 定位 | 與 OR-Tools 的差異 |
|---|---|---|
| OR-Tools | 開源組合最佳化全家桶 | CP-SAT＋LP＋路由＋圖論一次到位，Google 維護 |
| [[jihe520-MathModelAgent\|MathModelAgent]] | LLM Agent 做數學建模競賽 | 負責「把題目變成模型與程式」；OR-Tools 可當它呼叫的求解器 |
| Gurobi／CPLEX | 商用 MIP 求解器 | 大型 MIP 通常更快但要授權；OR-Tools 可透過 MathOpt 呼叫它們 |
| SciPy optimize／PuLP | Python 輕量最佳化工具 | 上手快、功能較少；OR-Tools 在排程與路由更完整 |
| [[HKUDS-Vibe-Trading\|Vibe-Trading]] 等交易 Agent | LLM 驅動的策略研究 | 若要做資產配置或約束下的倉位最佳化，可交給 OR-Tools 解 |

← [[data-analysis]] · [[workflow-automation]] · [[agent-trading]] · [[jihe520-MathModelAgent]]

## 來源

- GitHub：https://github.com/google/or-tools
- 官方文件：https://developers.google.com/optimization/
- 安裝說明：https://developers.google.com/optimization/introduction/installing
- Raw 檔案：`raw/2026-12-27-google-or-tools.md`
- API metadata：`raw/2026-12-27-google-or-tools.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/google/or-tools |
| **Stars** | ⭐15,320 |
| **License** | Apache-2.0 |
| **Language** | C++（Python／Java／C# 綁定） |
| **最新版本** | v9.15（2026-01-12） |
| **收錄日期** | 2026-12-27 |
