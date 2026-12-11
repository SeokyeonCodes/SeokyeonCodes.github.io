---
title: "POWL: 앱 타일별로 기본 Query Tab과 Layout View 지정하기"
date: 2026-12-11 18:50:00 +0900
categories: [UI, POWL]
tags: [powl, fpm, fiori-tile, enhancement, abap]
mermaid: true
lang: ko
---

## 요약

하나의 TM 워크리스트를 여러 Fiori 타일("미처리 Freight Order", "정산 대상 Freight Order" 등)에서 띄우는 경우가 많습니다. 사용자가 이미 기본 탭을 정해 두었더라도, 타일마다 다른 **Query Tab**과 **Layout View**로 열려야 합니다. 타일 이름을 담은 URL 파라미터(여기서는 `APPTILEFROM`)를 기준으로 두 개의 Enhancement로 처리합니다.

| 목적 | Class | Method | Enhancement 유형 |
| --- | --- | --- | --- |
| Query Tab 선택 | `CL_POWL_MODEL` | `INITIALIZE` (및 `SET_CURRENT_QUERY`) | Overwrite Exit (표준 복사 + 추가 코드) |
| Layout View 선택 | `CL_POWL_TABLE_HELPER` | `GET_ALV_CONFIG` | Post-Exit |

## 배경

POWL은 사용자별로 마지막(또는 기본) Query를 기억하고, Query마다 개인화된 Layout View가 Web Dynpro Configuration 테이블에 저장됩니다. Enhancement가 없으면 어느 타일로 들어오든 사용자가 마지막에 본 화면이 열립니다.

```mermaid
flowchart TD
  T1["타일 A<br/>APPTILEFROM=TILE_A"] --> P["/SCMTMS/WDA_POWL_OVP"]
  T2["타일 B<br/>APPTILEFROM=TILE_B"] --> P
  P --> I[CL_POWL_MODEL→INITIALIZE<br/>Overwrite Exit]
  I -->|매핑 테이블: 타일 → POWL Type| Q[해당 Type의 Admin Query를<br/>현재 탭으로 선택]
  P --> G[CL_POWL_TABLE_HELPER→GET_ALV_CONFIG<br/>Post-Exit]
  G -->|타일 → View 이름| V[사용자가 저장한 View 적용]
```

## Step-by-Step

### 1. URL에 타일 이름 전달

각 타일의 Target Mapping에 파라미터를 추가합니다(예: `APPTILEFROM=TILE_A`). POWL 안에서는 FPM 애플리케이션 파라미터로 읽습니다(3단계).

### 2. 매핑 테이블 관리

`APP_TILE_ID` → `POWL_TYPE`(원하면 사용할 View 이름까지)을 매핑하는 작은 Z-테이블을 만듭니다. 타일 로직을 하드코딩하지 않고 설정으로 관리할 수 있습니다.

### 3. 헬퍼: 이 타일의 POWL Type 찾기

헬퍼 클래스나 Enhancement 메서드로 추가합니다.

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

### 4. 기본 Query Tab: `CL_POWL_MODEL→INITIALIZE` Enhancement

1. `INITIALIZE`에 **Overwrite Exit**를 만들고 표준 코드를 그대로 복사합니다.
2. 표준 코드가 현재 Query(`l_query_id`)를 결정하는 위치에 다음을 추가합니다.

```abap
READ TABLE core_object->mt_visible_queries INTO DATA(ls_query)
     WITH KEY type  = get_powltype_by_apptile( )
              admin = abap_true
     TRANSPORTING query.
IF sy-subrc = 0.
  l_query_id = ls_query-query.
ENDIF.
```

표준 메서드 안의 정확한 위치는 릴리스마다 다릅니다. 표준 기본값이 결정된 뒤, Query가 현재 탭으로 설정되기 전에 넣으세요. `SET_CURRENT_QUERY`가 나중에 값을 덮어쓸 수 있으니 함께 확인하세요(릴리스별 검증 필요).

### 5. 기본 Layout View: `CL_POWL_TABLE_HELPER→GET_ALV_CONFIG` Post-Exit

Post-Exit에서 반환된 Configuration을 바꾼 뒤, `GET_CONFIG_DATA`를 호출해야 View가 실제로 적용됩니다.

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

## 주의점

- **Overwrite Exit는 SAP 코드를 복사합니다.** Support Package를 적용할 때마다 복사본과 새 표준 `INITIALIZE`를 비교해야 합니다. 이 방법에서 가장 위험한 부분입니다.
- **Admin Query만 대상.** 모든 사용자가 같은 탭을 보도록 Admin Query(`admin = abap_true`)만 고릅니다. 사용자가 만든 Query는 사용자별 ID를 가집니다.
- **View 이름이 있어야 합니다.** 사용자가 해당 이름으로 View를 저장하지 않았다면 아무 일도 일어나지 않습니다. View를 중앙에서 배포하는 방법도 검토하세요.
- **`WDY_CONF_USERT` 조건값**(`wduser = '*'`, `user_id = 'A'`)은 프로젝트 경험에서 나온 값입니다. 사용 전에 시스템에서 확인하세요(검증 필요).

## Clean Core 관점

| 방식 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| `CL_POWL_MODEL→INITIALIZE` Overwrite Exit | Level D | SAP 코드를 대체. 업그레이드 위험이 가장 큼. |
| `CL_POWL_TABLE_HELPER→GET_ALV_CONFIG` Post-Exit | Level D | SAP 클래스 Implicit Enhancement. |
| `WDY_CONF_USERT` 조회 | Level C | SAP 내부 테이블 직접 조회. |
| 타일별 Variant를 쓰는 Fiori Elements List Report | Level A | 워크리스트를 Fiori로 다시 만든다면 타일별 Variant는 표준 기능입니다. |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.

## 참고자료

- [POWL enhancement in SAP TM (SAP Community)](https://community.sap.com/t5/supply-chain-management-blog-posts-by-members/powl-enhancement-in-sap-tm/ba-p/13528615)
- [POWL enhancement: standard hidden field and custom field (SAP Community)](https://community.sap.com/t5/technology-blog-posts-by-members/powl-enhancement-in-sap-tm-standard-hidden-field-and-custom-field-in/ba-p/13528542)
