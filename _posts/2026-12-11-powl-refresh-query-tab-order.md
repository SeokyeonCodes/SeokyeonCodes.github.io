---
title: "POWL: Apply a New Query Tab Order Without Deleting Users' Own Queries"
date: 2026-12-11 19:10:00 +0900
categories: [UI, POWL]
tags: [powl, cache, report, abap, troubleshooting]
mermaid: true
lang: en
---

## Summary

**Problem:** You add a new admin query tab to a worklist (for example the freight order POWL) and change the tab order in `POWL_COCKPIT`. Users who have opened the worklist before still see the **old** order, even after refresh. Only users who never opened it see the new order.

**Why:** POWL stores each user's active queries, with category and sequence, in `POWL_ACT_QUERY`. Once a user has opened a query, that stored copy wins over the admin configuration.

**Usual fix and its problem:** Report `POWL_D01` deletes the POWL cache, but it also deletes **users' own queries and views**.

**Better fix:** A small report that copies only the category and sequence of each admin query into the users' active queries, and activates/deactivates them with the standard API `CL_POWL_QUERY_ACCESSOR`. User queries and views stay untouched.

## Background

```mermaid
flowchart TD
  A[Admin changes tab order<br/>POWL_COCKPIT → Register Query] --> B[("POWL_QUERY_USR / _ROL<br/>admin assignment")]
  U[User opens worklist] --> C{Entry in<br/>POWL_ACT_QUERY?}
  C -->|No| B
  C -->|Yes| D[("POWL_ACT_QUERY<br/>user's stored order")]
  R[Report in this post] -->|copy category & sequence<br/>from admin query| D
```

Relevant tables:

| Table | Content |
| --- | --- |
| `POWL_QUERY` / `POWL_QUERY_T` | Query definitions and texts |
| `POWL_QUERY_USR` / `POWL_QUERY_ROL` | Admin query assignment to users / roles |
| `POWL_ACT_QUERY` | Each user's activated queries incl. category and sequence |

## How to reproduce

1. `POWL_COCKPIT` → select the application (for example `SCMTMS_POWL_OM_FWO`).
2. **Register Query**: swap the sequence of two admin queries and save.
3. Open the worklist with a user who has opened both queries before. The order does not change, even with F5.

## The report

The logic follows what `CL_POWL_MODEL→INITIALIZE` does when it builds the tab list, but writes the admin values back instead of clearing the cache.

```abap
REPORT ztm_powl_sync_query_order.

PARAMETERS:
  p_appid  TYPE powl_applid_ty DEFAULT 'SCMTMS_POWL_OM_FWO',
  p_usrgrp TYPE xuclass.                         " optional: all users of a user group
SELECT-OPTIONS:
  s_user FOR sy-uname DEFAULT sy-uname NO INTERVALS.

START-OF-SELECTION.
  IF s_user[] IS INITIAL AND p_usrgrp IS INITIAL.
    RETURN.
  ENDIF.

  IF p_usrgrp IS NOT INITIAL.
    SELECT 'I' AS sign, 'EQ' AS option, bname AS low, ' ' AS high
      FROM usgrp_user
      WHERE usergroup = @p_usrgrp
      INTO TABLE @s_user.
  ENDIF.

  LOOP AT s_user.
    PERFORM sync_user USING s_user-low.
  ENDLOOP.

FORM sync_user USING iv_user TYPE syuname.
  DATA: lt_types      TYPE STANDARD TABLE OF powl_type_sty,
        lt_user_q     TYPE powl_query_tty,
        lt_admin_q    TYPE powl_query_tty,
        lt_roles      TYPE STANDARD TABLE OF ustyp_agr,
        lt_role_range TYPE powl_role_rtty,
        lt_activate   TYPE powl_query_tty,
        lt_deactivate TYPE powl_query_tty.

  " 1. POWL types visible to the user
  lt_types = cl_powl_type_accessor=>get_visible_types(
               i_applid = p_appid  i_username = iv_user  i_langu = sy-langu ).
  CHECK lt_types IS NOT INITIAL.

  " 2. The user's activated queries that are derived from admin queries
  SELECT q~query, q~type, q~masterquery, q~admin,
         a~applid, a~username, a~category, a~cat_sequence, a~cat_query_seq,
         a~tabs_query_seq, a~layout, a~active
    FROM powl_query AS q
    INNER JOIN powl_act_query AS a ON a~query = q~query
    FOR ALL ENTRIES IN @lt_types
    WHERE q~type     = @lt_types-type
      AND q~creator  = @iv_user
      AND a~applid   = @p_appid
      AND q~masterquery <> @space
    INTO CORRESPONDING FIELDS OF TABLE @lt_user_q.

  " 3. Admin queries assigned to the user directly ...
  SELECT q~query, a~category, a~cat_sequence, a~cat_query_seq,
         a~tabs_query_seq, a~active
    FROM powl_query AS q
    INNER JOIN powl_query_usr AS a ON a~query = q~query
    FOR ALL ENTRIES IN @lt_types
    WHERE q~type = @lt_types-type AND a~applid = @p_appid AND a~username = @iv_user
    INTO CORRESPONDING FIELDS OF TABLE @lt_admin_q.

  " ... or via roles (blank role = visible to the whole application)
  lt_role_range = VALUE #( ( sign = 'I' option = 'EQ' low = space ) ).
  cl_powl_util=>get_roles_ref_inclusive(
    EXPORTING  user_name           = iv_user
               with_text           = space
    RECEIVING  user_activitygroups = lt_roles
    EXCEPTIONS OTHERS              = 1 ).
  LOOP AT lt_roles ASSIGNING FIELD-SYMBOL(<ls_role>)
       WHERE from_dat <= sy-datum AND to_dat >= sy-datum.
    APPEND VALUE #( sign = 'I' option = 'EQ' low = <ls_role>-agr_name ) TO lt_role_range.
  ENDLOOP.

  SELECT q~query, a~category, a~cat_sequence, a~cat_query_seq,
         a~tabs_query_seq, a~active
    FROM powl_query AS q
    INNER JOIN powl_query_rol AS a ON a~query = q~query
    FOR ALL ENTRIES IN @lt_types
    WHERE q~type = @lt_types-type AND a~applid = @p_appid AND a~role IN @lt_role_range
    APPENDING CORRESPONDING FIELDS OF TABLE @lt_admin_q.

  SORT lt_admin_q STABLE BY query.   " user assignment stays before role assignment
  DELETE ADJACENT DUPLICATES FROM lt_admin_q COMPARING query.

  " 4. Copy category / sequence from the admin query where they differ
  LOOP AT lt_user_q ASSIGNING FIELD-SYMBOL(<ls_q>).
    READ TABLE lt_admin_q ASSIGNING FIELD-SYMBOL(<ls_admin>)
         WITH KEY query = <ls_q>-masterquery BINARY SEARCH.
    CHECK sy-subrc = 0.

    IF <ls_q>-category      <> <ls_admin>-category
    OR <ls_q>-cat_sequence  <> <ls_admin>-cat_sequence
    OR <ls_q>-cat_query_seq <> <ls_admin>-cat_query_seq.
      <ls_q>-category       = <ls_admin>-category.
      <ls_q>-cat_sequence   = <ls_admin>-cat_sequence.
      <ls_q>-cat_query_seq  = <ls_admin>-cat_query_seq.
      <ls_q>-tabs_query_seq = <ls_admin>-tabs_query_seq.
      INSERT <ls_q> INTO TABLE lt_activate.
    ENDIF.

    " admin query was deactivated → deactivate the user's copy too
    IF <ls_admin>-active = abap_false AND <ls_q>-active <> <ls_admin>-active.
      INSERT <ls_q> INTO TABLE lt_deactivate.
    ENDIF.
  ENDLOOP.

  " 5. Write back with the standard API
  IF lt_activate IS NOT INITIAL.
    cl_powl_query_accessor=>activate_queries( CHANGING c_queries = lt_activate ).
  ENDIF.
  IF lt_deactivate IS NOT INITIAL.
    cl_powl_query_accessor=>deactivate_queries( CHANGING c_queries = lt_deactivate ).
  ENDIF.

  WRITE: / iv_user, lines( lt_activate ), 'updated,', lines( lt_deactivate ), 'deactivated'.
ENDFORM.
```

## Step-by-step usage

1. Change the tab order (and add new admin queries) in `POWL_COCKPIT` as usual.
2. Run the report in a test system for one user (`S_USER`) and check the worklist.
3. Run it for all affected users, for example by user group (`P_USRGRP`) or as a background job after the transport.

## Pitfalls

- **Test first.** The report writes to POWL tables through `CL_POWL_QUERY_ACCESSOR`. Try it on a few users before running it for everyone.
- **Languages.** `POWL_QUERY_T` has one line per language. The selects above avoid joining the text table; if you need descriptions, read them for `sy-langu` only.
- **Release differences.** Field names of `POWL_ACT_QUERY` and the signatures of `CL_POWL_*` methods can differ by release. Compare with `CL_POWL_MODEL→INITIALIZE` in your system (verification needed).

## Clean Core view

| Approach | Clean Core level | Note |
| --- | --- | --- |
| This report (reads POWL tables, writes via `CL_POWL_QUERY_ACCESSOR`) | Level C | Uses SAP-internal tables and classes, but no direct table writes. |
| `POWL_D01` | Standard tool | Clean, but deletes user personalization. |

Levels follow SAP's A–D clean core model ([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)).

## References

- [POWL: how to configure a custom TM query as a functional consultant (SAP Community)](https://community.sap.com/t5/supply-chain-management-blog-posts-by-members/powl-how-to-configure-a-custom-tm-query-as-a-functional-consultant/ba-p/14268633)
