---
title: "FPM Search UIBB: 검색 조건을 Range 테이블에 동적으로 매핑하기"
date: 2026-12-11 19:20:00 +0900
categories: [UI, FPM]
tags: [fpm, search-uibb, range, dynamic-programming, abap]
mermaid: true
lang: ko
---

## 요약

FPM Search Feeder에서는 검색 조건이 테이블 하나(`IT_FPM_SEARCH_CRITERIA`)로 들어옵니다. 필드마다 `CASE`를 쓰는 대신, 검색 Attribute마다 `RANGE_<ATTRIBUTE>`라는 이름으로 Range 변수를 선언해 두고 `IO_SEARCH_CONVERSION`으로 한 번에 채웁니다.

1. `CREATE_ABAP_RANGE_REF`로 Attribute에 맞는 Range 테이블을 만듭니다.
2. `FPM_ATTRIBUTE_INTO_ABAP_RANGE`로 사용자 입력을 채웁니다.
3. `ASSIGN (name)`으로 `RANGE_<ATTRIBUTE>` 변수를 찾아 결과를 복사합니다.

그 다음 SELECT에서는 `WHERE field IN @range_field`만 쓰면 됩니다.

## 배경

FPM Search 컴포넌트(`IF_FPM_GUIBB_SEARCH`)는 필드 수와 연산자(같음, 범위, 포함 등)가 자유롭기 때문에 사용자 입력을 일반화된 형태로 넘깁니다. `IO_SEARCH_CONVERSION`(`IF_FPM_GUIBB_SEARCH_CONVERSION`)이 이를 일반 ABAP Range 테이블로 바꿔 줍니다.

```mermaid
flowchart LR
  U[Search UIBB<br/>사용자 입력] --> C[IT_FPM_SEARCH_CRITERIA]
  C --> L{Attribute별 LOOP}
  L --> R1[create_abap_range_ref]
  R1 --> R2[fpm_attribute_into_abap_range]
  R2 --> A["ASSIGN (RANGE_ + attribute)"]
  A --> V["RANGE_TOR_ID, RANGE_TOR_TYPE, ..."]
  V --> S[SELECT ... WHERE ... IN @range]
```

## Step-by-Step

### 1. 검색 Attribute마다 Range 선언

이름은 `RANGE_` + Search UIBB에 설정된 Attribute 이름(대문자)과 정확히 같아야 합니다.

```abap
DATA: range_tor_id   TYPE RANGE OF /scmtms/tor_id,
      range_tor_type TYPE RANGE OF /scmtms/tor_type,
      range_created_on TYPE RANGE OF dats.
```

클래스 Attribute로 선언했다면 주의점의 `me->(name)` 방식을 참고하세요.

### 2. 한 번의 LOOP로 변환·할당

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

### 3. Range 사용

```abap
SELECT db_key, tor_id, tor_type
  FROM /scmtms/d_torrot
  WHERE tor_id   IN @range_tor_id
    AND tor_type IN @range_tor_type
  INTO TABLE @DATA(lt_result).
```

## 주의점

- **이름과 타입이 맞아야 합니다.** 대상 Range는 FPM이 만든 Range와 호환되어야 합니다. 검색 Attribute 필드와 같은 Data Element를 쓰세요.
- **지역 변수와 Attribute.** `ASSIGN (name)`은 현재 메서드의 지역 변수와 클래스 Attribute를 찾습니다. 실패하면 인스턴스 Attribute는 `ASSIGN me->(name)`으로 시도해 보세요.
- **같은 Attribute가 여러 번.** 사용자가 같은 Attribute를 두 번 입력하면 LOOP도 두 번 돕니다. 두 번째 변환에도 모든 값이 들어 있으므로 결과는 같지만, 먼저 `DELETE ADJACENT DUPLICATES ... COMPARING search_attribute`로 줄일 수 있습니다.
- **변수명 오타**는 `CHECK sy-subrc = 0` 때문에 조용히 건너뜁니다. 개발 중에는 누락된 변수를 로그로 남기세요.

## Clean Core 관점

| 방식 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| `IF_FPM_GUIBB_SEARCH_CONVERSION`을 쓰는 FPM Search Feeder | Level B (추정) | Classic FPM 프레임워크 API. |
| CDS 기반 필터의 Fiori Elements | Level A | 필터 처리가 자동 생성되어 Feeder 코드가 필요 없음. |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.

## 참고자료

- [Guideline – BOPF & FBI (SAP Help)](https://help.sap.com/docs/SAP_BS_Foundation/69204b1f7ed84d40989e2368811f052d/d5f4a367c06d4065b53d5366d6e66c93.html)
