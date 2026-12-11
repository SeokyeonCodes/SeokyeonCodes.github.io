---
title: "FPM List UIBB Feeder: Field Catalog, GET_DATA, FLUSH, Cell 색상"
date: 2026-12-11 19:40:00 +0900
categories: [UI, FPM]
tags: [fpm, list-uibb, feeder-class, rtti, abap]
mermaid: true
lang: ko
---

## 요약

List UIBB Feeder 클래스(`IF_FPM_GUIBB_LIST`)에서 가장 중요한 메서드는 세 개입니다. 각각 재사용할 수 있는 패턴을 정리했습니다.

| Method | 역할 | 패턴 |
| --- | --- | --- |
| `GET_DEFINITION` | 컬럼 정의 | RTTI로 DDIC 구조에서 Field Catalog 생성 |
| `GET_DATA` | 화면으로 데이터 전달 | `MT_DATA`에 데이터를 두고, 바뀌었을 때만 `CT_DATA`에 복사 |
| `FLUSH` | 사용자 변경 수신 | `IT_CHANGE_LOG`를 `ASSIGN COMPONENT`로 범용 반영 |

추가로 Data Element `WDUI_TABLE_CELL_DESIGN`으로 Cell별 색상을 지정하는 방법도 다룹니다.

## 배경

FPM은 Roundtrip마다 정해진 순서로 Feeder를 호출합니다. 먼저 `FLUSH`(화면 입력 → Feeder), 이벤트 처리, 그 다음 `GET_DATA`(Feeder 데이터 → 화면)입니다. `GET_DEFINITION`은 UIBB가 만들어질 때 한 번 실행됩니다.

```mermaid
sequenceDiagram
  participant UI as List UIBB
  participant F as Feeder 클래스
  UI->>F: GET_DEFINITION (최초 1회)
  F-->>UI: Field Catalog + Field Description
  loop Roundtrip마다
    UI->>F: FLUSH (IT_CHANGE_LOG)
    F->>F: PROCESS_EVENT
    UI->>F: GET_DATA (CT_DATA)
    F-->>UI: 변경 데이터, EV_DATA_CHANGED
  end
```

Feeder 클래스에 Attribute 두 개를 둡니다.

```abap
DATA: mt_data TYPE ztm_t_my_list_line,   " your table type (what the list shows)
      mr_data TYPE REF TO data.          " the UI copy, typed like CT_DATA
```

## 방법 1: DDIC 구조로 Field Catalog 만들기 (`GET_DEFINITION`)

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

`GET_INCLUDED_VIEW`는 `.INCLUDE` 구조를 펼쳐 주므로 Include된 필드도 일반 컬럼이 됩니다.

## 방법 2: 바뀌었을 때만 데이터 전달 (`GET_DATA`)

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

`CT_DATA`는 생성된 타입(구조 + 기술 필드)입니다. `CREATE DATA ... LIKE ct_data`로 호환되는 복사본을 만들면 그 타입을 몰라도 `CORRESPONDING`을 쓸 수 있습니다. 실제로 바뀌었을 때만 `EV_DATA_CHANGED`를 세팅하면 렌더링 시간이 줄어듭니다.

## 방법 3: 사용자 변경을 범용으로 반영 (`FLUSH`)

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

## 방법 4: Cell별 색상 지정

1. List 구조에 **`WDUI_TABLE_CELL_DESIGN`** 타입 필드를 추가합니다(예: `STATUS_DESIGN`).
2. `GET_DEFINITION`에서 색을 넣을 컬럼의 Field Description에 `CELL_DESIGN_REF = 'STATUS_DESIGN'`을 지정합니다(검증 필요: 릴리스의 `FPMGB_S_LISTFIELD_DESCR` 필드명 확인).
3. `GET_DATA`에서 라인마다 `STATUS_DESIGN`에 도메인 값(예: "badvalue", "goodvalue" 디자인)을 채웁니다.

스크린샷이 있는 설명: [FPM OVP application – cell coloring in list UIBB (sapcodes)](https://sapcodes.com/2016/03/11/fpm-ovp-application-cell-coloring-in-list-uibb/)

## 주의점

- **정렬·필터 후의 Line Index.** Change Log의 `LINE_INDEX`는 마지막 `GET_DATA`에서 보낸 Feeder 테이블 기준입니다. `GET_DATA`와 다음 `FLUSH` 사이에 `MT_DATA`를 다시 정렬하지 마세요.
- **FLUSH의 타입 변환.** `<lv_old> = <lv_new>`는 타입 변환을 합니다. 업무 데이터에 쓰기 전에 날짜, 금액 같은 입력을 검증하세요.
- **`EV_DATA_CHANGED`를 항상 세팅하지 마세요.** Roundtrip마다 리스트 전체를 다시 그리게 됩니다.

## Clean Core 관점

| 방식 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| Custom FPM List Feeder | Level B (추정) | Classic FPM 프레임워크 인터페이스. |
| Fiori Elements / RAP 리스트 | Level A | 신규 UI라면 우선 검토. |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.

## 참고자료

- [Guideline – BOPF & FBI (SAP Help)](https://help.sap.com/docs/SAP_BS_Foundation/69204b1f7ed84d40989e2368811f052d/d5f4a367c06d4065b53d5366d6e66c93.html)
- [FPM OVP application – cell coloring in list UIBB (sapcodes)](https://sapcodes.com/2016/03/11/fpm-ovp-application-cell-coloring-in-list-uibb/)
