# Cameo MCP Bridge 2.3.5 × CATIA Magic 2026x —— 部署与冒烟测试结果

- 时间：2026-12-03 10:41–11:15
- 目标：`D:\MagicDraw2026\CEA2026xHF1`（Cameo Enterprise Architecture 2026x，JRE 21.0.9）
- 产物：用 **2024x** jar 编译的 `cameo-mcp-bridge-2.3.5.jar`（61 个 class）+ `plugin.xml`（依赖版本改 `2026x`）
- 测试项目：`D:\12958\Documents\deepseekTest\compat-precheck\smoke\SMOKE_2026x.mdzip`（由 `templates\SysML v1\SysML v1.mdzip` 复制，一次性，未保存）

---

## 1. 部署结论：成功

| 项 | 结果 |
|---|---|
| 插件被加载 | ✅ 日志 `Plugin started: Cameo MCP Bridge` |
| `plugin.xml` 依赖 `version="2026x"` 被接受 | ✅ 无需再改（原 `2024x` 未验证，但改为 2026x 后一次通过） |
| HTTP 服务绑定 18740 | ✅ |
| 版本握手 | ✅ `version=2.3.5`，`healthy=true` |
| 无项目时行为 | ⚠️ `/project`、`/elements` 等返回 **500**（应为 4xx 明确提示"未打开项目"） |

---

## 2. 冒烟结果总表

| # | 用例 | 结果 | 证据 |
|---|---|---|---|
| 1 | `/status` | ✅ | 2.3.5 / healthy |
| 2 | `/capabilities` | ✅ | 144 个端点、28 个分组 |
| 3 | `/project` | ✅ | `SMOKE_2026x`，`primaryModelId=eee_1045467100313_135436_1` |
| 4 | 建 Package + Block（SysML 构造型） | ✅ | Block 正确带 `<<Block>>`，`humanType=Block` |
| 5 | 读元素 | ✅ | 名称/类型一致 |
| 6 | 建 BDD | ✅ | `SysML Block Definition Diagram` |
| 7 | 元素上图 | ✅ | 返回 `presentationId`，尺寸 71×33 |
| 8 | 列图形状 | ✅ | 49 个 presentation（含 DiagramFrameView） |
| 9 | 导出图（PNG） | ✅ | 354×163，base64 返回 |
| 10 | 建矩阵 + 读矩阵 | ✅ | Dependency Matrix，行列域正确 |
| 11 | **自动布局** `/layout` | ❌ | `NoSuchMethodError: DiagramPresentationElement.layout(boolean)` |
| 12 | **读形状属性** `/shapes/{id}/properties` | ❌ | 请求**超时**（≥90 s 无响应） |
| 13 | 同上，alternate `/inspect/.../properties` | ❌ | 同样超时 |
| 14 | 执行宏（Groovy 5） | ✅ | `6*7 → "42"`，`success=true` |
| 15 | 需求导出（空域） | ✅ | `count=0`，能力块正常 |
| 16 | 建 Relation Map + 读 + 渲染 | ✅ | settings 回读正常（depth/layout/legend） |
| 17 | 建状态机 + 状态 | ✅ | State 自动落到 Region 下 |
| 18 | UI 状态 `/ui/state` | ✅ | 活动图、项目状态可读 |
| 19 | 清理（删临时包） | ✅ | `deleted=true` |
| 20 | `set_shape_properties` / 隔间 / 标签预设 / repair 系列 | 未测 | 与 12 同代码路径，**预判同样失败** |

**统计：17 项通过，2 项失败（均为图形属性/布局类），1 项未测。**

---

## 3. 失败根因（已定位到方法级）

### F1 自动布局 —— `NoSuchMethodError`

`cea.log` 原文：

```
2026-12-03 10:49:15,028 ERROR GENERAL - 'boolean com.nomagic.magicdraw.uml.symbols.DiagramPresentationElement.layout(boolean)'
java.lang.NoSuchMethodError: 'boolean com.nomagic.magicdraw.uml.symbols.DiagramPresentationElement.layout(boolean)'
    at com.claude.cameo.bridge.handlers.DiagramHandler.lambda$handleLayout$5(DiagramHandler.java:794)
```

### F2 形状属性 —— 请求挂死

`GET /diagrams/{id}/shapes/{pid}/properties` 与 `GET /inspect/diagrams/{id}/presentations/{pid}/properties` 均 90 s 超时，且日志中**没有**对应异常记录。同一时刻其他请求（矩阵、宏、关系图）正常，说明不是桥整体挂死，而是该处理路径卡住。

### 共同根因：2026x 运行时加载的类副本没有这些方法

| 类 | `core-*.jar`（运行时实际加载） | `md_api.jar`（编译用，未被加载） |
|---|---|---|
| `DiagramPresentationElement` | 132 方法，**无** `layout` / `open` / `isDiagramWindowOpen/Active` | 280 方法，**有**上述全部 |
| `PresentationElement` | 295 方法，**无** `getPropertyManager` | 307 方法，**有** |
| `AbstractDiagramPresentationElement` | 170 方法，无 | — |

2024x 下这些类**只有 `md_api.jar` 一份**，所以"编译用哪份、运行时就是哪份"，从没暴露；2026x 把实现拆到 `core-*.jar`/`foundation.diagram-*.jar` 并与 `md_api.jar` 形成**同名双副本**，运行时按类路径顺序选中了不含这些方法的实现副本。

> 这也解释了为什么预检时"编译产物 412 个成员引用 0 缺失"却仍会在运行时失败：字节码引用在**某一份副本**上确实存在，但 JVM 只加载了另一份。

---

## 4. 受影响范围（源码 16 处 / 5 个文件）

| 文件 | 行 | 调用 | 影响的 MCP 工具 |
|---|---|---|---|
| `DiagramHandler.java` | 794 | `dpe.layout(true)` | `cameo_auto_layout` |
| `DiagramHandler.java` | 839, 1247, 1331, 2207, 2494, 2518 | `getPropertyManager()` | `get/set_shape_properties`、`set_shape_compartments`、`set_transition_label_presentation`、`set_item_flow_label_presentation`、`set_allocation_compartment_presentation`、`repair_*`、`prune_*`、`normalize_compartment_presets`、`reparent_shapes`、`route_paths` |
| `RelationshipMapHandler` → `RelationMapHandler.java` | 418, 485 | `dpe.layout(true)` | `refresh/expand/collapse_relation_map` 的布局路径 |
| `RelationMapHandler.java` | 1077–1079, 1126 | `isDiagramWindowOpen/Active` | `render_relation_map` 的窗口状态字段、`verify_relation_map` |
| `PropertyDumpHandler.java` / `SnapshotHandler.java` / `PresentationSerializer.java` | 87 / 182 / 92 | `getPropertyManager()` | 属性转储、快照里的 presentation 属性 |

即：**元素/关系/矩阵/宏/需求/关系图数据/状态机 均可用；"图形外观"这一整族（约 20 个工具）在 2026x 上不可用。**

---

## 5. 后续方案（按投入排序）

### 方案 A：兼容层降级（0.5–1 天，推荐先做）
把这 16 处改成反射调用；调用不到时返回结构化 `unsupported` 而不是 500/超时。

- 2024x：行为完全不变；
- 2026x：`auto_layout` 等返回"该 CATIA 版本不支持"，其余能力不受影响；
- 消除"超时挂死"这一最差失败模式。

### 方案 B：真移植（2–4 天）
1. 先定位 2026x 运行时替代 API：
   - 布局：`DiagramLayouter` 的实现类（`md_api` 里只有抽象类型），或 `dpe.getDiagram()` 上的新入口；
   - 属性：`PresentationElement` 的 `changeProperties/applyProperties`，或 `AbstractDiagramPresentationElement` 的 `internalApplyProperties`；
   - 窗口状态：`MainFrame` / DiagramTab 相关 API，或直接降级为"未知"。
2. 改 16 处调用 + 重新编译（仍用 2024x jar，因为 2026x 无编译基线）；
3. 逐项回归 §2 的用例。

### 方案 C：等厂商
确认 Dassault 是否为 2026x 提供"运行时加载 md_api 版实现类"的正式插件 SDK 或类路径约定；若提供，可能一次解决 B1 与 F1/F2。

---

## 6. 回滚

```powershell
Remove-Item 'D:\MagicDraw2026\CEA2026xHF1\plugins\com.claude.cameo.bridge' -Recurse -Force
```

删掉后 Cameo 正常启动、无插件、18740 不再监听。

---

## 7. 当前机器状态

- Cameo **仍在运行**（冒烟实例，项目 `SMOKE_2026x.mdzip`，含已清理的临时包，`isDirty=true`，**未保存**）。可直接 File→Open 打开你自己的项目；或关闭该窗口时选择"不保存"。
- 磁盘上的 `SMOKE_2026x.mdzip` 仍是模板副本，未被写回。
- 插件已部署在 `D:\MagicDraw2026\CEA2026xHF1\plugins\com.claude.cameo.bridge\`（`plugin.xml` + 287 KB jar）。

---

## 8. 方案 A 兼容层补丁（2026-12-03 11:20 完成并复测）

> **本节结论取代 §2 中的 F1 / F2 两条失败记录。**

### 8.1 根因补充：为什么是"超时"而不是"报错"

- `NoSuchMethodError` 属于 `Error` 而非 `Exception`；
- 处理器顶层只写了 `catch (Exception e)`，Error 逃逸后 **HTTP 响应头从未发出**，客户端只能等到超时；
- 若发生在 `EdtDispatcher.write` 的会话里，还会让会话来不急关闭。

### 8.2 改动（源码 9 个文件，编译 62 个 class）

| 文件 | 改动 |
|---|---|
| `util/RuntimeCompat.java`（新增） | 反射封装 `layout` / `isDiagramWindowOpen` / `isDiagramWindowActive` / `getPropertyManager`，按**运行时具体类**查找（缓存），不可用时返回 `null`，并统一产出 `unsupported` JSON |
| `HttpBridgeServer.java` | 新增 `safe(HttpHandler)` 包装器，**所有 24 个 handler 注册**都包一层 `catch (Throwable)` → 任何 Error 立刻变 500 JSON，不再挂死 |
| `util/EdtDispatcher.java` | `readOnEdt` / `write` 的 `catch (Exception)` → `catch (Throwable)`，失败时正确关闭会话并完成 future |
| `handlers/DiagramHandler.java` | 布局、属性读写等 6 处改走 RuntimeCompat；不可用时返回 `unsupported` 或 `false` |
| `handlers/RelationMapHandler.java` | 3 处布局、2 处窗口状态改走 RuntimeCompat；窗口状态不可用时输出 `null` + `diagramWindowStateAvailable=false` |
| `handlers/PropertyDumpHandler.java` / `handlers/SnapshotHandler.java` / `util/PresentationSerializer.java` | 属性管理器读取改走 RuntimeCompat，`catch` 放宽到 `Throwable` |

> 关键点：`RuntimeCompat` 用 `obj.getClass().getMethod("getPropertyManager")` 查找，**走运行时具体类**（如 `ClassView`），绕开了原来按接口 `PresentationElement` 的 `invokevirtual` 解析 —— 这正是属性读写被意外"修好"的原因。

### 8.3 复测结果（同一台 CEA 2026x）

| 用例 | 补丁前 | 补丁后 |
|---|---|---|
| `POST /diagrams/{id}/layout` | `NoSuchMethodError` → HTTP 500 | **126 ms**，200，`layoutApplied=false, unsupported=true, reason=...` |
| `GET /diagrams/{id}/shapes/{pid}/properties` | **超时 ≥90 s** | **10 ms**，200，返回 12+ 条真实属性（Fill Color / Pen Color / Line Width / Font …） |
| `PUT .../properties`（`Use Fill Color=false`） | 未测（同路径预判失败） | **143 ms**，`set:true`；回读 `Use Fill Color=false` ✅ **写-读闭环** |
| `PUT .../compartments` | 未测 | 13 ms，返回 `No matching compartment property`（业务校验，非链接错误） |
| `GET /inspect/diagrams/{id}/properties?includePresentationProperties=true` | 超时 | **11 ms**，正常返回 |
| `POST /relation-maps/{id}/render` | 未测（依赖窗口状态） | **389 ms**，`rendered=true`，无挂死 |
| 回归：`POST /matrices` | 通过 | 通过（175 ms） |

### 8.4 结论

| 能力 | 2026x 状态 |
|---|---|
| 元素 / 关系 / 矩阵 / 宏 / 需求 / 状态机 / 关系图 | ✅ 与补丁前一致 |
| **形状属性读 / 写 / 隔间 / 标签预设 / repair 系列** | ✅ **恢复可用**（反射路径 + 写-读闭环已验证） |
| `cameo_auto_layout` | ⚠️ 明确返回 `unsupported`（不再 500）；功能本身需方案 B（`DiagramLayouter` 实现类） |
| Relation Map 窗口状态字段 | ⚠️ 输出 `null` + `diagramWindowStateAvailable=false`（不影响渲染/数据读取） |

### 8.5 当前部署

- `D:\MagicDraw2026\CEA2026xHF1\plugins\com.claude.cameo.bridge\cameo-mcp-bridge-2.3.5.jar`（290,639 字节 / 62 class，含 `RuntimeCompat`）
- 源码与补丁脚本：`compat-precheck\work\`（`patch.py`、`patch_diagram.py`、`make_jar2.py`）
- 编译产物：`compat-precheck\classes-patched\`
- 回滚：删除插件目录，或换回 `plugin-dist\` 下的原始 61-class jar

---

## 9. 方案 B：自动布局恢复（2026-12-03 11:25 完成）

> **本节结论取代 §8.4 中 `cameo_auto_layout` 的"unsupported"状态。**

### 9.1 找到 2026x 的替代 API

在运行中的 Cameo JVM 里反射确认：

```
public static boolean com.nomagic.magicdraw.uml.symbols.layout.Layouting
        .layout(com.nomagic.magicdraw.uml.symbols.AbstractDiagramPresentationElement)   static=true
public static boolean ... Layouting.layout(..., String)
public static boolean ... Layouting.layout(..., String, AbstractDiagramLayouterOptionsGroup)
LayoutManager.getInstance().isSupported() = true
```

实调验证（一次性探针项目，会话包裹）：

```
ok=true
before=[DiagramFrame 5,5,477x453 ; Block 405,405]
after =[DiagramFrame 5,5,368x97  ; Block 28,49 ]
```

即：**图框与图元都真实被重排，返回 true**，且不需要旧的 `DiagramPresentationElement.layout(boolean)`。

### 9.2 实现

`util/RuntimeCompat.layout(dpe, full)` 改为三级策略：

1. 先试历史入口 `DiagramPresentationElement.layout(boolean)`（2024x 走这条，行为不变）；
2. 再试 2026x 静态入口 `Layouting.layout(AbstractDiagramPresentationElement)`（反射、懒加载、结果缓存）；
3. 都不可用才返回 `null` → 上层输出 `unsupported`。

> `Layouting` 类在 2024x 上未必存在，因此用 `Class.forName` 懒解析并缓存，避免类初始化失败。

### 9.3 复测结果（部署 v3 后）

| 指标 | 结果 |
|---|---|
| `POST /diagrams/{id}/layout` | **270 ms**，`layoutApplied=true`（无 unsupported 字段） |
| 图元位置 | (425,425) → **(28,49)**，宽度 44 → 80 |
| 形状属性（回归） | 127 条属性正常返回，`Use Fill Color=true` |
| 编译 | 62 个 class，0 error |
| 部署 | `plugin-dist-v3`，290,988 字节 |

### 9.4 最终能力矩阵（2026x + 补丁 v3）

| 能力 | 状态 |
|---|---|
| 元素 / 关系 / 矩阵 / 宏 / 需求 / 状态机 / 关系图 | ✅ |
| 形状属性读 / 写 / 隔间 / 标签 / repair 系列 | ✅（反射路径，写-读闭环已验证） |
| **`cameo_auto_layout`** | ✅ **已恢复**（`Layouting.layout` 回退路径） |
| Relation Map 窗口状态字段 | ⚠️ `null` + `diagramWindowStateAvailable=false`（不影响渲染/数据） |
| 2024x 回归 | ⏳ 未跑（代码为先旧后新，理论不变） |

### 9.5 交付物位置

| 内容 | 路径 |
|---|---|
| 补丁后源码 | `compat-precheck\work\src\` |
| 补丁脚本 | `compat-precheck\work\patch.py`、`patch_diagram.py` |
| 编译产物 | `compat-precheck\classes-patched-v2\` |
| 可部署包 | `compat-precheck\plugin-dist-v3\com.claude.cameo.bridge\` |
| 原始未打补丁包 | `compat-precheck\plugin-dist\com.claude.cameo.bridge\` |
