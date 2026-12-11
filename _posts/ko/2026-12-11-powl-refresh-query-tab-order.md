---
title: "POWL: 사용자 Query를 지우지 않고 Query Tab 순서 변경 반영하기"
date: 2026-12-11 19:10:00 +0900
categories: [UI, POWL]
tags: [powl, cache, report, abap, troubleshooting]
mermaid: true
lang: ko
---

## 요약

**문제:** 워크리스트(예: Freight Order POWL)에 Admin Query 탭을 새로 추가하고 `POWL_COCKPIT`에서 탭 순서를 바꿨는데, 이미 워크리스트를 열어 본 적이 있는 사용자는 새로고침을 해도 **예전 순서**를 봅니다. 한 번도 열어 보지 않은 사용자만 새 순서를 봅니다.

**원인:** POWL은 사용자별 활성 Query와 그 Category, 순서를 `POWL_ACT_QUERY`에 저장합니다. 사용자가 한 번 Query를 열면 이 저장본이 Admin 설정보다 우선합니다.

**흔한 해결책과 그 문제:** 리포트 `POWL_D01`로 POWL 캐시를 지울 수 있지만, 사용자가 직접 만든 **Query와 View까지 모두 사라집니다**.

**더 나은 방법:** 각 Admin Query의 Category와 순서만 사용자 활성 Query로 복사하고, 표준 API `CL_POWL_QUERY_ACCESSOR`로 활성화/비활성화하는 작은 리포트를 씁니다. 사용자 Query와 View는 그대로 남습니다.

## 배경

```mermaid
flowchart TD
  A[관리자가 탭 순서 변경<br/>POWL_COCKPIT → Register Query] --> B[("POWL_QUERY_USR / _ROL<br/>Admin 할당")]
  U[사용자가 워크리스트 열기] --> C{POWL_ACT_QUERY에<br/>항목이 있나?}
  C -->|No| B
  C -->|Yes| D[("POWL_ACT_QUERY<br/>사용자 저장 순서")]
  R[이 글의 리포트] -->|Admin Query의<br/>Category·순서 복사| D
```

관련 테이블:

| 테이블 | 내용 |
| --- | --- |
| `POWL_QUERY` / `POWL_QUERY_T` | Query 정의와 텍스트 |
| `POWL_QUERY_USR` / `POWL_QUERY_ROL` | 사용자/Role별 Admin Query 할당 |
| `POWL_ACT_QUERY` | 사용자별 활성 Query와 Category, 순서 |

## 재현 방법

1. `POWL_COCKPIT` → 애플리케이션 선택(예: `SCMTMS_POWL_OM_FWO`)
2. **Register Query**에서 Admin Query 두 개의 순서를 바꾸고 저장
3. 두 Query를 이미 열어 본 사용자로 워크리스트를 열면, F5를 눌러도 순서가 바뀌지 않습니다.

## 리포트

로직은 `CL_POWL_MODEL→INITIALIZE`가 탭 목록을 만드는 방식을 따르되, 캐시를 지우는 대신 Admin 값을 다시 써 넣습니다.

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

## Step-by-Step 사용법

1. 평소처럼 `POWL_COCKPIT`에서 탭 순서를 바꾸고 Admin Query를 추가합니다.
2. 테스트 시스템에서 사용자 한 명(`S_USER`)으로 리포트를 실행하고 워크리스트를 확인합니다.
3. 대상 사용자 전체에 실행합니다. User Group(`P_USRGRP`)으로 지정하거나, 이관 후 백그라운드 Job으로 돌려도 됩니다.

## 주의점

- **먼저 테스트하세요.** 리포트는 `CL_POWL_QUERY_ACCESSOR`를 통해 POWL 테이블에 씁니다. 전체 사용자에게 돌리기 전에 몇 명으로 시험하세요.
- **언어.** `POWL_QUERY_T`는 언어별로 한 줄씩 있습니다. 위 SELECT는 텍스트 테이블을 조인하지 않습니다. 설명이 필요하면 `sy-langu`로만 읽으세요.
- **릴리스 차이.** `POWL_ACT_QUERY` 필드명과 `CL_POWL_*` 메서드 시그니처는 릴리스마다 다를 수 있습니다. 시스템의 `CL_POWL_MODEL→INITIALIZE`와 비교하세요(검증 필요).

## Clean Core 관점

| 방식 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| 이 리포트 (POWL 테이블 조회, `CL_POWL_QUERY_ACCESSOR`로 저장) | Level C | SAP 내부 테이블과 클래스를 쓰지만 테이블에 직접 쓰지는 않음. |
| `POWL_D01` | 표준 도구 | 깔끔하지만 사용자 개인화가 삭제됨. |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.

## 참고자료

- [POWL: how to configure a custom TM query as a functional consultant (SAP Community)](https://community.sap.com/t5/supply-chain-management-blog-posts-by-members/powl-how-to-configure-a-custom-tm-query-as-a-functional-consultant/ba-p/14268633)
