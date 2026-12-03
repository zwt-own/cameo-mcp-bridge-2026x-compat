# Cameo MCP Bridge — CATIA Magic 2026x compatibility patches

Patches that make [cameo-mcp-bridge](https://github.com/ajhcs/cameo-mcp-bridge) **2.3.5**
run against **CATIA Magic / Cameo Systems Modeler 2026x**, plus the verification evidence
behind them.

Developed and tested against `2026.0.0-99-55fec9c2` (Cameo Enterprise Architecture 2026x,
Eclipse Temurin 21.0.9). The upstream project targets 2024x.

## What breaks on 2026x

2026x loads presentation/model classes from `core-*.jar` and
`com.dassault_systemes.modeler.foundation.diagram-*.jar`, while `md_api.jar` keeps a wider
API. Methods that `md_api.jar` still declares are **absent from the class that actually
runs**:

| Call | 2026x runtime | Symptom |
|---|---|---|
| `DiagramPresentationElement.layout(boolean)` | absent | `NoSuchMethodError`, `cameo_auto_layout` fails |
| `DiagramPresentationElement.isDiagramWindowOpen/Active()` | absent | `NoSuchMethodError` |
| `PresentationElement.getPropertyManager()` | absent | request hangs until client timeout |
| `Stereotype.getAttribute()` | returns only `base_Class` | tagged values invisible to `cameo_get_specification` |

`NoSuchMethodError` is an `Error`, so the bridge's `catch (Exception)` never fired and the
HTTP exchange stayed open — observed as a **90 s hang** on
`GET /diagrams/{id}/shapes/{pid}/properties`.

## Patches

| # | File | Scope |
|---|---|---|
| 1 | `patches/0001-2026x-runtime-compatibility.patch` | `safe()` handler wrapper, `Throwable` handling in `EdtDispatcher`, new `RuntimeCompat` reflection helper, 16 call sites made version-tolerant |
| 2 | `patches/0002-2026x-tagged-values.patch` | read tagged values from `Element.getTaggedValue()` when `stereotype.getAttribute()` is unusable |
| 3 | `patches/0003-python-verification-tag-case.patch` | case-insensitive SysML tag lookup in `verification.py` |
| — | `patches/cameo-mcp-bridge-2.3.5-2026x-compat-all.patch` | all three in one file |

The three patches touch disjoint files, so order does not matter.

```bash
git clone https://github.com/ajhcs/cameo-mcp-bridge.git
cd cameo-mcp-bridge
git apply /path/to/patches/0001-2026x-runtime-compatibility.patch
git apply /path/to/patches/0002-2026x-tagged-values.patch
git apply /path/to/patches/0003-python-verification-tag-case.patch

# rebuild — the 2024x jars are the compile baseline; the 2026x install is not
# compile-complete (its md_api.jar references classes it does not ship)
cd plugin
./gradlew assemblePlugin -PcameoHome="/path/to/CatiaMagic"
```

`patches/PATCHES.md` contains commit-message-ready descriptions, per-patch rationale,
apply/rebuild instructions and caveats.

## Verification summary

Static: 717 jars / 232,024 classes, 102 API imports resolved; bytecode linkage 0 missing
references. Build: 62 classes compiled against 2024x jars, 0 errors.

Runtime, on a disposable SysML project:

| Endpoint | Before | After |
|---|---|---|
| `POST /diagrams/{id}/layout` | HTTP 500 `NoSuchMethodError` | 270 ms, `layoutApplied: true`, shape moved 425,425 → 28,49 |
| `GET /diagrams/{id}/shapes/{pid}/properties` | hung ≥ 90 s | 10 ms, real property list |
| `PUT .../properties` | same broken path | 143 ms, `set: true`, read-back confirmed |
| `cameo_get_specification` tagged values | empty | `"Id": "REQ-SL-002"` + statement text |
| `cameo_verify_requirement_quality` | `hasId/hasText = false` | all four checks `ok: true` |

Full end-to-end task (package → 3 blocks → requirement with Id/Text → 2 compositions +
1 satisfy → BDD with 4 shapes / 3 paths → auto-layout → visual verification → PNG export →
satisfy matrix → matrix consistency → requirement quality) passed after the patches.

![BDD produced during validation](evidence/E2E_SpeedLimiter_BDD.png)

## Caveats

- **Not re-tested on 2024x.** Every change tries the historical API first, so 2024x should
  behave as before, but no 2024x run was performed.
- `plugin/plugin.xml` still declares `version="2024x"` for the Diagram Table and Relation Map
  dependencies. It works on 2026x in practice; bumping those to `2026x` upstream is advisable.
- Auto-layout can overlap path labels on dense diagrams; model data is correct and
  `cameo_repair_label_positions` cleans it up.
- The patches are against tag `2.3.5`. They apply to the `master` branch as of that release.

## Documents

- [`patches/PATCHES.md`](patches/PATCHES.md) — patch details and commit messages
- [`docs/compatibility-precheck.zh.md`](docs/compatibility-precheck.zh.md) — static/compile analysis (zh)
- [`docs/smoke-test-results.zh.md`](docs/smoke-test-results.zh.md) — smoke matrix and patch rounds (zh)
- [`docs/end-to-end-validation.zh.md`](docs/end-to-end-validation.zh.md) — end-to-end run and defect reports (zh)

## License

The patches follow the upstream project's MIT license.
