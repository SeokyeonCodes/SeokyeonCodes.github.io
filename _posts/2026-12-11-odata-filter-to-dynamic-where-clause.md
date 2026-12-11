---
title: "SAP Gateway OData: Turn UI5 Filter Conditions into a Dynamic WHERE Clause"
date: 2026-12-11 18:30:00 +0900
categories: [Integration, Interface]
tags: [odata, gateway, ui5, dynamic-where, abap]
mermaid: true
lang: en
---

## Summary

In a SEGW-based OData service, the filters a UI5 app sends (`$filter=...`) arrive in `GET_ENTITYSET` as select options per property. To use them in one dynamic `SELECT`, convert them to a WHERE clause:

1. Read the filter select options from `IO_TECH_REQUEST_CONTEXT->GET_FILTER( )`.
2. Copy each option into a `SEL_TABLE`-style line (table, field, sign, option, low, high).
3. Let a conversion function module build the WHERE lines.
4. Use the result in `SELECT ... WHERE (lt_where)`.

## Background

A UI5 smart filter bar or a list report can send any combination of filters. Writing an `IF` for every possible field does not scale. Gateway already parses `$filter` into ranges per property (`/IWBEP/S_MGW_SELECT_OPTION`), so all you need is a generic conversion to a dynamic WHERE.

```mermaid
flowchart LR
  UI["UI5 app<br/>$filter=Status eq 'A' and Plant eq '1000'"] --> GW[Gateway runtime]
  GW --> DPC[DPC_EXT GET_ENTITYSET<br/>io_tech_request_context]
  DPC --> F[get_filter → select options<br/>per property]
  F --> S[SEL_TABLE lines]
  S --> W[WHERE clause lines]
  W --> SQL["SELECT ... WHERE (lt_where)"]
```

## Step-by-step

### 1. Declare the helper method in the DPC_EXT class

```abap
METHODS build_where_clause
  IMPORTING
    io_tech_request_context TYPE REF TO /iwbep/if_mgw_req_entityset
    iv_tablename            TYPE tabname
  EXPORTING
    et_where                TYPE rsds_where_tab.
```

### 2. Implement it

```abap
METHOD build_where_clause.

  DATA lt_select_fields TYPE STANDARD TABLE OF sel_table.

  CLEAR et_where.

  DATA(lt_filter_so) = io_tech_request_context->get_filter( )->get_filter_select_options( ).
  IF lt_filter_so IS INITIAL.
    RETURN.
  ENDIF.

  LOOP AT lt_filter_so ASSIGNING FIELD-SYMBOL(<ls_filter_so>).
    LOOP AT <ls_filter_so>-select_options ASSIGNING FIELD-SYMBOL(<ls_so>).
      APPEND VALUE #( table  = iv_tablename
                      field  = <ls_filter_so>-property   " ABAP field name
                      sign   = <ls_so>-sign
                      option = <ls_so>-option
                      low    = <ls_so>-low
                      high   = <ls_so>-high ) TO lt_select_fields.
    ENDLOOP.
  ENDLOOP.

  CALL FUNCTION 'CONVERT_SELECT_INTO_WHERE'
    EXPORTING
      select_tablename = iv_tablename
    TABLES
      in_select_fields = lt_select_fields
      out_where_cond   = et_where.

ENDMETHOD.
```

### 3. Use it in `GET_ENTITYSET`

```abap
build_where_clause(
  EXPORTING io_tech_request_context = io_tech_request_context
            iv_tablename            = 'ZTM_MY_TABLE'
  IMPORTING et_where                = DATA(lt_where) ).

SELECT * FROM ztm_my_table
  WHERE (lt_where)
  INTO CORRESPONDING FIELDS OF TABLE @et_entityset.
```

## Pitfalls

- **Use the technical request context.** `IO_TECH_REQUEST_CONTEXT` gives ABAP field names in `property`. The non-technical filter gives the external (OData) property names, which will not match your table columns.
- **Property must be a column.** If the entity has calculated properties that are not in the table, remove them from the select options before conversion, or the SELECT will dump.
- **Interface of the FM.** Check the parameter and table types of the conversion function module in `SE37` in your release (verification needed). If it is not available, `CL_SHDB_SELTAB=>COMBINE_SELTABS` or Gateway's own `get_osql_where_clause_convert( )` on the technical request context are alternatives worth checking (verification needed).
- **SQL injection.** The values come from the client. A generated WHERE from select options is safe as long as you do not concatenate raw strings yourself.

## Clean Core view

| Approach | Clean Core level | Note |
| --- | --- | --- |
| SEGW service with dynamic WHERE (this post) | Level B (estimate) | Classic Gateway framework. |
| RAP / CDS-based OData service | Level A | Filters are pushed down to the database automatically; no hand-written WHERE needed. Prefer this for new apps. |

Levels follow SAP's A–D clean core model ([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)).
