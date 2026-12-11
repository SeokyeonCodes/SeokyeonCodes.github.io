---
title: "ABAP: 공장 달력(SCAL)으로 근무일 계산·더하기"
date: 2026-12-11 20:10:00 +0900
categories: [Development, ABAP Snippets]
tags: [factory-calendar, scal, date, abap]
mermaid: true
lang: ko
---

## 요약

납기나 리드타임을 근무일 기준으로 계산하려면 트랜잭션 `SCAL`에서 관리하는 **공장 달력(Factory Calendar)**을 씁니다.

- `DATE_CONVERT_TO_FACTORYDATE`: 달력 날짜를 *Factory Date*(근무일만 세는 일련번호)로 바꾸고, 그 날이 근무일인지 알려 줍니다.
- `FACTORYDATE_CONVERT_TO_DATE`: Factory Date를 다시 달력 날짜로 바꿉니다.

이 두 개면 "근무일 N일 더하기"와 "두 날짜 사이 근무일 수 세기"가 단순한 덧셈·뺄셈이 됩니다.

## 배경

공장 달력은 어떤 날이 근무일인지(요일, 공휴일 달력의 공휴일, 특별 규칙)를 정의합니다. `SCAL`에서 관리하고 권한 객체는 `S_TCODE`, `S_CALENDAR`입니다. TM의 Selection Profile이나 Location에서도 쓰이기 때문에, 커스텀 코드에서도 같은 달력을 쓰면 날짜 계산이 일관됩니다.

```mermaid
flowchart LR
  D1[달력 날짜] -->|DATE_CONVERT_TO_FACTORYDATE| F1[Factory Date 번호]
  F1 -->|+ N 근무일| F2[Factory Date 번호]
  F2 -->|FACTORYDATE_CONVERT_TO_DATE| D2[달력 날짜]
```

## Step-by-Step

### 1. 달력 확인

`SCAL`에서 사용할 공장 달력 ID를 열고 유효 기간을 확인합니다. 기간 밖 날짜는 `DATE_AFTER_RANGE` / `DATE_BEFORE_RANGE` 예외가 납니다.

### 2. 근무일 N일 더하기

```abap
DATA: lv_factdate TYPE scal-facdate,
      lv_result   TYPE sy-datum.

CALL FUNCTION 'DATE_CONVERT_TO_FACTORYDATE'
  EXPORTING
    correct_option      = '+'          " non-working day → next working day
    date                = lv_start
    factory_calendar_id = lv_calid     " your factory calendar ID
  IMPORTING
    factorydate         = lv_factdate
  EXCEPTIONS
    OTHERS              = 1.
IF sy-subrc <> 0.
  RETURN.
ENDIF.

lv_factdate = lv_factdate + lv_working_days.

CALL FUNCTION 'FACTORYDATE_CONVERT_TO_DATE'
  EXPORTING
    factorydate         = lv_factdate
    factory_calendar_id = lv_calid
  IMPORTING
    date                = lv_result
  EXCEPTIONS
    OTHERS              = 1.
```

### 3. 두 날짜 사이 근무일 수

```abap
DATA: lv_fd_from TYPE scal-facdate,
      lv_fd_to   TYPE scal-facdate.

CALL FUNCTION 'DATE_CONVERT_TO_FACTORYDATE'
  EXPORTING correct_option = '+' date = lv_from factory_calendar_id = lv_calid
  IMPORTING factorydate    = lv_fd_from
  EXCEPTIONS OTHERS = 1.

CALL FUNCTION 'DATE_CONVERT_TO_FACTORYDATE'
  EXPORTING correct_option = '-' date = lv_to factory_calendar_id = lv_calid
  IMPORTING factorydate    = lv_fd_to
  EXCEPTIONS OTHERS = 1.

DATA(lv_working_days) = lv_fd_to - lv_fd_from.   " working days from LV_FROM to LV_TO
```

시작일과 종료일을 포함할지는 업무 규칙입니다. `correct_option`과 +1/−1로 규칙에 맞추세요.

### 4. 대안: 하루씩 도는 방식

원래 노트의 코드는 시작일부터 하루씩 이동하면서 `DATE_CONVERT_TO_FACTORYDATE`의 `WORKINGDAY_INDICATOR`로 근무일을 판단하고, `RP_CALC_DATE_IN_INTERVAL`로 날짜를 넘겼습니다. 동작은 하지만 하루마다 FM을 호출합니다. 위의 Factory Date 계산은 기간과 상관없이 호출 두 번이면 됩니다.

## 주의점

- **달력 유효 기간.** 공장 달력에는 유효 연도(From/To)가 있습니다. 매년 연장하지 않으면 새해에 날짜 계산이 실패합니다.
- **어떤 달력을 쓸지.** ID를 하드코딩하지 말고 해당 Location이나 Plant의 달력을 쓰세요.
- **Time Zone.** Factory Date는 시간 없는 날짜입니다. TM 타임스탬프는 먼저 Location의 현지 날짜로 바꾸세요.

## Clean Core 관점

| 방식 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| `DATE_CONVERT_TO_FACTORYDATE` / `FACTORYDATE_CONVERT_TO_DATE` | Level B (추정) | 널리 쓰이는 Classic FM. |
| ABAP Cloud: `CL_FHC_CALENDAR_RUNTIME` (`create_factorycalendar_runtime`, `add_workingdays_to_date`) | Level A | [SAP ABAP Environment 튜토리얼](https://developers.sap.com/tutorials/abap-environment-use-factory-calendar.html)에서 쓰는 Released API. On-premise 릴리스에서 사용 가능한지 확인 필요(검증 필요). |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.
