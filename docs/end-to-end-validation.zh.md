# 端到端验证记录（2026-12-03）

> 约束：全程只在一次性项目 `SMOKE_2026x.mdzip`（由 `templates\SysML v1\SysML v1.mdzip` 复制）中操作，**未打开、未修改用户的任何模型文档**。

## 1. 任务

用 MCP 工具（`mcp__cameo__*`）在空白项目里完成一个小型 SysML 建模任务「限速子系统」：

包 `E2E_SpeedLimiter` → 3 个 Block（SpeedLimiter / WheelSpeedSensor / SpeedController）+ 1 个需求 `REQ_SL_001`（Id + 可度量 Text）→ 2 条 Composition + 1 条 Satisfy → BDD（4 个形状 + 3 条路径）→ 自动布局 → 视觉校验 → 导出 PNG → Satisfy 矩阵 → 需求质量校验。

## 2. 结果

| 步骤 | 工具 | 结果 |
|---|---|---|
| 建包 / 3 Block / Requirement | `cameo_create_element` | ✅ 构造型正确（`Block`、`Requirement`） |
| 写入 Id + Text | `cameo_set_tagged_values` | ✅ tagCount=2 |
| 2× Composition + 1× Satisfy | `cameo_create_relationship` | ✅ |
| 建 BDD + 4 形状 | `cameo_create_diagram` / `cameo_add_to_diagram` | ✅ |
| 3 条关系路径 | `cameo_add_diagram_paths` | ✅（需按特定端点顺序，见 §3.1） |
| 自动布局 | `cameo_auto_layout` | ✅ 270 ms，`layoutApplied=true`（`Layouting.layout` 回退路径） |
| 视觉校验 | `cameo_verify_diagram_visual` | ✅ 10/10 检查通过，180 个 presentation、6 条关系路径 |
| 导出 PNG | `cameo_get_diagram_image` | ✅ 745×464，见 `evidence\E2E_SpeedLimiter_BDD.png` |
| Satisfy 矩阵 | `cameo_create_matrix` | ✅ 3 行 × 1 列，1 个命中格（SpeedController → REQ_SL_001） |
| 矩阵一致性 | `cameo_verify_matrix_consistency` | ✅ density=0.333，依赖名 `Satisfy` 正确 |
| 需求质量 | `cameo_verify_requirement_quality` | ❌ → **修复后 ✅**（见 §3.2） |

## 3. 验证中发现并修复的两个真实缺陷

### 3.1 Composition 路径的端点顺序（使用注意，非缺陷）

`cameo_add_diagram_paths` 用「整体 → 部件」顺序会报：

```
java.lang.IllegalArgumentException: Relationship client must be client's model element
```

把 source/target 反过来（**部件 → 整体**，即 source = part）后成功。Satisfy（Abstraction）则保持 **client → supplier**（SpeedController → Requirement）正确。

> 结论：association 的 client 端是"部件"，dependency 的 client 端是依赖方。写工具提示时应显式说明，避免调用方试错。

### 3.2 需求标签值在 2026x 上读不到（已修复）

**现象**：`cameo_set_tagged_values` 返回 `tagCount=2`，但 `cameo_get_specification` 的 `appliedStereotypes` 没有 `taggedValues`，`cameo_verify_requirement_quality` 判 `hasId=false / hasText=false`。

**定位**（在运行中的 JVM 里反射）：

- `element.getTaggedValue()` 返回 3 个标签，值为 `Id=[REQ-SL-001]`、`Text=[...]`、`SatisfiedBy=[...]` —— 数据确实写进去了；
- 但 `stereotype.getAttribute()` 在 2026x 只返回 **1 个** `base_Class` 扩展属性（2024x 会返回全部标签定义）；
- 桥的 `readAppliedStereotypes` 正是遍历 `stereotype.getAttribute()` 并跳过扩展属性，因此一个标签都读不到。

**修复（插件 v4/v5）**：新增 `readElementTaggedValues(Element)`，从元素自身的 `TaggedValue` 读取并按标签定义名建表，作为属性遍历的兜底；单元素列表解包为标量，与 2024x 输出形状一致。

**第二个原因（Python 侧）**：`verification.py` 把标签按原样存键，却用小写 `tags.get("id")` / `tags.get("text")` 查询，而 SysML 标签是 `Id` / `Text`。已在 `mcp-server` 副本中加入 `casefold()` 别名键。

**复测**：`cameo_get_specification` 返回 `"Id": "REQ-SL-002"`、`"Text": "...（可度量）"`；`cameo_verify_requirement_quality` 四项检查全部 `ok: true`，`hasId/hasText/isMeasurable` 均 true。

## 4. 交付物

| 内容 | 位置 |
|---|---|
| BDD 截图（修复前一次完整构建） | `evidence\E2E_SpeedLimiter_BDD.png` |
| 插件 v5（含 Layouting 回退 + 标签读取修复） | `plugin-dist-v5\`（291,505 字节 / 62 class） |
| 补丁源码 | `work\src\`（`patch.py` / `patch_diagram.py` / `patch_spec_v4.py` / `patch_spec_v5.py`） |
| Python 修复 | `mcp-server\cameo_mcp\verification.py`（bundle 指向该副本） |

## 5. 当前状态

- Cameo 运行中，项目 `SMOKE_2026x`（测试包已删除，脏标记来自撤销栈，**未保存**）；用户的 `PEF20E_latest.mdzip` 全程未被打开或修改。
- MCP 桥：162 工具在线，`cameo_status` / `cameo_get_project` / 建模 / 校验链路均通过。
- 已知遗留：图元较多时自动布局会出现路径与图框重叠（`overlapPairs=19`，默认阈值 1.0 放行），需要人工微调或改用 `cameo_repair_label_positions`。
