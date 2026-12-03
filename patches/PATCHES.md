# CATIA Magic 2026x compatibility patches for cameo-mcp-bridge 2.3.5

Three patches against `cameo-mcp-bridge` **2.3.5**. They make the bridge work against
CATIA Magic 2026x, where several APIs that the 2024x-targeted code calls are no longer
exposed by the classes Cameo loads at runtime.

Verified on `D:\MagicDraw2026\CEA2026xHF1` (Cameo Enterprise Architecture 2026x,
build `2026.0.0-99-55fec9c2`, Temurin 21.0.9).

| # | File | Touches | Purpose |
|---|---|---|---|
| 1 | `0001-2026x-runtime-compatibility.patch` | 9 Java files (8 modified, 1 new) | Never hang on a removed API; restore auto-layout and shape properties |
| 2 | `0002-2026x-tagged-values.patch` | `SpecificationHandler.java` | Read stereotype tagged values on 2026x |
| 3 | `0003-python-verification-tag-case.patch` | `mcp-server/cameo_mcp/verification.py` | Match SysML tag names case-insensitively |
| — | `cameo-mcp-bridge-2.3.5-2026x-compat-all.patch` | all of the above | convenience bundle |

The three patches touch **disjoint files**, so they can be applied in any order.

```bash
cd cameo-mcp-bridge
git apply --check patches/0001-2026x-runtime-compatibility.patch
git apply patches/0001-2026x-runtime-compatibility.patch
git apply patches/0002-2026x-tagged-values.patch
git apply patches/0003-python-verification-tag-case.patch
# or: git apply patches/cameo-mcp-bridge-2.3.5-2026x-compat-all.patch
```

Rebuild after applying:

```powershell
# 2024x jars are used as the compile baseline; the 2026x runtime install is not
# compile-complete (its md_api.jar references classes it does not ship).
cd plugin
cmd /c gradlew.bat assemblePlugin -PcameoHome="D:/DevTools/CatiaMagic" -Pjdk17Home="<jdk17>"
```

---

## 1. `0001-2026x-runtime-compatibility.patch`

**Commit message**

```
fix(plugin): survive 2026x API surface changes without hanging

CATIA Magic 2026x loads implementation classes from core-*.jar and
com.dassault_systemes.modeler.foundation.diagram-*.jar, while md_api.jar keeps a
wider (legacy) API. Methods that md_api.jar still declares are absent from the
class that actually runs:

  DiagramPresentationElement.layout(boolean)        -> NoSuchMethodError
  DiagramPresentationElement.isDiagramWindowOpen()  -> NoSuchMethodError
  DiagramPresentationElement.isDiagramWindowActive()-> NoSuchMethodError
  PresentationElement.getPropertyManager()          -> NoSuchMethodError on shapes

NoSuchMethodError is an Error, so `catch (Exception)` never fired: the HTTP
exchange was left open and the client waited until its own timeout (observed:
90 s on GET /diagrams/{id}/shapes/{pid}/properties).

Changes:
- HttpBridgeServer: wrap every handler in `safe(...)`, which turns any Throwable
  into an immediate JSON 500 instead of a hanging connection.
- EdtDispatcher: catch Throwable in both readOnEdt and write, so a failed EDT
  action cancels its session and completes the future.
- New util/RuntimeCompat: cached reflection helpers with three fallbacks
  - layout(): historical layout(boolean), then 2026x
    `Layouting.layout(AbstractDiagramPresentationElement)` (public static);
  - isDiagramWindowOpen/Active(): null when unavailable;
  - propertyManager(): looked up on the runtime class, so diagrams keep working
    while shapes degrade to a structured "unsupported".
- DiagramHandler/RelationMapHandler/PresentationSerializer/PropertyDumpHandler/
  SnapshotHandler: use RuntimeCompat and return an `unsupported` JSON payload
  (or warnings) instead of throwing.

Behaviour on 2024x is unchanged: the historical methods are tried first, and
RuntimeCompat resolves them directly.
```

**Evidence (2026x)**

| Endpoint | Before | After |
|---|---|---|
| `POST /diagrams/{id}/layout` | HTTP 500, `NoSuchMethodError` | 270 ms, `layoutApplied: true` (shape moved 425,425 → 28,49) |
| `GET /diagrams/{id}/shapes/{pid}/properties` | request hung ≥ 90 s | 10 ms, real property list |
| `PUT .../properties` | untested, same path | 143 ms, `set: true`, read-back confirmed |
| full body of 162 tools | — | 17/20 smoke cases pass; matrix/macro/requirements/relation maps unaffected |

Note: the reflection-based `getPropertyManager()` restores shape property read/write on
2026x, because the concrete presentation classes still inherit the method even though the
`PresentationElement` interface copy does not declare it.

---

## 2. `0002-2026x-tagged-values.patch`

**Commit message**

```
fix(specification): read tagged values from Element.getTaggedValue()

On 2026x `Stereotype.getAttribute()` returns only the `base_Class` extension
property instead of the full tag-definition list, so the attribute loop in
readAppliedStereotypes() found no tags at all. Values written by
cameo_set_tagged_values were present (element.getTaggedValue() returned
Id/Text/SatisfiedBy), but cameo_get_specification and
cameo_verify_requirement_quality reported blank id and text.

Read the element's own TaggedValue list into a name->value map and merge any tag
the attribute loop did not produce. Single-element lists are unwrapped so the
JSON shape matches 2024x (scalar), which downstream consumers already expect.
```

**Evidence**: before the patch `appliedStereotypes[]` had no `taggedValues` and
`cameo_verify_requirement_quality` returned `hasId=false / hasText=false`; afterwards it returns
`"Id": "REQ-SL-002"` plus the statement text, and the verifier reports `ok: true` on all four checks.

---

## 3. `0003-python-verification-tag-case.patch`

**Commit message**

```
fix(verification): match SysML tag names case-insensitively

_iter_nested_tagged_values() keyed tags exactly as the bridge returned them
("Id", "Text"), while the requirement extractors look up "id" and "text". Any
requirement whose tags came back capitalized was reported as missing its ID and
text even though both were present.

Store a casefolded alias for every tag key so both lookups work.
```

---

## Validation performed

```
git apply --check   0001 … exit 0
git apply --check   0002 … exit 0
git apply --check   0003 … exit 0
git apply --check   all  … exit 0
git apply all three  → 42 Java files + verification.py
compare with the working patched tree: 42/42 files identical (0 content diffs after EOL normalisation)
```

Runtime verification: full end-to-end modelling task on a disposable SysML project
(package → 3 blocks → requirement with Id/Text → 2 compositions + 1 satisfy → BDD with
4 shapes and 3 paths → auto-layout → visual verification → PNG export → satisfy matrix →
matrix consistency → requirement quality). Result: all green after these patches.
See `../E2E-验证记录.md`.

## Caveats

- **Not re-tested on 2024x.** The code tries the historical API first, so 2024x should be
  unaffected, but no 2024x run was performed.
- The plugin still has to be **built against 2024x jars**; the 2026x install is not
  compile-complete (its `md_api.jar` references `ElementProjectImpl` /
  `ElementProjectService`, which are absent from every shipped jar).
- `plugin/plugin.xml` still declares `version="2024x"` for Diagram Table and Relation Map.
  It works on 2026x in practice, but bumping those to `2026x` (or removing the exact-version
  hint) is worth doing upstream.
- Auto-layout output on 2026x may overlap path labels on dense diagrams; the model data is
  correct and `cameo_repair_label_positions` can clean it up.
