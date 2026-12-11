---
title: "BOPF: 노드와 Association을 한 번에 조회하는 범용 Retrieve 헬퍼"
date: 2026-12-11 20:00:00 +0900
categories: [Development, BOPF]
tags: [bopf, retrieve, association, rtti, abap]
mermaid: true
lang: ko
---

## 요약

BOPF로 TM 데이터를 읽으려면 보통 호출을 연달아 해야 합니다. `ROOT`를 읽고, Association으로 `ITEM`을 읽고, 또 `STOP`을 읽고... 이 헬퍼는 그 흐름을 **파라미터 테이블**로 바꿉니다. 각 라인은 "이 노드를 읽어라" 또는 "n번 라인 결과에서 이 Association을 따라가라"를 뜻합니다. 메서드 하나가 전체를 실행하고, 결과 테이블 타입도 런타임에 만들어 줍니다. 다음 두 경우 모두 쓸 수 있습니다.

- BOPF 내부(Determination, Validation, Action): `IO_READ` 사용
- BOPF 외부(리포트, 인터페이스): 서비스 매니저 사용

## 배경

BOPF의 조회 방법은 두 가지입니다.

| Operation | 용도 |
| --- | --- |
| `RETRIEVE` | 키로 노드 조회 |
| `RETRIEVE_BY_ASSOCIATION` | Source 키에서 Association의 Target 노드 조회 |

프레임워크 코드 안에서는 반드시 넘겨받은 `IO_READ`를 써야 합니다(현재 트랜잭션의 변경분까지 보입니다). 밖에서는 `/BOBF/CL_TRA_SERV_MGR_FACTORY=>GET_SERVICE_MANAGER`를 씁니다. 노드의 결과 테이블 타입은 BO Configuration(`DATA_TABLE_TYPE`)에 있으므로 동적으로 만들 수 있습니다.

```mermaid
flowchart LR
  P1["seq 1: TOR ROOT<br/>(키 입력)"] --> P2["seq 2: assoc ROOT→ITEM_TR<br/>ref_seq = 1"]
  P1 --> P3["seq 3: assoc ROOT→STOP<br/>ref_seq = 1"]
  P2 --> P4["seq 4: assoc ITEM→...<br/>ref_seq = 2"]
```

## Step-by-Step

### 1. 파라미터 구조 정의

다음 컴포넌트를 가진 DDIC 구조(와 테이블 타입) 또는 로컬 타입을 만듭니다.

| 컴포넌트 | 타입 | 의미 |
| --- | --- | --- |
| `SEQ` | `INT1` | 고유 단계 번호 |
| `REF_SEQ` | `INT1` | Association일 때 Source 키를 가져올 단계 |
| `BO_KEY` | `/BOBF/OBM_BO_KEY` | Business Object |
| `NODE_KEY` | `/BOBF/OBM_NODE_KEY` | 조회할 노드 (Association이면 Source 노드) |
| `ASSOC_KEY` | `/BOBF/OBM_ASSOC_KEY` | Association. 비어 있으면 일반 Retrieve |
| `BEFORE_IMAGE`, `FILL_DATA`, `EDIT_MODE`, `INVALIDATE_CACHE` | 플래그 | BOPF에 그대로 전달 |
| `USE_SRVMGR` | `BOOLE_D` | `IO_READ`가 있어도 서비스 매니저 사용 |
| `DATA` | `REF TO DATA` | **출력:** 결과 테이블 |
| `T_KEY`, `T_KEY_LINK`, `T_FAILED_KEY` | 키 테이블 | **출력:** 결과 키, 링크, 실패 키 |
| `MESSAGE` | `REF TO /BOBF/IF_FRW_MESSAGE` | **출력:** 메시지 |

### 2. 메서드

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

### 3. 호출 예: Freight Order Root + Item + Stop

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

## 주의점

- **순서가 중요합니다.** `REF_SEQ`는 테이블에서 먼저 처리된 단계만 참조할 수 있습니다.
- **프레임워크 안에서는 `IO_READ`.** Determination, Validation에서 같은 BO에 서비스 매니저를 쓰면 Commit 전 변경분이 보이지 않습니다. 이때는 `USE_SRVMGR`를 비워 두세요.
- **Association의 `NODE_KEY`**는 Target이 아니라 **Source** 노드입니다.
- **`FILL_DATA`.** 비어 있으면 키만 반환됩니다. 필드 값이 필요하면 항상 세팅하세요.

## Clean Core 관점

| 방식 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| `/SCMTMS/*` BO에 대한 BOPF 서비스 매니저 / `IO_READ` | Level C (추정) | TM BOPF 객체는 Released API가 아님. 조회를 헬퍼 하나로 모아 두면 나중에 교체가 쉬움. |
| TM용 Released CDS View / RAP BO (있는 경우) | Level A | 릴리스에서 Released API로 제공되는 TM 객체를 확인하세요(검증 필요). |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.

## 참고자료

- [Quick BOPF debugging in SAP Transportation Management (SAP Community)](https://community.sap.com/t5/supply-chain-management-blog-posts-by-sap/quick-bopf-debugging-in-sap-transportation-management/ba-p/13490269)
- [Guideline – BOPF & FBI (SAP Help)](https://help.sap.com/docs/SAP_BS_Foundation/69204b1f7ed84d40989e2368811f052d/d5f4a367c06d4065b53d5366d6e66c93.html)
