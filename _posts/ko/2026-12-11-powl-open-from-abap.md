---
title: "POWL: WDY_EXECUTE_IN_PLACE로 ABAP에서 TM 워크리스트 열기"
date: 2026-12-11 18:40:00 +0900
categories: [UI, POWL]
tags: [powl, web-dynpro, fpm, navigation, abap]
mermaid: true
lang: ko
---

## 요약

직접 만든 화면(FPM 앱, ALV 리포트, 어느 버튼이든)에서 *Freight Order* 같은 TM 워크리스트로 이동하려면, Function Module `WDY_EXECUTE_IN_PLACE`로 표준 POWL Web Dynpro 애플리케이션을 호출합니다.

- 애플리케이션: `/SCMTMS/WDA_POWL_OVP`
- 필수 URL 파라미터: `applid` = POWL Application ID (예: `SCMTMS_POWL_OM_FWO`)
- 선택: 직접 정의한 파라미터. POWL Enhancement에서 읽어 기본 탭, View 등을 제어할 수 있습니다.

## 배경

TM 워크리스트(POWL, *Personal Object Worklist*)는 모두 하나의 Web Dynpro/FPM 애플리케이션에서 실행됩니다. 어떤 워크리스트가 보일지는 **POWL Application ID**(`applid`)가 결정합니다. 트랜잭션 `POWL_COCKPIT`에서 Application ID와 Query 목록을 볼 수 있습니다.

```mermaid
flowchart LR
  A[ABAP 코드] -->|application + parameters| B[WDY_EXECUTE_IN_PLACE]
  B --> C["/SCMTMS/WDA_POWL_OVP<br/>applid=SCMTMS_POWL_OM_FWO"]
  C --> D[Freight Order 워크리스트]
  C -.->|커스텀 파라미터| E[POWL Enhancement에서<br/>FPM App 파라미터로 읽기]
```

## Step-by-Step

### 1. Application ID 확인

`POWL_COCKPIT`에서 열고 싶은 워크리스트를 찾아 Application ID를 확인합니다.

### 2. 애플리케이션 호출

```abap
DATA: lt_parameters TYPE tihttpnvp,
      lv_out_url    TYPE string.

lt_parameters = VALUE #(
  ( name = `applid`   value = `SCMTMS_POWL_OM_FWO` )   " mandatory: which POWL
  ( name = `TEST_KEY` value = `TEST_VALUE` ) ).        " optional: your own parameter

CALL FUNCTION 'WDY_EXECUTE_IN_PLACE'
  EXPORTING
    application         = '/SCMTMS/WDA_POWL_OVP'   " standard POWL application
    parameters          = lt_parameters
  IMPORTING
    out_url             = lv_out_url
  EXCEPTIONS
    invalid_application = 1
    browser_not_started = 2
    action_cancelled    = 3
    OTHERS              = 4.
IF sy-subrc <> 0.
  MESSAGE 'Worklist could not be opened' TYPE 'S' DISPLAY LIKE 'E'.
ENDIF.
```

`lv_out_url`에는 생성된 URL이 들어옵니다. Fiori 타일이나 메일의 링크로도 쓸 수 있습니다.

### 3. 커스텀 파라미터 읽기 (선택)

POWL Enhancement 안에서는 FPM 애플리케이션 파라미터로 값을 읽습니다.

```abap
DATA lv_value TYPE string.
cl_fpm_factory=>get_instance( )->mo_app_parameter->get_value(
  EXPORTING iv_key   = 'TEST_KEY'
  IMPORTING ev_value = lv_value ).
```

이 파라미터를 활용하는 예는 [Query Tab과 View를 타일별로 지정하기](/posts/powl-default-query-tab-and-view/) 글에 있습니다.

## 주의점

- **`applid`는 URL에서 대소문자를 구분**하며 `POWL_COCKPIT`에 있어야 합니다. 없으면 빈 화면이 나옵니다.
- **SAP GUI와 브라우저.** SAP GUI에서는 GUI 설정에 따라 앱이 GUI 안에서 열리거나 브라우저로 열립니다. 실제 사용자 환경에서 테스트하세요.
- **권한**은 그대로 적용됩니다. POWL Type 권한이 없는 사용자에게는 Query가 보이지 않습니다.

## Clean Core 관점

| 방식 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| Classic ABAP에서 `WDY_EXECUTE_IN_PLACE` 호출 | Level B (추정) | 널리 쓰이는 Classic Web Dynpro API. Cloudification Repository에서 확인 필요(검증 필요). |
| Fiori Launchpad Intent 기반 내비게이션 (Semantic Object/Action) | Level A | 출발 앱이 Fiori 앱이라면 이쪽을 권장. |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.

## 참고자료

- [POWL: how to configure a custom TM query as a functional consultant (SAP Community)](https://community.sap.com/t5/supply-chain-management-blog-posts-by-members/powl-how-to-configure-a-custom-tm-query-as-a-functional-consultant/ba-p/14268633)
