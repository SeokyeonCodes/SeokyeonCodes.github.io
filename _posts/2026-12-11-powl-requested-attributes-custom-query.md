---
title: "POWL: IT_REQUESTED_ATTRIBUTES Ignores User Column Changes in a Custom Query"
date: 2026-12-11 19:00:00 +0900
categories: [UI, POWL]
tags: [powl, troubleshooting, performance, configuration]
mermaid: true
lang: en
---

## Summary

**Symptom:** In a custom POWL query based on a TM standard worklist (for example freight orders), `IT_REQUESTED_ATTRIBUTES` in `DO_QUERY` always contains only the fields marked `VISIBLE = 'X'` in the feeder's `GET_FIELD_CATALOG`, no matter which columns the user shows.

**Cause:** The custom POWL type is not registered with **`READ_VISIBLE_COLUMNS`** (`readVisibleColumn`) in the component configuration `/SCMTMS/POWL_UI_COMP`.

**Fix:** Enhance the component configuration `/SCMTMS/POWL_UI_COMP`, add your custom POWL type, and tick `readVisibleColumn`.

## Background

In a standard POWL, the user can choose columns with the settings (gear) icon. POWL passes the columns currently displayed to the query class in `IT_REQUESTED_ATTRIBUTES` of `DO_QUERY`. A well-written query reads only those columns, which matters for performance on large worklists.

```mermaid
flowchart LR
  U[User changes columns<br/>gear icon] --> P[POWL UI]
  P --> C{"POWL type has<br/>READ_VISIBLE_COLUMNS = X?"}
  C -->|Yes| A["IT_REQUESTED_ATTRIBUTES<br/>= displayed columns"]
  C -->|No| B["IT_REQUESTED_ATTRIBUTES<br/>= VISIBLE='X' from field catalog"]
  A --> Q[DO_QUERY]
  B --> Q
```

## Step-by-step fix

1. In the running standard worklist, right-click and open the configuration of component configuration **`/SCMTMS/POWL_UI_COMP`** (or open it in the configuration editor).
2. Create an **enhancement** of the configuration (do not change SAP's configuration directly).
3. Add your **custom POWL type** to the list of POWL types.
4. Set the attribute **`readVisibleColumn`** for that type.
5. Save, then reopen the worklist, change columns, and check `IT_REQUESTED_ATTRIBUTES` in `DO_QUERY` again.

## How to verify in the debugger

- Class `CL_POWL_MODEL`, method `READ_CONFIG_PROPERTY` (around the place where the type list is read).
- Inspect `LR_TYPES_NODE->TABLE_REF`. It holds all POWL types registered in `/SCMTMS/POWL_UI_COMP` with attributes such as `POWL_TYPE` and `READ_VISBLE_COLUMNS` (note SAP's spelling).
- Your type must be in the list with the flag set to `X`.

## Result

| | `IT_REQUESTED_ATTRIBUTES` contains |
| --- | --- |
| Before | Fields with `VISIBLE = 'X'` in `GET_FIELD_CATALOG` |
| After | The columns the user actually displays |

## Pitfalls

- **Your query must use the parameter.** The setting only fills `IT_REQUESTED_ATTRIBUTES` correctly; if `DO_QUERY` ignores it and reads everything, nothing gets faster.
- **Hidden key fields.** Fields your logic needs (keys, fields used for actions) may not be displayed. Always add them yourself in `DO_QUERY`.
- The line numbers in `READ_CONFIG_PROPERTY` differ by release; search for the type node instead of a fixed line.

## Clean Core view

| Approach | Clean Core level | Note |
| --- | --- | --- |
| Configuration enhancement of `/SCMTMS/POWL_UI_COMP` | Configuration / Level B (estimate) | Web Dynpro configuration enhancement is the intended way to adapt UI configuration. |
| Custom POWL type and feeder | Level C (estimate) | Builds on TM-internal POWL feeder classes. |

Levels follow SAP's A–D clean core model ([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)).

## References

- [POWL: how to configure a custom TM query as a functional consultant (SAP Community)](https://community.sap.com/t5/supply-chain-management-blog-posts-by-members/powl-how-to-configure-a-custom-tm-query-as-a-functional-consultant/ba-p/14268633)
- [Enhancing BOPF queries in SAP TM: practical examples (LinkedIn)](https://www.linkedin.com/pulse/enhancing-bopf-queries-sap-tm-practical-examples-using-freight-rw74f)
