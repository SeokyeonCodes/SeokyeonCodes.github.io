---
title: "POWL: Open with a Specific Query Tab and Layout View per App Tile"
date: 2026-12-11 18:50:00 +0900
categories: [UI, POWL]
tags: [powl, fpm, fiori-tile, enhancement, abap]
mermaid: true
lang: en
---

## Summary

One TM worklist is often launched from several Fiori tiles ("Open freight orders", "Freight orders to settle", ...). Each tile should land on a different **query tab** and a different **layout view**, even if the user already has a default tab. Two enhancements do this, both driven by a URL parameter that names the tile (here `APPTILEFROM`):

| Goal | Class | Method | Enhancement type |
| --- | --- | --- | --- |
| Pick the query tab | `CL_POWL_MODEL` | `INITIALIZE` (and `SET_CURRENT_QUERY`) | Overwrite exit (copy of standard + your lines) |
| Pick the layout view | `CL_POWL_TABLE_HELPER` | `GET_ALV_CONFIG` | Post-exit |

## Background

POWL remembers the last or default query per user, and each query can have personalized layout views stored in the Web Dynpro configuration tables. Without enhancement, every tile opens the worklist on whatever the user saw last.

```mermaid
flowchart TD
  T1["Tile A<br/>APPTILEFROM=TILE_A"] --> P["/SCMTMS/WDA_POWL_OVP"]
  T2["Tile B<br/>APPTILEFROM=TILE_B"] --> P
  P --> I[CL_POWL_MODEL→INITIALIZE<br/>overwrite exit]
  I -->|mapping table: tile → POWL type| Q[Select admin query<br/>of that type as current tab]
  P --> G[CL_POWL_TABLE_HELPER→GET_ALV_CONFIG<br/>post-exit]
  G -->|tile → view name| V[Apply user's saved view]
```

## Step-by-step

### 1. Pass the tile name in the URL

Add a parameter to each tile's target mapping, for example `APPTILEFROM=TILE_A`. Inside POWL you read it from the FPM application parameters (see step 3).

### 2. Maintain a mapping table

Create a small Z-table that maps `APP_TILE_ID` → `POWL_TYPE` (and, if you like, the view description to use). This keeps the tile logic configurable instead of hard-coded.

### 3. Helper: which POWL type belongs to this tile?

Add a method (for example to a helper class or as an enhancement method):

```abap
METHOD get_powltype_by_apptile.  " RETURNING rv_type TYPE powl_type_ty
  CONSTANTS c_key TYPE string VALUE 'APPTILEFROM'.
  DATA lv_tile TYPE string.

  cl_fpm_factory=>get_instance( )->mo_app_parameter->get_value(
    EXPORTING iv_key   = c_key
    IMPORTING ev_value = lv_tile ).

  IF lv_tile IS INITIAL.
    RETURN.             " not started from a mapped tile
  ENDIF.

  SELECT SINGLE powl_type
    FROM ztm_powl_tile_map
    WHERE app_tile_id = @lv_tile
    INTO @rv_type.
ENDMETHOD.
```

### 4. Default query tab: enhance `CL_POWL_MODEL→INITIALIZE`

1. Create an **overwrite exit** for `INITIALIZE` and copy the standard code into it.
2. At the point where the standard code decides the current query (`l_query_id`), add:

```abap
READ TABLE core_object->mt_visible_queries INTO DATA(ls_query)
     WITH KEY type  = get_powltype_by_apptile( )
              admin = abap_true
     TRANSPORTING query.
IF sy-subrc = 0.
  l_query_id = ls_query-query.
ENDIF.
```

The exact line in the standard method depends on the release; place it after the standard default has been determined and before the query is set as current. Check `SET_CURRENT_QUERY` as well, since it can override your choice later (verification needed for your release).

### 5. Default layout view: post-exit on `CL_POWL_TABLE_HELPER→GET_ALV_CONFIG`

In the post-exit, change the returned configuration, then call `GET_CONFIG_DATA` so the view is actually applied:

```abap
" Post-exit of GET_ALV_CONFIG
NEW zcl_tm_powl_enh( )->set_default_view(
  EXPORTING it_view_info = core_object->mt_view_info
  CHANGING  c_config     = r_config ).

" Needed so the changed view becomes active (same as standard code)
DATA(ls_config_out) = core_object->mr_alv_ifc->get_config_data( r_config ).
```

```abap
METHOD set_default_view.
  CONSTANTS: c_key            TYPE string VALUE 'APPTILEFROM',
             c_std_config_var TYPE string VALUE '_/_PER'.   " standard personal variant
  DATA lv_tile TYPE string.

  cl_fpm_factory=>get_instance( )->mo_app_parameter->get_value(
    EXPORTING iv_key = c_key  IMPORTING ev_value = lv_tile ).

  CHECK lv_tile IS NOT INITIAL
    AND it_view_info IS NOT INITIAL
    AND it_view_info[ 1 ]-view-config_var = c_std_config_var.

  DATA(lv_config_id) = it_view_info[ 1 ]-view-config_id.

  " Views the user has saved for this configuration
  SELECT config_id, config_type, config_var, description
    FROM wdy_conf_usert
    WHERE wduser     = '*'
      AND user_id    = 'A'
      AND config_id  = @lv_config_id
      AND config_var <> @c_std_config_var
    INTO TABLE @DATA(lt_views).
  CHECK lt_views IS NOT INITIAL.

  " Which view name belongs to this tile (from your mapping table)
  SELECT SINGLE view_description FROM ztm_powl_tile_map
    WHERE app_tile_id = @lv_tile
    INTO @DATA(lv_view_name).

  READ TABLE lt_views INTO DATA(ls_view) WITH KEY description = lv_view_name.
  IF sy-subrc = 0.
    CLEAR c_config-view.
    MOVE-CORRESPONDING ls_view TO c_config-view.
  ENDIF.
ENDMETHOD.
```

## Pitfalls

- **Overwrite exits copy SAP code.** After every support package, compare your copy with the new standard `INITIALIZE`. This is the riskiest part of the solution.
- **Only admin queries.** The example only selects admin queries (`admin = abap_true`) so every user has the same tab. User-defined queries have user-specific IDs.
- **View names must exist.** If the user has not saved a view with the expected name, nothing happens. Consider delivering the views centrally.
- **`WDY_CONF_USERT` filter values** (`wduser = '*'`, `user_id = 'A'`) come from project experience. Check them in your system before you rely on them (verification needed).

## Clean Core view

| Approach | Clean Core level | Note |
| --- | --- | --- |
| Overwrite exit on `CL_POWL_MODEL→INITIALIZE` | Level D | Replaces SAP code; highest upgrade risk. |
| Post-exit on `CL_POWL_TABLE_HELPER→GET_ALV_CONFIG` | Level D | Implicit enhancement of an SAP class. |
| Reading `WDY_CONF_USERT` | Level C | Direct read of an SAP-internal table. |
| Fiori elements list report with variants per tile | Level A | If the worklist is rebuilt in Fiori, tile-specific variants are standard. |

Levels follow SAP's A–D clean core model ([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)).

## References

- [POWL enhancement in SAP TM (SAP Community)](https://community.sap.com/t5/supply-chain-management-blog-posts-by-members/powl-enhancement-in-sap-tm/ba-p/13528615)
- [POWL enhancement: standard hidden field and custom field (SAP Community)](https://community.sap.com/t5/technology-blog-posts-by-members/powl-enhancement-in-sap-tm-standard-hidden-field-and-custom-field-in/ba-p/13528542)
