# B3 交付包改动说明（白盒补充版）

> 对比对象：`BookMyHotel-Project-v2.zip`（组长原包） → `BookMyHotel-Project-v2-with-whitebox.zip`（白盒补充版）
> 生成时间：2026-12-14

---

## 0. 一句话结论

原包**新增 8 个文件、修改 5 个文件、删除 0 个**，其余 9492 个条目逐字节未变。
改动全部集中在「白盒测试」这一缺口：圈复杂度 $V(G)$ 推导、基本路径枚举、路径覆盖实证。
**`app.py`、全部测试用例、PPT、讲稿均未改动。**

---

## 1. 改动总量

| 指标 | 原包 | 新包 | 变化 |
|---|---:|---:|---:|
| 条目数 | 9,497 | 9,505 | **+8** |
| 解压后总大小 | 128,064,241 B | 128,162,966 B | +98,725 B |
| zip 文件大小 | 72,123,696 B | 71,951,361 B | −172,335 B（见 §6 说明） |
| 新增文件 | — | 8 | |
| 修改文件 | — | 5 | |
| 删除文件 | — | 0 | |

---

## 2. 新增文件（8 个）

### 2.1 文档

| 文件 | 大小 | 内容 |
|---|---:|---|
| `assignment_docs/WHITEBOX_BASIS_PATH.md` | 15,755 B / 309 行 | 白盒补充的**完整推导文档**：为什么基本路径测试不与分支覆盖冗余 → 5 个函数的 CFG 与 $V(G)$ → 逐函数基本路径 → 真实用例↔路径映射 → 证据如何产生 → 报告里加了什么 |

章节结构：

```
1. Why this technique is not redundant with branch coverage
2. Control-flow graphs and V(G)
   2.1 The admin_login modelling choice matters
3. Basis paths per function
   admin_login (V(G)=4) / dashboard (4) / add_hotel (2) / edit_hotel (4) / delete_hotel (2)
4. Which real cases realise which path
   4.1 Cases that leave the function by an exception are not basis paths
5. How the evidence was produced
6. What was added to the report
```

### 2.2 机读证据（`assignment_docs/artifacts/`）

| 文件 | 大小 | 内容 |
|---|---:|---|
| `whitebox_cfg.json` | 13,552 B | 5 个函数的 CFG 节点/边、三种算法算出的 $V(G)$、17 条简单路径及其可行性标记 |
| `whitebox_paths.json` | 7,222 B | 20 个合成场景在沙箱中执行的行轨迹（`sys.settrace` 采集） |
| `whitebox_path_coverage.md` | 3,566 B | **路径 ↔ 真实用例 ↔ 通过/失败** 的对照表，含 Totals 对账块 |

### 2.3 生成脚本（`deployment/`）

| 文件 | 大小 | 作用 |
|---|---:|---|
| `whitebox_cfg.py` | 16,703 B | 手工 CFG 定义，枚举简单路径，三种方式算 $V(G)$，标注不可行路径及理由 |
| `whitebox_path_probe.py` | 14,114 B | 20 个合成场景，每个在 `app.py` 的全新沙箱副本中跑，记录行轨迹 |
| `whitebox_trace_plugin.py` | 4,018 B | pytest 插件：追踪全部 262 条真实用例，额外采集请求方法（区分 `GET /admin` 与错用户名 POST）与未处理异常 |
| `whitebox_join.py` | 10,029 B | 把 CFG 路径、逐用例轨迹、通过/失败三方 join 成覆盖表 |

---

## 3. 修改文件（5 个）

全部为**纯插入**，无删除、无改写既有内容。

| 文件 | 原大小 | 新大小 | 变化 | 插入位置（原文件行号） |
|---|---:|---:|---:|---|
| `deliverables/T16_Project_Report_Draft.md` | 59,323 B | 63,703 B | +4,380 B | 第 311 行后，+68 行 |
| `deliverables/T16_Project_Report_Draft.html` | 1,007,659 B | 1,014,118 B | +6,459 B | 第 91–92 行，+13 行 |
| `assignment_docs/T16_TEST_DESIGN.md` | 58,087 B | 60,791 B | +2,704 B | 第 515 行后，+23 行 |
| `assignment_docs/EXECUTION_REPORT.md` | 10,326 B | 10,436 B | +110 B | 第 129 行后，+1 行 |
| `deployment/build_assignment_reports.py` | 30,459 B | 30,572 B | +113 B | 第 282 行后，+1 行 |

### 3.1 项目报告 — 新增 §4.3.4

**位置**：§4.3.3（Loop Coverage and White-Box Case Derivation Ledger）之后、§4.4（Test Framework Selection）之前。
**标题**：`4.3.4 Cyclomatic Complexity and Basis-Path Coverage`
**篇幅**：md 68 行 / html 13 行（html 因单行大段落结构，行数少但内容等价）。

内容分五段：

1. **动机**：语句覆盖和分支覆盖只回答「每条边走过没有」，不回答「分支的组合是否被穷尽」。据此按 Lecture 10 推导 $V(G)$ 并枚举基路径。
2. **$V(G)$ 表**：5 个函数 × 三种算法（$E-N+2$、$D+1$、原子谓词数），三列结果逐函数一致，合计 **16**。

   | Function | Lines | N | E | D | E−N+2 | D+1 | V(G) |
   |---|---|---:|---:|---:|---:|---:|---:|
   | `admin_login` | 264–269 | 8 | 10 | 3 | 4 | 4 | **4** |
   | `dashboard` | 272–278 | 12 | 14 | 3 | 4 | 4 | **4** |
   | `add_hotel` | 281–297 | 6 | 6 | 1 | 2 | 2 | **2** |
   | `edit_hotel` | 300–309 | 11 | 13 | 3 | 4 | 4 | **4** |
   | `delete_hotel` | 312–316 | 6 | 6 | 1 | 2 | 2 | **2** |
   | **Total** | | | | **11** | **16** | **16** | **16** |

3. **建模口径显式声明**：`admin_login` 的 `A ∧ B ∧ C` 若整体算一个复合判定得 $V(G)=2$，按短路展开（原子谓词）得 4。采用后者，因为它符合解释器实际行为，且 4 恰与 §4.3.2 已有的 `W-A1..W-A4` MC/DC 用例数一一对应。
4. **不可行路径证明**：17 条简单路径中 2 条可证不可行——`dashboard` 的三元守卫 `if res` 与生成器循环判定相关（`res` 非空 ⟺ 循环体执行过），故 `F/T/F` 与 `F/F/T` 无输入可实现。这也解释了「CFG 枚举 5 条简单路径，而 $V(G)=4$」。对账：15 条可行简单路径 + 1 条循环回边 = 16 = $\sum V(G)$。
5. **覆盖实测与限定**：用 `sys.settrace` 插件对 262 条用例逐条记录，16 条基本路径**全部被至少一个通过用例执行**，未新增任何用例。**限定**：`dashboard` 回边 B4 的多迭代 `adr` 值断言只由当前失败的 `W-B2` / `W-B-payment-classification` 提供，`PERF-local` 的 oracle 是延迟上界——路径被覆盖，但多迭代算术未获通过用例的值断言独立验证。另列 20 条「中途异常退出、未到返回行」的用例，说明它们不是缺失的基本路径，但恰是 `DR28`/`DR29` 所在。

html 版另含一个 `diagram-box` 内的「`dashboard()` 基路径」小表（B1–B4 × 迭代次数 × 判定向量 × 实际用例）。

### 3.2 测试设计文档 — 新增 §4.6.1

**位置**：`### 4.6` 内、`### 4.7 框架对比和独立测试程序架构` 之前。
**标题**：`4.6.1 圈复杂度与基本路径覆盖（补充）`
**篇幅**：+23 行（中文，与 4.6 节其余部分同风格）。

内容与报告 §4.3.4 对应但更紧凑：$V(G)$ 表、短路展开口径说明、2 条不可行路径的论证、覆盖结论与 B4 限定、20 条异常退出用例的归类，末行指向 `WHITEBOX_BASIS_PATH.md` 与三个 artifacts 文件。

> 注：该节内的路径引用写作 `WHITEBOX_BASIS_PATH.md`（相对 `assignment_docs/` 的同级引用），与该节其它引用（`artifacts/whitebox_cfg.json` 等）保持一致。

### 3.3 执行报告 — 证据索引 +1 行

`## Evidence index` 列表中，在 coverage 那行之后插入一行：

```
- artifacts/whitebox_cfg.json, whitebox_paths.json, whitebox_path_coverage.md (V(G) and basis-path evidence)
```

### 3.4 `build_assignment_reports.py` — 同步 +1 行

同一行字符串，插在生成 `EXECUTION_REPORT.md` 的列表里，保证**重跑脚本时不会把新增的证据索引抹掉**：

```python
 '- artifacts/whitebox_cfg.json, whitebox_paths.json, whitebox_path_coverage.md (V(G) and basis-path evidence)',
```

> 这一行是必要的：若不改，任何人重跑 `build_assignment_reports.py` 都会重新生成 `EXECUTION_REPORT.md`，把 §3.3 的改动覆盖掉。

---

## 4. 明确未改动的内容

以下均经逐字节比对确认与原包**完全一致**：

| 类别 | 说明 |
|---|---|
| `app.py` | 被测系统本体，一个字节没动 |
| `requirements.txt` | 依赖清单未变 |
| `assignment_tests/**` | 全部 262 条测试用例（含 `whitebox/test_admin.py`）未改 |
| `templates/**` | 17 个 Jinja 模板未改（该项目无 `static/` 目录） |
| `deliverables/T16_Presentation_12min.pptx` | **PPT 未改**（按你的要求） |
| `deliverables/T16_Presentation_12min_Slides.html` | **HTML deck 未改** |
| `deliverables/T16_Presentation_12min_Script_and_QA.md` | **讲稿未改** |
| `deliverables/screenshots/**` | 截图未改 |
| 其余全部既有文件 | 逐字节相同 |

> 打包脚本会显式打印这三个演示文件「copied byte-for-byte unchanged」作为确认。

---

## 5. 未带入包内的东西

工作目录里另有若干产物，**有意未打进交付包**：

- `deliverables/T16_WhiteBox_BasisPath.md` —— 与 `assignment_docs/WHITEBOX_BASIS_PATH.md` 内容相同的副本，且全仓无任何文件引用它。只保留 `assignment_docs/` 那一份，避免同一文档两个版本日后不同步。
- **本次重跑**产生的 `results.json` / `isolation_paths.json` —— 包内这两份是**原包原样**（逐字节未变）；我本地重跑生成的版本差异只是耗时数字和 Windows 绝对路径，带进去会造成无意义的 diff，故未采用。
- `pack_whitebox_delivery.py`（本次打包脚本本身）—— 属构建工具，不属于交付物。

---

## 6. 关于 zip 体积反而变小

解压后总大小 +98,725 B，但 zip 文件小了 172,335 B。原因是封装方式的差异，**不是内容丢失**：

原包由 Windows 工具生成，9,497 个条目中有 **8,125 个**带 data descriptor（`flag_bits` 第 3 位置位），每个额外占 16 字节；新包由 Python `zipfile` 重新封装，改为在本地文件头直接写入大小，`flag_bits` 全部归零。这一项即约 130 KB。

已核验：`testzip()` 通过（无损坏），9,492 个未改动条目逐字节比对一致，8 个新增 / 5 个修改文件的解压后大小与 §2、§3 表格完全吻合。

---

## 7. 验证结果

在干净目录解压后，按 `WHITEBOX_BASIS_PATH.md` §5 给出的命令原样复现：

| 步骤 | 结果 |
|---|---|
| `python3 -B deployment/whitebox_cfg.py` | 产出与包内 `whitebox_cfg.json` **逐字节相同** |
| `python3 -B deployment/whitebox_path_probe.py` | 产出与包内 `whitebox_paths.json` **逐字节相同** |
| `PYTHONPATH=deployment python3 -m pytest -q -p whitebox_trace_plugin --wb-trace-out=... --junitxml=...` | **132 failed / 130 passed**，与执行报告数字一致 |
| junit → `case_status.json` → `whitebox_join.py` | 产出与包内 `whitebox_path_coverage.md` **逐字节相同** |

另核对：5 处修改均为纯插入（prefix/suffix 比对）；插入行沿用原文件的 CRLF 换行，不会产生整文件 diff；新增 HTML 段落的标签闭合正确（该文件原有的 12 处 `<em>`/`<code>` 嵌套顺序问题在改动前后**数量相同**，非本次引入，未擅自修改）。

---

## 8. 一处必须知道的限定

「16 条基本路径全部被通过用例执行」成立，但 `dashboard` 回边（B4）的**多迭代 `adr` 值断言**只由当前失败的用例提供。路径覆盖 ≠ oracle 强度。

这条在报告 §4.3.4、测试设计 §4.6.1、`WHITEBOX_BASIS_PATH.md` §4、以及 `whitebox_path_coverage.md` 的 trip-count 表里都写成了显式限定，没有粉饰。若组里想彻底闭合，最小代价是**新增一条 ≥2 次迭代且断言 `adr` 的通过用例**——但那是新增测试，不属于本次「把已有证据补齐」的范围，故未做。
