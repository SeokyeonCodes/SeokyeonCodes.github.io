---
title: "FPM List UIBB Feeder: Field Catalog, GET_DATA, FLUSH and Cell Colors"
date: 2026-12-11 19:40:00 +0900
categories: [UI, FPM]
tags: [fpm, list-uibb, feeder-class, rtti, abap]
mermaid: true
lang: en
---

## Summary

A list UIBB feeder class (`IF_FPM_GUIBB_LIST`) has three methods that matter most. This post gives a reusable pattern for each:

| Method | What it does | Pattern |
| --- | --- | --- |
| `GET_DEFINITION` | Defines columns | Build the field catalog from a DDIC structure with RTTI |
| `GET_DATA` | Sends data to the UI | Keep data in `MT_DATA`, copy into `CT_DATA` only when it changed |
| `FLUSH` | Receives user changes | Apply `IT_CHANGE_LOG` generically with `ASSIGN COMPONENT` |

Plus: cell-by-cell colors with data element `WDUI_TABLE_CELL_DESIGN`.

## Background

FPM calls the feeder in a fixed cycle on every roundtrip: first `FLUSH` (user input from the screen into the feeder), then event processing, then `GET_DATA` (feeder data back to the screen). `GET_DEFINITION` runs once when the UIBB is built.

```mermaid
sequenceDiagram
  participant UI as List UIBB
  participant F as Feeder class
  UI->>F: GET_DEFINITION (once)
  F-->>UI: field catalog + field descriptions
  loop every roundtrip
    UI->>F: FLUSH (IT_CHANGE_LOG)
    F->>F: PROCESS_EVENT
    UI->>F: GET_DATA (CT_DATA)
    F-->>UI: changed data, EV_DATA_CHANGED
  end
```

Keep two attributes in the feeder class:

```abap
DATA: mt_data TYPE ztm_t_my_list_line,   " your table type (what the list shows)
      mr_data TYPE REF TO data.          " the UI copy, typed like CT_DATA
```

## Recipe 1: field catalog from a DDIC structure (`GET_DEFINITION`)

```abap
METHOD if_fpm_guibb_list~get_definition.

  DATA(lo_struct) = CAST cl_abap_structdescr(
                      cl_abap_structdescr=>describe_by_name( 'ZTM_S_MY_LIST_LINE' ) ).

  " DDIC field list, e.g. for labels or F4 later
  lo_struct->get_ddic_field_list(
    RECEIVING  p_field_list = mt_output_ddfields
    EXCEPTIONS OTHERS       = 1 ).

  eo_field_catalog = cl_abap_tabledescr=>create( lo_struct ).

  LOOP AT lo_struct->get_included_view( ) ASSIGNING FIELD-SYMBOL(<ls_comp>).
    APPEND INITIAL LINE TO et_field_description ASSIGNING FIELD-SYMBOL(<ls_descr>).
    <ls_descr>-name              = <ls_comp>-name.
    <ls_descr>-width             = set_column_width( <ls_comp>-name ).   " your own rule
    <ls_descr>-read_only         = is_read_only( <ls_comp>-name ).       " your own rule
    <ls_descr>-allow_aggregation = abap_true.
    <ls_descr>-allow_filter      = abap_true.
    <ls_descr>-allow_sort        = abap_true.
  ENDLOOP.

  es_options-raise_event_on_filter_sel_chg = abap_true.

ENDMETHOD.
```

`GET_INCLUDED_VIEW` flattens `.INCLUDE` structures, so included fields become normal columns.

## Recipe 2: send data only when it changed (`GET_DATA`)

```abap
METHOD if_fpm_guibb_list~get_data.

  IF mr_data IS NOT BOUND.
    CREATE DATA mr_data LIKE ct_data.
  ENDIF.

  ASSIGN mr_data->* TO FIELD-SYMBOL(<lt_ui_data>).
  <lt_ui_data> = CORRESPONDING #( mt_data ).

  IF ct_data <> <lt_ui_data>.
    ct_data         = <lt_ui_data>.
    ev_data_changed = abap_true.
  ENDIF.

ENDMETHOD.
```

`CT_DATA` has a generated type (your structure plus technical fields). `CREATE DATA ... LIKE ct_data` gives you a compatible copy, so `CORRESPONDING` works without knowing that type. Setting `EV_DATA_CHANGED` only on real changes saves rendering time.

## Recipe 3: apply user changes generically (`FLUSH`)

```abap
METHOD if_fpm_guibb_list~flush.

  FIELD-SYMBOLS: <lt_data> TYPE INDEX TABLE,
                 <ls_data> TYPE any,
                 <lv_old>  TYPE data,
                 <lv_new>  TYPE data.

  CHECK mr_data IS BOUND.
  ASSIGN mr_data->* TO <lt_data>.

  LOOP AT it_change_log ASSIGNING FIELD-SYMBOL(<ls_change>).
    READ TABLE <lt_data> INDEX <ls_change>-line_index ASSIGNING <ls_data>.
    CHECK sy-subrc = 0.
    ASSIGN <ls_change>-new_value->* TO <lv_new>.
    CHECK sy-subrc = 0.
    ASSIGN COMPONENT <ls_change>-name OF STRUCTURE <ls_data> TO <lv_old>.
    CHECK sy-subrc = 0.
    <lv_old> = <lv_new>.
  ENDLOOP.

  " keep the business copy in sync
  mt_data = CORRESPONDING #( <lt_data> ).

ENDMETHOD.
```

## Recipe 4: color individual cells

1. Add a field of type **`WDUI_TABLE_CELL_DESIGN`** to your list structure, for example `STATUS_DESIGN`.
2. In `GET_DEFINITION`, link the column to it: set `CELL_DESIGN_REF = 'STATUS_DESIGN'` in the field description of the column to be colored (verification needed: check the field name in `FPMGB_S_LISTFIELD_DESCR` for your release).
3. In `GET_DATA`, fill `STATUS_DESIGN` per line with a value of the domain, for example a "badvalue" or "goodvalue" design.

A walkthrough with screenshots: [FPM OVP application – cell coloring in list UIBB (sapcodes)](https://sapcodes.com/2016/03/11/fpm-ovp-application-cell-coloring-in-list-uibb/).

## Pitfalls

- **Line index after sorting/filtering.** `LINE_INDEX` in the change log refers to the feeder's table as last sent in `GET_DATA`. Do not re-sort `MT_DATA` between `GET_DATA` and the next `FLUSH`.
- **Type conversion in FLUSH.** `<lv_old> = <lv_new>` converts types. Validate input (dates, amounts) before writing it into business data.
- **Do not set `EV_DATA_CHANGED` always.** It forces the UI to re-render the whole list on every roundtrip.

## Clean Core view

| Approach | Clean Core level | Note |
| --- | --- | --- |
| Custom FPM list feeder | Level B (estimate) | Classic FPM framework interfaces. |
| Fiori elements / RAP list | Level A | Preferred for new UIs. |

Levels follow SAP's A–D clean core model ([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)).

## References

- [Guideline – BOPF & FBI (SAP Help)](https://help.sap.com/docs/SAP_BS_Foundation/69204b1f7ed84d40989e2368811f052d/d5f4a367c06d4065b53d5366d6e66c93.html)
- [FPM OVP application – cell coloring in list UIBB (sapcodes)](https://sapcodes.com/2016/03/11/fpm-ovp-application-cell-coloring-in-list-uibb/)
