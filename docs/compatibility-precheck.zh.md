# Cameo MCP Bridge 2.3.5 × CATIA Magic 2026x 兼容性预检报告

- 预检对象：`cameo-mcp-bridge 2.3.5`（`C:\Users\12958\Downloads\cameo-mcp-bridge-2.3.5\`）
- 目标环境：`D:\MagicDraw2026\CEA2026xHF1`（Cameo Enterprise Architecture 2026x，build `2026.0.0-99-55fec9c2`，2025-12-05）
- 对照环境：`D:\Magic Cyber Systems Engineer`（2024.2.0-83，README 实测过的 2024x 线）
- 预检时间：2026-12-03
- 方法：静态导入解析 + 真实 javac 编译（双基线对照）+ 字节码链接检查 + 类副本逐一核对

---

## 1. 结论

**判定：有条件可做（Conditional GO）**，但有 3 个硬前提，且**不能**用 2026x 自带 jar 当编译基线。

| 维度 | 结论 | 依据 |
|---|---|---|
| 必需插件依赖（Diagram Table / Relation Map / Dependency Matrix / SysML） | ✅ 齐备 | 2026x 插件目录与 `plugin.xml` id 均匹配 |
| Bridge 源码对 2026x API 的**类级**依赖 | ✅ 0 缺失 | 717 个 jar / 232,024 个类，102 个 `com.nomagic`/`com.dassault` 导入全部解析 |
| 用 **2024x** 作编译基线 | ✅ 通过 | `javac --release 17` → 61 个 class，**0 error** |
| 用 **2026x** 作编译基线 | ❌ 不可行 | 连 3 行最小样例都失败（见 §3-B1） |
| 运行时**字节码链接**（412 个成员引用 → 2026x） | ✅ 0 缺失 | 含父类/接口闭包、含类多副本 |
| 运行时**类副本歧义** | ⚠️ 3 个热点方法只在 `md_api.jar` 副本里 | 若运行时加载 `core-*.jar` 副本 → `NoSuchMethodError` |
| 构建脚本 | ❌ 必须改 3 处 | `*_api.jar` 路径在 2026x 已不存在 |
| 本机构建工具链 | ⚠️ 只能走 javac 直编 | 无 JDK17、无 Gradle 8.5 缓存、无外网；但 JetBrains Runtime 的 javac 21 可用 |
| Python MCP 依赖 | ❌ 全缺 | `mcp` / `httpx` / `Pillow` / `python-pptx` 均未安装，且无法联网 |

**一句话执行策略**：用 2024x 的 jar 编译 → 改 `plugin.xml` 版本声明 → 部署到 2026x → 走 §6 冒烟清单；失败就删目录回滚。

---

## 2. 环境实测数据

| 项 | 2026x（目标） | 2024x（对照） |
|---|---|---|
| 安装根 | `D:\MagicDraw2026\CEA2026xHF1` | `D:\Magic Cyber Systems Engineer` |
| 产品 | Cameo Enterprise Architecture 2026x | Magic Cyber Systems Engineer 2024.2.0-83 |
| 内置 JRE | Eclipse Temurin **21.0.9**（**无 javac**，纯 JRE） | 自带 JRE |
| jar 数 / 类数 | 717 / 232,024 | 547 / — |
| `md.jar` | 11.3 MB，7,730 entries（**不含** `core.Project`、`DiagramPresentationElement`） | 13.0 MB，7,932 entries（同样不含） |
| `md_api.jar` | 18.7 MB，含 `Project`、`DiagramPresentationElement`（280 方法）、`PresentationElement`（307 方法） | 18 MB 级，含同名类（方法数更少） |
| 插件 API jar 形态 | `dependencymatrix-2026.0.0-99-*.jar`（**无** `*_api.jar`） | `dependencymatrix_api.jar` 等（**有**） |
| Groovy | 插件 `com.nomagic.magicdraw.automaton` 内置 `groovy-5.0.0.jar` + `groovy-jsr223-5.0.0.jar` | — |

---

## 3. 阻断项（按严重度）

### B1 ❌ 2026x 无法作为编译基线：`md_api.jar` 引用了未随包发布的类

**证据**：`javac` 编译最小样例（3 行，仅调用 `Project.getElementByID`）在 2026x 上失败：

```java
import com.nomagic.magicdraw.core.Project;
public class T { public Object f(Project p, String id) { return p.getElementByID(id); } }
// 错误: 无法访问ElementProjectImpl
//   找不到 com.nomagic.uml2.project.ElementProjectImpl 的类文件
```

在完整 bridge 编译中表现为 2 处：

| 文件:行 | 调用 | 缺什么 |
|---|---|---|
| `ContainmentTreeHandler.java:104` | `project.getElementByID(...)` | `com.nomagic.uml2.project.ElementProjectImpl` |
| `MatrixHandler.java:261` | `MatrixManager.getExistingOrCreate(...)` | `com.nomagic.uml2.project.service.ElementProjectService` |

**根因**：2026x 的 `md_api.jar` 里 `Project.class` 的常量池引用了 `ElementProjectImpl` / `ElementProjectProvider` / `service.ServiceRegistry`，而这三个类**在 2026x 和 2024x 的全部 jar 里都不存在**；2024x 的 `Project.class` 只引用 `ElementProject`（存在于 `com.nomagic.magicdraw.modeling-*.jar`）。

**注意**：这不是 bridge 代码写错。换任意插件、任意调用 `Project.getElementByID`，同样失败。可能的解释：Dassault 的 2026x **插件开发 SDK** 与运行时分发包不是同一套 jar，需另取 SDK。

**处置**：
- 方案 A（推荐、可立即执行）：**用 2024x 编译产物部署 2026x**（已验证可编、字节码链接 0 缺失）。
- 方案 B（干净）：向 Dassault/No Magic 索取 2026x OpenAPI 编译用 jar 集，再对 2026x 原生编译。

### B2 ❌ `build.gradle` 的三个硬编码 API jar 在 2026x 不存在

```gradle
compileOnly files("${cameoHome}/plugins/com.nomagic.magicdraw.dependencymatrix/dependencymatrix_api.jar") // 不存在
compileOnly files("${cameoHome}/plugins/com.nomagic.magicdraw.diagramtable/diagramtable_api.jar")           // 不存在
compileOnly files("${cameoHome}/plugins/com.nomagic.magicdraw.relationshipmap/relationshipmap_api.jar")     // 不存在
```

2026x 实际文件是 `dependencymatrix-2026.0.0-99-55fec9c2.jar` 等（名字带版本号）。`files()` 对缺失文件不报错，只会静默少一个依赖，随后在 `MatrixHandler` / `RelationMapHandler` / `DiagramHandler` 里表现为"包不存在"。

**补丁**（三行统一改成目录内通配）：

```gradle
compileOnly fileTree(dir: "${cameoHome}/plugins/com.nomagic.magicdraw.dependencymatrix", include: ['*.jar'])
compileOnly fileTree(dir: "${cameoHome}/plugins/com.nomagic.magicdraw.diagramtable",    include: ['*.jar'])
compileOnly fileTree(dir: "${cameoHome}/plugins/com.nomagic.magicdraw.relationshipmap",  include: ['*.jar'])
```

> 附带发现：2026x 的 Dependency Matrix 插件 id 改成了 `DependencyMatrixPlugin`（不再是 `com.nomagic.magicdraw.dependencymatrix`）。bridge 未声明该依赖，运行时基类可用；但若将来要写 `required-plugin`，注意用新 id。

### B3 ⚠️ `plugin.xml` 的依赖版本写死为 `2024x`

```xml
<required-plugin id="com.nomagic.magicdraw.diagramtable" name="Diagram Table" version="2024x"/>
<required-plugin id="com.nomagic.magicdraw.visualization.relationshipmap" name="Relation Map" version="2024x"/>
```

2026x 中这两个插件的 `version` 属性均为 `2026x`。**未证实**是"最低版本"还是"精确匹配"（2026x 自带插件里 91 处 `2026x`、64 处 `202600000`，另有 1 处 `2.5.2`，不足以判定语义）。**必须改成 `2026x`**，代价为零：

```xml
version="2026x"
```

若插件加载失败，这是第一嫌疑点，且可用"删 `plugins\com.claude.cameo.bridge` 目录"立刻回滚。

### B4 ⚠️ 本机构建与运行前置

| 缺口 | 现状 | 影响 | 绕过办法 |
|---|---|---|---|
| JDK 17 | 未安装 | Gradle 路线需要 | 用 JetBrains Runtime 的 `javac 21 --release 17`（本次已验证） |
| Gradle 8.5 | 无缓存 | `gradlew` 需联网下载 | 直接 javac + Python `zipfile` 打包 jar |
| 外网 | 不可达（代理/TLS 失败） | 装不了 JDK/Gradle/pip 包 | 离线轮子或内网镜像 |
| Python 依赖 | `mcp`/`httpx`/`Pillow`/`python-pptx` 均缺 | MCP Server 起不来 | 联网 `pip install -e .` 或导轮子 |

---

## 4. 已排除的假阳性（方法学记录，避免误导）

| 现象 | 真相 | 修正方式 |
|---|---|---|
| 首轮编译报 14 个方法"不存在"（`layout(Z)Z`、`isDiagramWindowOpen()`、`getPropertyManager()`） | 我把实现 jar（`core-*.jar`、`foundation.diagram-*.jar`）排在 `md_api.jar` 之前，javac 绑定了**不声明这些方法**的实现副本 | 按 `build.gradle` 真实顺序把 `md_api.jar` 前置 → 0 error |
| 字节码链接检查一度报 102/412 个成员"缺失" | ① 类索引漏截 `.class` 后缀；② 父类/接口只在同 jar 内解析 | 全局 index + 跨 jar 父类闭包 → **0 缺失** |
| `ElementProjectImpl` 在 2024x 也不存在 | 说明 2024x 的 `Project` 引用面不同，不是"2026x 删了类"，而是 2026x 的 `md_api` 引用面变了 | 计入 B1，不作为"2026x 回退 API"的证据 |

---

## 5. 运行时风险登记（必须靠冒烟验证，静态分析到此为止）

**⚠️ 首风险：类多副本 + 方法只存在于 `md_api.jar` 副本**

2026x 中以下类各有 2 个副本（`core-*.jar` 与 `md_api.jar`，`PresentationElement` 还有 `foundation.diagram-*.jar` 副本）。逐副本核对结果：

| 类.方法 | `core-*.jar` 副本 | `md_api.jar` 副本 |
|---|---|---|
| `DiagramPresentationElement.layout(Z)Z` | ❌ 不含 | ✅ 含 |
| `DiagramPresentationElement.isDiagramWindowOpen()Z` | ❌ 不含 | ✅ 含 |
| `DiagramPresentationElement.isDiagramWindowActive()Z` | ❌ 不含 | ✅ 含 |
| `PresentationElement.getPropertyManager()` | ❌ 不含（diagram 副本也不含） | ✅ 含 |
| `DiagramPresentationElement.getPropertyManager()` | ✅（继承得到） | ✅ |
| `Project.getElementByID` / `SessionManager.createSession` | ✅ | ✅ |

2024x 下这些类**只有 `md_api.jar` 一个副本**，所以"编译用哪个、运行时就是哪个"，不存在歧义；2026x 引入了多副本，运行时以类路径顺序为准。**若运行时加载的是 core 副本，`cameo_auto_layout`、`cameo_get_shape_properties`、`cameo_set_shape_properties`、Relation Map 的窗口状态检查会抛 `NoSuchMethodError`。**

其他风险：

| 风险 | 概率 | 影响 | 缓解 |
|---|---|---|---|
| Relation Map `GraphSettings` 行为变化 / 原生 refresh 阻塞 EDT | 中 | 中 | 保持 refresh 显式调用；用 `cameo_verify_relation_map` 阈值兜底 |
| 2026x 同时装 SysML v2，SysML v1 profile 行为差异 | 低 | 中 | 冒烟首步就建 `Block`（依赖 SysML profile） |
| Groovy 5.0 与 2024x 版本语法差异 | 低 | 中 | 用 README 里那段最小 SessionManager 脚本自检 |
| `plugin.xml` 版本校验失败 → 插件根本不加载 | 低 | 高 | 改成 `2026x`；回滚=删目录 |
| 大图 `get_diagram_image` 超 token | 中 | 低 | `include_image=false` / `max_width` / JPEG |

---

## 6. 部署后冒烟清单（12 步，按风险排序）

每步失败时记录**异常类名**——`NoSuchMethodError` 会直接点名缺失方法，`NoClassDefFoundError` 点名缺失类，便于定点修补。

| # | 动作 | 通过判据 | 覆盖的风险 |
|---|---|---|---|
| 1 | `cameo_probe_bridge` → `cameo_status` → `cameo_get_capabilities` | `clientCompatible=true` | 版本/端口/插件加载 |
| 2 | `cameo_get_project` | 项目名/路径/`rootModelId` 非空 | 会话与项目就绪 |
| 3 | 建 `Block "SmokeTest"` → `cameo_get_element` → `cameo_delete_element` | 读回名称一致 | 元素工厂与写会话 |
| 4 | 建 BDD → `cameo_add_to_diagram` | 拿到 `presentationId` | 图创建/形状创建 |
| 5 | `cameo_get_shape_properties` / `cameo_set_shape_properties` | 写入后读回一致 | **`getPropertyManager` 副本歧义** |
| 6 | `cameo_auto_layout` | 返回成功 | **`layout(Z)Z` 副本歧义** |
| 7 | `cameo_get_diagram_image(include_image=false)` → `cameo_verify_diagram_visual` | 有尺寸、校验通过 | 导出与可视化校验 |
| 8 | `cameo_create_matrix(dependency)` → `cameo_get_matrix` → `cameo_verify_matrix_consistency` | 行列非空 | DependencyMatrix API |
| 9 | `cameo_create_relation_map` → `cameo_render_relation_map` → `cameo_verify_relation_map` | 图/设置可读 | Relation Map API |
| 10 | `cameo_create_element(StateMachine/State/Pseudostate)` → `Transition` → `cameo_set_transition_trigger` | trigger 读回一致 | 状态机语义 |
| 11 | `cameo_execute_macro`（最小 SessionManager 脚本） | 返回 success | **Groovy 5 JSR-223** |
| 12 | `cameo_export_requirements` → `cameo_preview_requirements_import` | 预览成功、无写入 | 导入导出闸门 |

> 第 3 步之后建议 `cameo_save_project` 前先确认模型是**一次性项目**，避免脏状态进主干。

---

## 7. 执行命令（可直接照跑）

**7.1 用 2024x 编译（本机可行的方式）**

```powershell
$javac = 'D:\PyCharm 2025.2.1.1\jbr\bin\javac.exe'     # JBR 21，支持 --release 17
$c24   = 'D:\Magic Cyber Systems Engineer'
$repo  = 'C:\Users\12958\Downloads\cameo-mcp-bridge-2.3.5\cameo-mcp-bridge-2.3.5'
# 依赖清单 = build.gradle 的 compileOnly + 三个插件 api jar（详见 compat-precheck\jars24）
$srcs  = Get-ChildItem "$repo\plugin\src\com" -Recurse -Filter *.java | % FullName
& $javac -encoding UTF-8 --release 17 -d .\classes -cp ((Get-ChildItem .\jars24\*.jar).FullName -join ';') @srcs
# 打包：用 Python zipfile 写 META-INF/MANIFEST.MF + 61 个 class，命名 cameo-mcp-bridge-2.3.5.jar
```

**7.2 改 `plugin.xml` 后部署**

```powershell
# 关 Cameo（javaw 进程）→ 拷到目标目录
Copy-Item .\plugin.xml, .\cameo-mcp-bridge-2.3.5.jar `
  'D:\MagicDraw2026\CEA2026xHF1\plugins\com.claude.cameo.bridge\' -Force
```

**7.3 回滚**

```powershell
Remove-Item 'D:\MagicDraw2026\CEA2026xHF1\plugins\com.claude.cameo.bridge' -Recurse -Force
```

**7.4 端口核对**：`bin\vm.options` 无 `-Dcameo.mcp.port` → 默认 `18740`，Python 侧 `CAMEO_BRIDGE_PORT` 保持默认即可。

---

## 8. 未覆盖 / 待确认

1. **2026x 是否有官方插件开发 SDK jar**（能提供 `ElementProjectImpl` 等）——若有一句话解决 B1。
2. **运行时类路径顺序**（`md_api.jar` vs `core-*.jar`）——决定 §5 首风险是否真实发生，只能靠冒烟。
3. 许可与授权状态（CEA 2026x 已能启动，日志无 license 报错，但未做授权合规确认）。
4. Report Wizard / Teamwork / DataHub / 仿真 等"probe-first"家族的真实可用性（本预检只验证了类与接口存在）。
5. Python 侧 2.3.5 的行为（未装依赖，未跑 pytest）。

---

## 9. 本次预检产出（可直接复用）

| 文件 | 用途 |
|---|---|
| `import_check.py` / `import-check-result.json` | 102 个 API 导入 × 717 jar 的类级解析结果 |
| `classdump.py` | 按 jar 列出类的方法表（用于比对 2024x/2026x） |
| `linkage_check.py` | 编译产物 412 个成员引用 × 2026x 的链接检查 |
| `impl_copy_check.py` / `check24.py` | 同一类多副本逐副本方法核对 |
| `cls-2024x/` | 2024x 基线编译产物（61 个 class），可直接打包成 jar |
| `jars24/` | 2024x 编译所需 17 个 jar（54 MB，已从含空格路径复制出来） |

> 结论复核只需重跑：`python .\import_check.py`、`python .\linkage_check.py`、`python .\impl_copy_check.py`。
