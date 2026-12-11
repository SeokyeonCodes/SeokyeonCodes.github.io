---
title: "SAP Gateway OData: UI5 검색 조건을 동적 WHERE 절로 바꾸기"
date: 2026-12-11 18:30:00 +0900
categories: [Integration, Interface]
tags: [odata, gateway, ui5, dynamic-where, abap]
mermaid: true
lang: ko
---

## 요약

SEGW 기반 OData 서비스에서 UI5 앱이 보내는 필터(`$filter=...`)는 `GET_ENTITYSET`에 속성별 Select Option으로 들어옵니다. 이를 하나의 동적 `SELECT`에 쓰려면 WHERE 절로 변환합니다.

1. `IO_TECH_REQUEST_CONTEXT->GET_FILTER( )`에서 필터 Select Option을 읽습니다.
2. 각 조건을 `SEL_TABLE` 형식(table, field, sign, option, low, high) 한 줄로 옮깁니다.
3. 변환 Function Module로 WHERE 라인을 만듭니다.
4. `SELECT ... WHERE (lt_where)`로 조회합니다.

## 배경

UI5 Smart Filter Bar나 List Report는 어떤 필드 조합으로든 필터를 보낼 수 있습니다. 필드마다 `IF`를 쓰는 방식은 유지가 안 됩니다. Gateway가 이미 `$filter`를 속성별 Range(`/IWBEP/S_MGW_SELECT_OPTION`)로 풀어 주므로, 공통 변환 로직 하나만 있으면 됩니다.

```mermaid
flowchart LR
  UI["UI5 앱<br/>$filter=Status eq 'A' and Plant eq '1000'"] --> GW[Gateway 런타임]
  GW --> DPC[DPC_EXT GET_ENTITYSET<br/>io_tech_request_context]
  DPC --> F[get_filter → 속성별<br/>Select Option]
  F --> S[SEL_TABLE 라인]
  S --> W[WHERE 절 라인]
  W --> SQL["SELECT ... WHERE (lt_where)"]
```

## Step-by-Step

### 1. DPC_EXT 클래스에 헬퍼 메서드 선언

```abap
METHODS build_where_clause
  IMPORTING
    io_tech_request_context TYPE REF TO /iwbep/if_mgw_req_entityset
    iv_tablename            TYPE tabname
  EXPORTING
    et_where                TYPE rsds_where_tab.
```

### 2. 구현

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

### 3. `GET_ENTITYSET`에서 사용

```abap
build_where_clause(
  EXPORTING io_tech_request_context = io_tech_request_context
            iv_tablename            = 'ZTM_MY_TABLE'
  IMPORTING et_where                = DATA(lt_where) ).

SELECT * FROM ztm_my_table
  WHERE (lt_where)
  INTO CORRESPONDING FIELDS OF TABLE @et_entityset.
```

## 주의점

- **Technical Request Context를 쓰세요.** `IO_TECH_REQUEST_CONTEXT`의 `property`에는 ABAP 필드명이 들어 있습니다. 일반 필터는 외부(OData) 속성명을 주기 때문에 테이블 컬럼과 맞지 않습니다.
- **속성이 실제 컬럼이어야 합니다.** 테이블에 없는 계산 속성이 있다면 변환 전에 Select Option에서 빼세요. 아니면 SELECT에서 덤프가 납니다.
- **FM 인터페이스.** 사용하는 릴리스의 `SE37`에서 변환 FM의 파라미터와 테이블 타입을 확인하세요(검증 필요). 없다면 `CL_SHDB_SELTAB=>COMBINE_SELTABS`나 Technical Request Context의 `get_osql_where_clause_convert( )`를 대안으로 검토할 수 있습니다(검증 필요).
- **SQL Injection.** 값은 클라이언트에서 옵니다. Select Option에서 생성한 WHERE는 직접 문자열을 이어 붙이지 않는 한 안전합니다.

## Clean Core 관점

| 방식 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| SEGW 서비스 + 동적 WHERE (이 글) | Level B (추정) | Classic Gateway 프레임워크. |
| RAP / CDS 기반 OData 서비스 | Level A | 필터가 DB까지 자동으로 전달되어 WHERE를 직접 만들 필요가 없습니다. 신규 앱은 이쪽을 우선 검토하세요. |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.
