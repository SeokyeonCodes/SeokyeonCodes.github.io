---
title: "ERP–TM Integration: Where to Enhance Freight Unit Creation from Deliveries"
date: 2026-12-11 18:10:00 +0900
categories: [Integration, Enhancement]
tags: [integration, delivery, freight-unit, trq, badi, embedded-tm]
mermaid: true
lang: en
---

## Summary

In embedded S/4HANA TM, saving a logistics document (sales order, purchase order, delivery) triggers TM to create or update a transportation requirement and freight units. If you need to change what TM receives, these are the places to look:

| Class / BAdI | Method | Use it to |
| --- | --- | --- |
| `/SCMTMS/CL_(MM/SD/LE/EWM)_TM_INTEGRATION` | `EXECUTE_TM_UPDATE` | Entry point. Receives the document tables and starts FU creation/update. |
| `/SCMTMS/CL_LE_TM_MAP_TTRQ` | `EXECUTE_MAPPING` | Maps delivery data to the transient TRQ and creates/updates TRQ and FU. |
| `/SCMTMS/BADI_LI_BTD_CHG` | – | Change the delivery (BTD) input parameters before mapping. |
| `/SCMTMS/BADI_LOGINT_CHG_TTRQ` | – | Change the transient TRQ data at the end of mapping. |

Start with the two BAdIs. Use the classes only to understand the flow and find the right debug points.

## Background

When a delivery (DO) is saved, the integration class for its application (`LE` for deliveries, `SD` for sales, `MM` for purchasing, `EWM` for warehouse) collects the document data and hands it to TM. TM first builds a **transient TRQ** (an in-memory transportation request), then creates or updates the persistent TRQ and its **freight units (FU)**.

```mermaid
sequenceDiagram
  participant LE as Delivery save (LE)
  participant INT as /SCMTMS/CL_LE_TM_INTEGRATION<br/>EXECUTE_TM_UPDATE
  participant MAP as /SCMTMS/CL_LE_TM_MAP_TTRQ<br/>EXECUTE_MAPPING
  participant TM as TRQ / FU
  LE->>INT: Delivery tables
  INT->>INT: BAdI /SCMTMS/BADI_LI_BTD_CHG<br/>(change input)
  INT->>MAP: Map to transient TRQ
  MAP->>MAP: BAdI /SCMTMS/BADI_LOGINT_CHG_TTRQ<br/>(change transient TRQ)
  MAP->>TM: Create / update TRQ and FU
```

## Step-by-step: picking the right spot

1. **Is the input wrong or incomplete?** For example, you want to pass an extra delivery field or skip certain items. Implement `/SCMTMS/BADI_LI_BTD_CHG`. It runs inside `EXECUTE_TM_UPDATE`, before mapping.
2. **Is the mapping result wrong?** For example, a TRQ/FU field should be derived differently. Implement `/SCMTMS/BADI_LOGINT_CHG_TTRQ`. It runs at the very end of `EXECUTE_MAPPING`, so you see the fully mapped transient TRQ.
3. **Need to debug?** Set breakpoints in `EXECUTE_TM_UPDATE` and `EXECUTE_MAPPING` of the classes above, then save a delivery.
4. Implement BAdIs in `SE19` (or ADT), activate, and test with a delivery that creates a new FU and one that updates an existing FU.

## Pitfalls

- **Create vs. update.** The same BAdI runs for new and changed documents. Make sure your logic does not reset values on update that planners changed in TM.
- **Runs in the save of the source document.** Errors or long runtimes in your BAdI slow down or block saving the delivery. Keep the logic light and avoid commits.
- **Application-specific classes.** The table above describes the `LE` (delivery) case. For `SD`, `MM` or `EWM` the class names follow the same pattern; check which BAdIs are called there (verification needed).

## Clean Core view

| Approach | Clean Core level | Note |
| --- | --- | --- |
| Implementing `/SCMTMS/BADI_LI_BTD_CHG` / `/SCMTMS/BADI_LOGINT_CHG_TTRQ` | Level B or C (estimate) | Classic BAdIs, not released for ABAP Cloud. Check their release state in your system (verification needed). |
| Enhancing the integration classes directly | Level D | Implicit enhancements in SAP classes are not recommended. |

Levels follow SAP's A–D clean core model ([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)).

## References

- [SAP Transportation Management – SAP Help Portal](https://help.sap.com/docs/SAP_TRANSPORTATION_MANAGEMENT)
- [TM 9.x Enhancement Guide (PDF, SAP)](https://help.sap.com/doc/c7dab057b713442294901f1f7cbe069d/9.5.0/en-US/TM9xEnhancementGuide_2017.pdf)
