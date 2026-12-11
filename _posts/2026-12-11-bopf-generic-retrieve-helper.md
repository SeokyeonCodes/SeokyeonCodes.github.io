---
title: "BOPF: A Generic Helper to Retrieve Nodes and Associations in One Call"
date: 2026-12-11 20:00:00 +0900
categories: [Development, BOPF]
tags: [bopf, retrieve, association, rtti, abap]
mermaid: true
lang: en
---

## Summary

Reading TM data with BOPF usually means a chain of calls: read `ROOT`, then follow an association to `ITEM`, then another to `STOP`... This helper turns that chain into a **parameter table**: each line says "read this node" or "follow this association from line *n*". One method runs the whole chain, creates the right result table types at runtime, and works both:

- inside BOPF (determinations, validations, actions) with `IO_READ`, and
- outside BOPF (reports, interfaces) with the service manager.

## Background

BOPF offers two read operations:

| Operation | Use |
| --- | --- |
| `RETRIEVE` | Read a node by its keys |
| `RETRIEVE_BY_ASSOCIATION` | Read the target node of an association, starting from source keys |

Inside framework code you must use the provided `IO_READ` (it sees the current transaction's changes). Outside, you use `/BOBF/CL_TRA_SERV_MGR_FACTORY=>GET_SERVICE_MANAGER`. The node's result table type is in the BO configuration (`DATA_TABLE_TYPE`), so it can be created dynamically.

```mermaid
flowchart LR
  P1["seq 1: TOR ROOT<br/>(keys given)"] --> P2["seq 2: assoc ROOT→ITEM_TR<br/>ref_seq = 1"]
  P1 --> P3["seq 3: assoc ROOT→STOP<br/>ref_seq = 1"]
  P2 --> P4["seq 4: assoc ITEM→...<br/>ref_seq = 2"]
```

## Step-by-step

### 1. Define the parameter structure

Create a DDIC structure (and table type) or a local type with these components:

| Component | Type | Meaning |
| --- | --- | --- |
| `SEQ` | `INT1` | Unique step number |
| `REF_SEQ` | `INT1` | For associations: the step whose result keys are the source |
| `BO_KEY` | `/BOBF/OBM_BO_KEY` | Business object |
| `NODE_KEY` | `/BOBF/OBM_NODE_KEY` | Node to read (or source node of the association) |
| `ASSOC_KEY` | `/BOBF/OBM_ASSOC_KEY` | Association; initial = plain retrieve |
| `BEFORE_IMAGE`, `FILL_DATA`, `EDIT_MODE`, `INVALIDATE_CACHE` | flags | Passed through to BOPF |
| `USE_SRVMGR` | `BOOLE_D` | Force the service manager even if `IO_READ` is bound |
| `DATA` | `REF TO DATA` | **Out:** result table |
| `T_KEY`, `T_KEY_LINK`, `T_FAILED_KEY` | key tables | **Out:** result keys, links, failed keys |
| `MESSAGE` | `REF TO /BOBF/IF_FRW_MESSAGE` | **Out:** messages |

### 2. The method

```abap
METHOD get_bo_data.
  " IMPORTING it_key       TYPE /bobf/t_frw_key OPTIONAL
  "           io_read      TYPE REF TO /bobf/if_frw_read OPTIONAL
  " CHANGING  ct_bo_params TYPE ztm_t_bo_retrieve_params

  DATA: lv_bo_key     TYPE /bobf/obm_bo_key,
        ls_node       TYPE /bobf/s_confro_node,
        ls_assoc      TYPE /bobf/s_confro_assoc,
        lt_source_key TYPE /bobf/t_frw_key,
        lo_conf       TYPE REF TO /bobf/if_frw_configuration,
        lo_srvmgr     TYPE REF TO /bobf/if_tra_service_manager.

  FIELD-SYMBOLS <lt_data> TYPE INDEX TABLE.

  IF ct_bo_params IS INITIAL
     OR ( it_key IS INITIAL AND ct_bo_params[ 1 ]-t_key IS INITIAL ).
    RETURN.
  ENDIF.

  " The first step starts from IT_KEY
  IF ct_bo_params[ 1 ]-t_key IS INITIAL.
    ct_bo_params[ 1 ]-t_key = it_key.
  ENDIF.

  LOOP AT ct_bo_params ASSIGNING FIELD-SYMBOL(<ls_param>).

    CHECK <ls_param>-bo_key   <> /scmtms/if_common_c=>c_empty_key
      AND <ls_param>-node_key <> /scmtms/if_common_c=>c_empty_key.

    " Switch configuration / service manager when the BO changes
    IF lv_bo_key <> <ls_param>-bo_key OR lo_conf IS NOT BOUND.
      lv_bo_key = <ls_param>-bo_key.
      lo_conf   = /bobf/cl_frw_factory=>get_configuration( lv_bo_key ).
      CLEAR lo_srvmgr.
    ENDIF.

    DATA(lv_use_srvmgr) = xsdbool( io_read IS NOT BOUND OR <ls_param>-use_srvmgr = abap_true ).
    IF lv_use_srvmgr = abap_true AND lo_srvmgr IS NOT BOUND.
      lo_srvmgr = /bobf/cl_tra_serv_mgr_factory=>get_service_manager( lv_bo_key ).
    ENDIF.

    IF <ls_param>-assoc_key = /scmtms/if_common_c=>c_empty_key
       OR <ls_param>-assoc_key IS INITIAL.

      " ---- plain RETRIEVE --------------------------------------------
      lo_conf->get_node( EXPORTING iv_node_key = <ls_param>-node_key
                         IMPORTING es_node     = ls_node ).
      IF <ls_param>-data IS NOT BOUND.
        CREATE DATA <ls_param>-data TYPE (ls_node-data_table_type).
      ENDIF.
      ASSIGN <ls_param>-data->* TO <lt_data>.

      IF lv_use_srvmgr = abap_false.
        io_read->retrieve(
          EXPORTING iv_node         = <ls_param>-node_key
                    it_key          = <ls_param>-t_key
                    iv_before_image = <ls_param>-before_image
                    iv_fill_data    = <ls_param>-fill_data
          IMPORTING eo_message      = <ls_param>-message
                    et_data         = <lt_data>
                    et_failed_key   = <ls_param>-t_failed_key ).
      ELSE.
        lo_srvmgr->retrieve(
          EXPORTING iv_node_key         = <ls_param>-node_key
                    it_key              = <ls_param>-t_key
                    iv_before_image     = <ls_param>-before_image
                    iv_edit_mode        = <ls_param>-edit_mode
                    iv_fill_data        = <ls_param>-fill_data
                    iv_invalidate_cache = <ls_param>-invalidate_cache
          IMPORTING eo_message          = <ls_param>-message
                    et_data             = <lt_data>
                    et_failed_key       = <ls_param>-t_failed_key ).
      ENDIF.

    ELSE.

      " ---- RETRIEVE_BY_ASSOCIATION -----------------------------------
      CHECK <ls_param>-ref_seq IS NOT INITIAL.
      lt_source_key = ct_bo_params[ seq = <ls_param>-ref_seq ]-t_key.

      lo_conf->get_assoc( EXPORTING iv_assoc_key = <ls_param>-assoc_key
                          IMPORTING es_assoc     = ls_assoc ).
      IF <ls_param>-data IS NOT BOUND.
        ls_node = ls_assoc-target_node->*.
        CREATE DATA <ls_param>-data TYPE (ls_node-data_table_type).
      ENDIF.
      ASSIGN <ls_param>-data->* TO <lt_data>.

      IF lv_use_srvmgr = abap_false.
        io_read->retrieve_by_association(
          EXPORTING iv_node         = <ls_param>-node_key
                    it_key          = lt_source_key
                    iv_association  = <ls_param>-assoc_key
                    iv_fill_data    = <ls_param>-fill_data
                    iv_before_image = <ls_param>-before_image
          IMPORTING eo_message      = <ls_param>-message
                    et_data         = <lt_data>
                    et_key_link     = <ls_param>-t_key_link
                    et_target_key   = <ls_param>-t_key
                    et_failed_key   = <ls_param>-t_failed_key ).
      ELSE.
        lo_srvmgr->retrieve_by_association(
          EXPORTING iv_node_key         = <ls_param>-node_key
                    it_key              = lt_source_key
                    iv_association      = <ls_param>-assoc_key
                    iv_fill_data        = <ls_param>-fill_data
                    iv_before_image     = <ls_param>-before_image
                    iv_invalidate_cache = <ls_param>-invalidate_cache
                    iv_edit_mode        = <ls_param>-edit_mode
          IMPORTING eo_message          = <ls_param>-message
                    et_data             = <lt_data>
                    et_key_link         = <ls_param>-t_key_link
                    et_target_key       = <ls_param>-t_key
                    et_failed_key       = <ls_param>-t_failed_key ).
      ENDIF.
    ENDIF.

    CLEAR: ls_node, ls_assoc.
    UNASSIGN <lt_data>.
  ENDLOOP.

ENDMETHOD.
```

### 3. Call it: freight order root + items + stops

```abap
DATA(lt_params) = VALUE ztm_t_bo_retrieve_params(
  ( seq = 1 bo_key = /scmtms/if_tor_c=>sc_bo_key
            node_key = /scmtms/if_tor_c=>sc_node-root
            fill_data = abap_true )
  ( seq = 2 ref_seq = 1 bo_key = /scmtms/if_tor_c=>sc_bo_key
            node_key  = /scmtms/if_tor_c=>sc_node-root
            assoc_key = /scmtms/if_tor_c=>sc_association-root-item_tr
            fill_data = abap_true )
  ( seq = 3 ref_seq = 1 bo_key = /scmtms/if_tor_c=>sc_bo_key
            node_key  = /scmtms/if_tor_c=>sc_node-root
            assoc_key = /scmtms/if_tor_c=>sc_association-root-stop
            fill_data = abap_true ) ).

get_bo_data( EXPORTING it_key       = lt_tor_key
             CHANGING  ct_bo_params = lt_params ).

ASSIGN lt_params[ seq = 2 ]-data->* TO FIELD-SYMBOL(<lt_items>).   " /SCMTMS/T_TOR_ITEM_TR_K
```

## Pitfalls

- **Order matters.** A step can only reference a `REF_SEQ` that was processed earlier in the table.
- **`IO_READ` inside the framework.** In determinations and validations, never use the service manager for the same BO: you would not see uncommitted changes. Leave `USE_SRVMGR` initial there.
- **`NODE_KEY` for associations** is the **source** node of the association, not the target.
- **`FILL_DATA`.** If it is initial, only keys are returned. Set it whenever you need field values.

## Clean Core view

| Approach | Clean Core level | Note |
| --- | --- | --- |
| BOPF service manager / `IO_READ` on `/SCMTMS/*` BOs | Level C (estimate) | TM BOPF objects are not released APIs. Encapsulating all reads in one helper makes a later switch easier. |
| Released CDS views / RAP BOs for TM (where available) | Level A | Check which TM objects your release offers as released APIs (verification needed). |

Levels follow SAP's A–D clean core model ([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)).

## References

- [Quick BOPF debugging in SAP Transportation Management (SAP Community)](https://community.sap.com/t5/supply-chain-management-blog-posts-by-sap/quick-bopf-debugging-in-sap-transportation-management/ba-p/13490269)
- [Guideline – BOPF & FBI (SAP Help)](https://help.sap.com/docs/SAP_BS_Foundation/69204b1f7ed84d40989e2368811f052d/d5f4a367c06d4065b53d5366d6e66c93.html)
