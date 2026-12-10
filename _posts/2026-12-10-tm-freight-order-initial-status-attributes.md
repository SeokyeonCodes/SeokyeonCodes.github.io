---
title: "Set Initial Values for Custom Status Attributes on Freight Orders (TOR ROOT Determination)"
date: 2026-12-10 21:00:00 +0900
categories: [Freight Order, Enhancement]
tags: [bopf, determination, tor, status, abap, clean-core]
mermaid: true
lang: en
---

## Summary

If you add your own status attribute to a freight document (Freight Order, Freight Booking, Freight Unit) and want it to carry a default value the moment the document is created, the place to look is the initial-status logic of the **TOR ROOT node**:

| Item | Value |
| --- | --- |
| Business object | `/SCMTMS/TOR` |
| Node | `ROOT` |
| Determination | `DET_ROOT_AC` |
| Implementing class | `/SCMTMS/CL_TOR_D_ROOT_AC` |
| Method | `SET_INITIAL_STATUS_ATTRIBUTES` |

Standard TM sets its own status attributes (lifecycle, execution, planning, etc.) in this method. Putting your default next to SAP's keeps all "initial status" logic in one place, so the next person can find it.

> Before you enhance an SAP class directly, consider adding **your own determination** to the TOR ROOT node instead (see Option B below). It is easier to maintain and scores better on Clean Core.
{: .prompt-tip }

## Background: how TM sets initial values

In S/4HANA TM, freight documents are all instances of one BOPF business object, `/SCMTMS/TOR` ("Transportation Order"). Field values that should be filled automatically are set by **determinations**: small pieces of logic that BOPF calls when a trigger condition is met (for example, "after a ROOT instance is created").

```mermaid
flowchart LR
  A[User or program creates<br/>Freight Order] --> B[BOPF: create ROOT instance]
  B --> C{Determinations<br/>triggered on create}
  C --> D[DET_ROOT_AC<br/>/SCMTMS/CL_TOR_D_ROOT_AC]
  D --> E[SET_INITIAL_STATUS_ATTRIBUTES<br/>standard statuses]
  C --> F[Your determination<br/>ZCL_..._D_INIT_STATUS]
  E --> G[ROOT saved with<br/>initial status values]
  F --> G
```

A custom status field is usually added to the ROOT node through an append structure (or a custom field). It starts empty unless something fills it, which is why you need a determination.

## Step-by-step

### 1. Find the determination in the BOPF model

1. Start transaction `/BOBF/CONF_UI` (BOPF Configuration UI, display only).
2. Open business object `/SCMTMS/TOR` → node `ROOT` → **Determinations**.
3. Locate `DET_ROOT_AC` and check the implementing class `/SCMTMS/CL_TOR_D_ROOT_AC`.
4. Check the trigger conditions (create / update) and the determination time. Your default must be set under the same conditions, otherwise it may not run on creation.

> Exactly which trigger conditions `DET_ROOT_AC` uses can differ between releases. Check them in your own system before relying on them (verification needed).
{: .prompt-warning }

### 2. Option A: enhance `SET_INITIAL_STATUS_ATTRIBUTES`

The quickest route is an enhancement at the end of the standard method (an implicit enhancement, or a post-method exit).

1. Open class `/SCMTMS/CL_TOR_D_ROOT_AC` in `SE24` (or ADT).
2. Navigate to method `SET_INITIAL_STATUS_ATTRIBUTES`.
3. Create an enhancement implementation at the end of the method (or a post-exit).
4. Set your field only if it is still initial, so you never overwrite a value that a caller passed in.

The method's exact signature depends on the release, so the snippet below shows the idea rather than copy-paste code. Adapt the variable names to the real parameters of the method in your system.

```abap
" Inside the enhancement at the end of SET_INITIAL_STATUS_ATTRIBUTES
" <ls_root> stands for the ROOT line the standard code is working on
IF <ls_root>-zz_custom_status IS INITIAL.
  <ls_root>-zz_custom_status = zif_tm_status_c=>sc_custom_status-open.
ENDIF.
```

### 3. Option B: add your own determination (recommended)

Instead of changing SAP's class, add a determination to the ROOT node with the **BOPF Enhancement Workbench** (`/BOBF/CUST_UI`).

1. In `/BOBF/CUST_UI`, create an enhancement object for `/SCMTMS/TOR` (if you don't have one yet).
2. On node `ROOT`, create a new determination, e.g. `ZDET_ROOT_INIT_STATUS`.
3. Trigger condition: **Create** on ROOT. Pick a determination time that runs before the data is saved.
4. Implement a class that implements `/BOBF/IF_FRW_DETERMINATION`:

```abap
METHOD /bobf/if_frw_determination~execute.
  DATA lt_root TYPE /scmtms/t_tor_root_k.

  io_read->retrieve(
    EXPORTING iv_node = is_ctx-node_key
              it_key  = it_key
    IMPORTING et_data = lt_root ).

  LOOP AT lt_root REFERENCE INTO DATA(lr_root)
       WHERE zz_custom_status IS INITIAL.
    lr_root->zz_custom_status = zif_tm_status_c=>sc_custom_status-open.

    io_modify->update(
      iv_node           = is_ctx-node_key
      iv_key            = lr_root->key
      is_data           = lr_root
      it_changed_fields = VALUE #( ( |ZZ_CUSTOM_STATUS| ) ) ).
  ENDLOOP.
ENDMETHOD.
```

5. If your default only applies to some document types (e.g. only road freight orders), check `TOR_TYPE` or `TOR_CAT` before you set the value.

## Pitfalls

- **Don't overwrite.** Always check `IS INITIAL` first. Documents created by copy or by an interface may already carry a value.
- **Mind the document category.** `/SCMTMS/TOR` covers freight units, freight orders, freight bookings and more. Filter by `TOR_CAT` if your status only makes sense for some of them.
- **Order of determinations.** If your logic depends on standard statuses being set first, make your determination depend on `DET_ROOT_AC` (determination dependencies in the Enhancement Workbench).
- **Status vs. plain field.** If the "status" is really meant to drive actions or blocks, consider whether a standard status or a blocking reason already fits before adding a custom one.

## Clean Core view

| Approach | Clean Core level | Note |
| --- | --- | --- |
| Option A: implicit enhancement in SAP class | Level D (not recommended) | Implicit enhancements are listed by SAP as a non-recommended technique. Re-test after every upgrade. |
| Option B: own determination on `/SCMTMS/TOR` | Level C (estimate) | Uses SAP-internal BOPF objects that are not released APIs. Verification needed against your ATC clean core checks. |
| Custom field via Custom Fields app, filled by a released BAdI | Level A/B (if available) | Only possible where TM offers released extension points for the field. Check your release. |

The levels follow SAP's A–D clean core model described in [Extend SAP S/4HANA Cloud the right way (SAP News, 2025)](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/).

## References

- [Extend SAP S/4HANA Cloud the right way: clean and clear (SAP News)](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)
- SAP Help: *Business Object Processing Framework* (BOPF Enhancement Workbench)
