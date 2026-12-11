---
title: "FPM Search UIBB: Map Search Criteria to Range Tables Dynamically"
date: 2026-12-11 19:20:00 +0900
categories: [UI, FPM]
tags: [fpm, search-uibb, range, dynamic-programming, abap]
mermaid: true
lang: en
---

## Summary

In an FPM search feeder, the search criteria arrive as one table (`IT_FPM_SEARCH_CRITERIA`). Instead of writing a `CASE` per field, declare one range table per search attribute named `RANGE_<ATTRIBUTE>`, and fill them all in one loop with `IO_SEARCH_CONVERSION`:

1. `CREATE_ABAP_RANGE_REF` creates a range table that fits the attribute.
2. `FPM_ATTRIBUTE_INTO_ABAP_RANGE` fills it from the user's input.
3. `ASSIGN (name)` finds your `RANGE_<ATTRIBUTE>` variable and copies the result into it.

Your SELECT then simply uses `WHERE field IN @range_field`.

## Background

FPM's search component (`IF_FPM_GUIBB_SEARCH`) passes the user's search input in a generic form, because the search UIBB can have any number of fields with any operators (equals, between, contains...). `IO_SEARCH_CONVERSION` (`IF_FPM_GUIBB_SEARCH_CONVERSION`) converts that into ordinary ABAP range tables.

```mermaid
flowchart LR
  U[User input in<br/>Search UIBB] --> C[IT_FPM_SEARCH_CRITERIA]
  C --> L{LOOP per attribute}
  L --> R1[create_abap_range_ref]
  R1 --> R2[fpm_attribute_into_abap_range]
  R2 --> A["ASSIGN (RANGE_ + attribute)"]
  A --> V["RANGE_TOR_ID, RANGE_TOR_TYPE, ..."]
  V --> S[SELECT ... WHERE ... IN @range]
```

## Step-by-step

### 1. Declare one range per search attribute

The names must be `RANGE_` + the attribute name exactly as configured in the search UIBB (upper case).

```abap
DATA: range_tor_id   TYPE RANGE OF /scmtms/tor_id,
      range_tor_type TYPE RANGE OF /scmtms/tor_type,
      range_created_on TYPE RANGE OF dats.
```

If you declare them as class attributes, use `me->(name)` style names or assign with the full component name (see pitfalls).

### 2. Convert and assign in one loop

```abap
DATA: lr_range    TYPE REF TO data,
      lv_variable TYPE string.

LOOP AT it_fpm_search_criteria ASSIGNING FIELD-SYMBOL(<ls_crit>).

  io_search_conversion->create_abap_range_ref(
    EXPORTING iv_search_attribute = <ls_crit>-search_attribute
    IMPORTING er_range_tab_ref    = lr_range ).

  io_search_conversion->fpm_attribute_into_abap_range(
    EXPORTING iv_search_attribute = <ls_crit>-search_attribute
    IMPORTING et_range_tab_ref    = lr_range ).

  ASSIGN lr_range->* TO FIELD-SYMBOL(<lt_range>).

  lv_variable = `RANGE_` && <ls_crit>-search_attribute.   " name of the target range
  ASSIGN (lv_variable) TO FIELD-SYMBOL(<lt_target>).
  CHECK sy-subrc = 0.          " no variable declared for this attribute → skip

  <lt_target> = <lt_range>.

ENDLOOP.
```

### 3. Use the ranges

```abap
SELECT db_key, tor_id, tor_type
  FROM /scmtms/d_torrot
  WHERE tor_id   IN @range_tor_id
    AND tor_type IN @range_tor_type
  INTO TABLE @DATA(lt_result).
```

## Pitfalls

- **Same name, same type.** The target range must be compatible with the range created by FPM. Use the same data element as the search attribute's field.
- **Local vs. attribute.** `ASSIGN (name)` finds local variables of the current method and attributes of the class. If it fails, try `ASSIGN me->(name)` for instance attributes.
- **Multiple criteria for one attribute.** If the user enters the same attribute twice, the loop processes it twice. The second conversion already contains all values, so the result is the same, but you can `DELETE ADJACENT DUPLICATES ... COMPARING search_attribute` first to save work.
- **Typo in variable name** is silently skipped because of `CHECK sy-subrc = 0`. Log missing variables during development.

## Clean Core view

| Approach | Clean Core level | Note |
| --- | --- | --- |
| FPM search feeder with `IF_FPM_GUIBB_SEARCH_CONVERSION` | Level B (estimate) | Classic FPM framework API. |
| Fiori elements with CDS-based filters | Level A | Filter handling is generated; no feeder code needed. |

Levels follow SAP's A–D clean core model ([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)).

## References

- [Guideline – BOPF & FBI (SAP Help)](https://help.sap.com/docs/SAP_BS_Foundation/69204b1f7ed84d40989e2368811f052d/d5f4a367c06d4065b53d5366d6e66c93.html)
