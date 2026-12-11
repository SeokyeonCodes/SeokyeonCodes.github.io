---
title: "FPM OVP 런타임 제어: Title 변경, UIBB 숨김, Toolbar Button Choice 기본값"
date: 2026-12-11 19:30:00 +0900
categories: [UI, FPM]
tags: [fpm, ovp, uibb, toolbar, abap]
mermaid: true
lang: ko
---

## 요약

실행 중인 FPM **Overview Page(OVP)**를 바꾸는 세 가지 방법입니다.

| 목적 | 위치 | 핵심 API |
| --- | --- | --- |
| 페이지 Title 변경 | 앱 어디서나 (Feeder, Controller) | `IF_FPM_CNR_OVP→CHANGE_CONTENT_AREA_RESTRICTED` |
| UIBB 동적 표시/숨김 | Application Controller, `IF_FPM_OVP_CONF_EXIT~OVERRIDE_EVENT_OVP` | `IO_OVP→GET_UIBBS` / `CHANGE_UIBB` |
| Toolbar Button Choice 항목 미리 선택 | Application Controller (OVP Exit) | `GET_TOOLBAR_BUTTON_CHOICE` / `CHANGE_TOOLBAR_BUTTON_CHOICE` |

## 배경

OVP는 Configuration으로 구성됩니다. Content Area, Section, UIBB(Form, List 같은 구성 블록), 그리고 Global Toolbar가 있습니다. 대부분의 변경은 Configuration에서 하는 게 맞지만, 데이터나 사용자 입력에 따라 달라져야 할 때는 FPM 런타임 API를 씁니다. 가장 깔끔한 호출 위치는 `IF_FPM_OVP_CONF_EXIT`를 구현한 **Application Controller**입니다.

```mermaid
flowchart TD
  E[FPM 이벤트 루프] --> X[App Controller<br/>IF_FPM_OVP_CONF_EXIT~OVERRIDE_EVENT_OVP]
  X --> U["io_ovp→get_uibbs / change_uibb<br/>UIBB 표시·숨김"]
  X --> B["io_ovp→get/change_toolbar_button_choice<br/>항목 미리 선택"]
  F[Feeder 또는 Controller] --> T[CNR_OVP 서비스<br/>change_content_area_restricted<br/>Title]
```

## 방법 1: 런타임에 Title 변경

```abap
DATA lo_cnr_ovp TYPE REF TO if_fpm_cnr_ovp.

lo_cnr_ovp ?= cl_fpm_factory=>get_instance( )->get_service(
                if_fpm_constants=>gc_service_key-cnr_ovp ).
TRY.
    lo_cnr_ovp->change_content_area_restricted(
      iv_content_area_id = 'PAGE_1'                     " content area ID from the configuration
      iv_title           = 'Create Collective Invoice' ).
  CATCH cx_fpm_floorplan.
    " content area not found
ENDTRY.
```

아이디어 출처: [SAP Q&A – changing the title of FPM OVP at runtime](https://answers.sap.com/questions/9296514/changing-title-fpm-ovp-at-runtime.html)

## 방법 2: UIBB 동적 숨김

### Step 1. Application Controller 생성

1. `IF_FPM_APP_CONTROLLER`와 `IF_FPM_OVP_CONF_EXIT`를 구현하는 클래스를 만듭니다.
2. OVP Component Configuration에 Application Controller로 등록합니다(*Global settings → Application-Specific Parameters*).

### Step 2. `IF_FPM_OVP_CONF_EXIT~OVERRIDE_EVENT_OVP` 구현

UIBB 두 개만 보이고 나머지는 숨깁니다.

```abap
METHOD if_fpm_ovp_conf_exit~override_event_ovp.

  TRY.
      io_ovp->get_uibbs( IMPORTING et_uibb = DATA(lt_uibb) ).
    CATCH cx_fpm_floorplan.
      RETURN.
  ENDTRY.

  LOOP AT lt_uibb ASSIGNING FIELD-SYMBOL(<ls_uibb>).
    <ls_uibb>-hidden = COND #( WHEN <ls_uibb>-config_id = 'ZMY_FORM_UIBB'
                                 OR <ls_uibb>-config_id = 'ZMY_LIST_UIBB'
                               THEN ''
                               ELSE 'T' ).            " 'T' = hidden
    TRY.
        io_ovp->change_uibb( is_uibb = <ls_uibb> ).
      CATCH cx_fpm_floorplan.
    ENDTRY.
  ENDLOOP.

ENDMETHOD.
```

특정 영역만 다루려면 `GET_UIBBS`에 `IV_CONTENT_AREA` / `IV_SECTION`을 넘기세요. 원래 버전은 이 LOOP를 매크로(`DEFINE`)로 작성했는데, 일반 메서드나 위의 `COND`가 디버깅하기 더 쉽습니다.

## 방법 3: Toolbar Button Choice 기본 항목 선택

**Button Choice**는 드롭다운으로 액션을 고르는 Toolbar 버튼입니다. 먼저 Component Configuration(Global Toolbar)에 만들고, 런타임에 기본 항목을 지정합니다.

```abap
TRY.
    lo_fpm_ovp->get_toolbar_element(
      EXPORTING iv_toolbar_element_id = 'DOC_TYPE'
      IMPORTING es_toolbar_element    = DATA(ls_element) ).

    lo_fpm_ovp->if_fpm_ovp~get_toolbar_button_choice(
      EXPORTING iv_toolbar_element_id         = ls_element-element_id
      IMPORTING es_toolbar_button_choice      = DATA(ls_choice)
                et_toolbar_button_choice_item = DATA(lt_items) ).

    IF ls_choice-selected_action_item IS INITIAL.
      READ TABLE lt_items INTO DATA(ls_item) WITH KEY text = 'DC'.
      IF sy-subrc = 0.
        ls_choice-selected_action_item = ls_item-action_id.
      ENDIF.

      lo_fpm_ovp->if_fpm_ovp~change_toolbar_button_choice(
        is_toolbar_button_choice      = ls_choice
        it_toolbar_button_choice_item = lt_items ).
    ENDIF.

  CATCH cx_fpm_floorplan INTO DATA(lx_fpm).
    DATA(lv_msg) = lx_fpm->get_text( ).
ENDTRY.
```

## 주의점

- **항목 이벤트를 바로 발생시키면 실패합니다.** 같은 Roundtrip에서 `io_ovp->get_event( )->create_by_id( ... )`와 `set_event( )`로 항목 이벤트를 만들면 *"No valid target content area found"* 오류가 났습니다. 원인은 찾지 못했습니다(검증 필요). 위처럼 항목을 미리 선택하는 방식은 동작합니다.
- **Hidden 값.** `HIDDEN = 'T'`면 UIBB가 숨겨집니다. 다른 옵션은 릴리스의 `HIDDEN` 필드 도메인 값을 확인하세요(검증 필요).
- **ID는 Configuration 기준.** Content Area ID(`PAGE_1`), UIBB `CONFIG_ID`, Toolbar Element ID는 Component Configuration과 정확히 같아야 합니다.

## Clean Core 관점

| 방식 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| Custom FPM 앱의 Application Controller + FPM 런타임 API | Level B (추정) | 문서화된 Classic FPM 인터페이스. |
| 같은 로직을 SAP 표준 FPM 앱에 (Enhancement로) 적용 | Level C/D | 연결 방식에 따라 다름. Implicit Enhancement는 Level D. |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.

## 참고자료

- [Changing title of FPM OVP at runtime (SAP Q&A)](https://answers.sap.com/questions/9296514/changing-title-fpm-ovp-at-runtime.html)
- [Guideline – BOPF & FBI (SAP Help)](https://help.sap.com/docs/SAP_BS_Foundation/69204b1f7ed84d40989e2368811f052d/d5f4a367c06d4065b53d5366d6e66c93.html)
