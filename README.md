# ISM to MITRE ATT&CK Mapping

A control-to-technique mapping between the Australian Signals Directorate (ASD) **Information Security Manual (ISM)** — June 2026 release — and the **MITRE ATT&CK Enterprise Matrix v16**.
This crosswalk aims to bridge the gap between cyber assurance teams, CTI and SOC by utilising the taxonomy provided by MITRE ATT&CK.
Claude was used in the production of the data analysis within the Companion Guide, this README, but not the mapping. That was peformed manually over about 2-3 months worth of weekends.

See [here](https://attack.mitre.org/resources/) to learn more about ATT&CK.

Published by Nick Kelly under [CC BY-NC-SA 4.0](LICENSE).

---

## What this is

This workbook expresses every ISM control as a relationship chain to the ATT&CK techniques I've assessed the control mitigates. NOTE: There are many sub-techniques a control may mitigate.

```
ISM Control → implements/supports → ATT&CK Mitigation → mitigates → ATT&CK Technique → belongs to → ATT&CK Tactic
```

That means it can answer two questions:

- **Forward** — *"Which adversary techniques does this ISM control help prevent?"*
- **Reverse** — *"Which ISM controls should I prioritise to address this ATT&CK technique?"*

**At a glance:**

| Metric | Value |
|---|---|
| ISM release covered | June 2026 |
| ATT&CK matrix | Enterprise v16 |
| Total mapping rows | 1,988 |
| Unique ISM controls | 1,101 |
| Controls with an ATT&CK mapping | 449 (40.8%) |
| Controls with no direct/indirect mapping | 686 (59.2%) |

## Scope boundaries

- Covers **ISM controls only** — Essential Eight maturity levels, PSPF obligations, and agency-specific security plans are out of scope.
- Uses the **ATT&CK Enterprise Matrix**; ICS, Mobile, and Cloud matrices are not included.
- Mappings reflect **adversary-facing** controls. Controls that are purely administrative or physical are marked as having no applicable ATT&CK mapping. Most people (I think) would agree this is expected, not a data gap (see [Key findings](#key-findings) below).
- **Sub-techniques** are used wherever control specificity supports it (e.g. `T1110.002` Password Cracking rather than the parent `T1110` Brute Force).

## Who this is for

- Assessors preparing threat coverage analysis for system authorisations
- CISOs wanting to understand residual adversary technique exposure based on risk accepted controls
- Assessing controls likely to have the most impact in context of an organisations risk profile
- Security architects mapping control baselines to threat models

## File structure

| File | Description |
|---|---|
| `ISM_MITRE_Mapping_June2026_v2.xlsx` | The mapping workbook (single sheet: **Mapping- June 2026**) |
| `ISM_ATTnCK_Companion_Guide.docx` | Full methodology, statistics, and analyst decision framework |
| `README.md` | This file |
| `LICENSE` | CC BY-NC-SA 4.0 |

## Workbook columns

| Column | Description |
|---|---|
| `tactics` | ATT&CK tactic the mapped technique belongs to (e.g. *Impact*, *Defense Evasion*). `No direct or indirect mapping` where none applies. |
| `technique` | ATT&CK technique ID (e.g. `T1485`). |
| `Guideline` | ISM guideline section the control belongs to (one of 22 sections). |
| `ISM Control` | ISM control ID (e.g. `ISM-0917`). |
| `Topic` | ISM control topic/sub-heading. |
| `Description` | Full text of the ISM control. |
| `Mitigation Type` | Whether the ISM control maps `Direct`-ly to an ATT&CK mitigation, or has `No direct or indirect mapping`. |
| `Mitigation ID` | ATT&CK mitigation ID (e.g. `M1053`). |
| `Mitigation Name` | ATT&CK mitigation name (e.g. *Data Backup*). |
| `source type` / `target type` | Node types in the relationship chain (`mitigation`, `technique`). |
| `mapping type` | Relationship type — almost always `mitigates` where a mapping exists. |
| `ATT&CK Technique` | Technique name matching the `technique` ID. |
| `Mitigation Description` | ATT&CK's own description of how the mitigation addresses the technique. |
| `matched_mitigations` / `matched_mitigations_str` | Internal working columns from the mapping build process — safe to ignore for analysis. |

**Reading a row:** one ISM control can appear on **multiple rows** if it maps to several ATT&CK mitigations/techniques. Controls with no adversary-facing equivalent appear on a **single row** with `No direct or indirect mapping` throughout the mapping columns.

## How to use it

### 1. Forward lookup — "what does this control protect against?"
Filter `ISM Control` for the control ID you care about (e.g. `ISM-1490`). Read across the resulting rows to see every ATT&CK technique and mitigation it touches.

### 2. Reverse lookup — "what should I prioritise to cover this technique?"
Filter `technique` for the ATT&CK ID (e.g. `T1110.002`). The `ISM Control` column lists every control that contributes to mitigating it.

### 3. Coverage analysis by guideline section
Pivot on `Guideline` vs. `tactics`/`technique` (excluding `No direct or indirect mapping` rows) to see which ISM sections deliver the most ATT&CK coverage. Useful for prioritising uplift work or IRAP assessment focus.

### 4. Gap analysis by tactic
Pivot on `tactics` to see which ATT&CK tactics are under-addressed by the ISM. Use this to identify where compensating or supplementary controls (outside ISM scope) may be warranted.

### 5. Excluding governance-only controls
To isolate only the controls with adversary-facing relevance, filter out rows where `Mitigation Type` = `No direct or indirect mapping`. The remaining rows are your technical/adversary-facing control subset.

## Key findings

*(Full detail and supporting tables in the companion guide.)*

- **The ISM is predominantly a governance framework.** Only 40.8% of controls (449 of 1,101) map to an ATT&CK technique — the rest address risk management, documentation, physical, and policy activities with no direct adversary-technique equivalent. IRAP assessment effort does not correlate linearly with threat-reduction value.
- **System Hardening delivers disproportionate coverage** — 123 unique ATT&CK techniques, nearly 4x the next-highest section (Software Development, 31). Application control (`ISM-1490`, `ISM-0843`) alone maps to 80 and 76 unique techniques respectively.
- **Defense Evasion is the most heavily addressed tactic** (43 techniques), driven by application control, hardening baselines, audit logging, and code signing. Discovery and Reconnaissance (2 techniques each) are comparatively under-addressed, as these stages are difficult to prevent through endpoint/network controls alone.
- **Resource Development has zero ISM coverage** — a structural gap, not an oversight. The ISM is a defensive framework and doesn't extend into threat intelligence or offensive countermeasures.

## Methodology summary

Each ISM control was assessed against the ATT&CK Enterprise Matrix and assigned:
- A **Direct** mapping where an ATT&CK mitigation clearly corresponds to the control's intent, or
- **No direct or indirect mapping** where the control is governance, physical, or policy in nature with no adversary-technique equivalent.

Full methodology, the repeatable analyst decision framework for mapping future ISM releases, and detailed statistics (coverage by guideline section, tactic coverage, top mitigations referenced) are in `ISM_ATTnCK_Companion_Guide.docx`.

## Maintenance

The ISM is updated quarterly by ASD. When a new release is published:
1. Diff the new ISM control set against this workbook's `ISM Control` list to identify new, changed, or retired controls.
2. Apply the decision framework in the companion guide to map new controls.
3. Update the version number and statistics in both the workbook and this README.

## License

Released under [CC BY-NC-SA 4.0](LICENSE) — you may share and adapt this material for non-commercial purposes with attribution to Strategic Cyber, under the same license.

## Disclaimer

This mapping is provided for analytical and threat-coverage awareness purposes only. It does not constitute formal IRAP assessment advice and should not be treated as a substitute for a control-by-control security assessment against the current ISM release.
