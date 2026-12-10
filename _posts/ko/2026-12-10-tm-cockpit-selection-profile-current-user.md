---
title: "Transportation Cockpit: 로그인 사용자 기준으로 Selection Profile 필터링하기"
date: 2026-12-10 21:10:00 +0900
categories: [Planning, Enhancement]
tags: [transportation-cockpit, selection-profile, abap, enhancement, clean-core]
mermaid: true
lang: ko
---

## 요약

Transportation Cockpit의 Selection Profile은 **Additional Selection Attributes**에 고정값만 넣을 수 있습니다. 그래서 "내가 담당하는 Freight Unit만 보기" 같은 프로파일을 만들려면 플래너마다 프로파일을 따로 만들어야 합니다.

해결 방법은 프로파일에 `SY-UNAME` 같은 플레이스홀더를 저장해 두고, 쿼리 실행 직전에 로그인 사용자 ID로 바꿔치기하는 것입니다. 이때 쓰는 지점은 다음과 같습니다.

| 항목 | 값 |
| --- | --- |
| 클래스 | `/SCMTMS/CL_PROF_ACC` (Get Selections for Profiles) |
| 메서드 | `GET_SEL_OPT_ADD` |
| 파라미터 | `CT_SELOPT_ADD` (Changing, 추가 선택 조건) |

이렇게 하면 프로파일 하나를 모든 플래너가 같이 쓸 수 있습니다.

## 배경

Selection Profile은 Cockpit에 어떤 문서(Freight Unit, Freight Order, Freight Booking, Transportation Unit)를 불러올지 정합니다. 조건은 세 가지로 나뉩니다([SAP Learning: Selection and Planning Profiles](https://learning.sap.com/courses/planning-and-execution-in-sap-s-4hana-transportation-management/selection-and-planning-profiles)).

- **시간 조건**: Demand Horizon. 절대 기간 또는 오늘 기준 상대 기간.
- **지역 조건**: 출발지·도착지 Location 또는 Zone.
- **추가 선택 조건**: 선택한 Business Object의 아무 필드에 조건을 거는 것(예: `RESP_PERSON = ...`). DB 쿼리 조건으로 변환됩니다.

고정값이 문제가 되는 곳이 세 번째 조건입니다.

```mermaid
sequenceDiagram
  participant P as 플래너
  participant C as Transportation Cockpit
  participant A as /SCMTMS/CL_PROF_ACC
  participant Q as TOR Query
  P->>C: "내 FU" 프로파일로 Cockpit 열기
  C->>A: Selection Profile 읽기
  A->>A: GET_SEL_OPT_ADD<br/>LOW = 'SY-UNAME' → sy-uname
  A->>Q: RESP_PERSON = 현재 사용자로 조회
  Q-->>C: 본인 담당 Freight Unit만 반환
```

## Step-by-Step

### 1. Selection Profile 준비

1. Freight Unit용 Selection Profile을 만들거나 엽니다.
2. **Additional Selection Attributes**에 조건을 추가합니다.
   - Business Object: Freight Unit
   - 필드: `RESP_PERSON` (담당자)
   - Sign/Option: `I` / `EQ`
   - Low 값: 문자 그대로 `SY-UNAME`

Enhancement 전에는 이 프로파일이 "SY-UNAME"이라는 사용자를 찾기 때문에 결과가 없습니다. 이 단계에서는 정상입니다.

> Selection Profile 관리 메뉴 경로는 릴리스와 UI(SAP GUI 메뉴, NWBC, Fiori Launchpad)에 따라 다릅니다. 사용하는 시스템 기준으로 찾으세요(검증 필요).
{: .prompt-info }

### 2. `GET_SEL_OPT_ADD` Enhancement

1. `SE24` 또는 ADT에서 `/SCMTMS/CL_PROF_ACC`를 열고 `GET_SEL_OPT_ADD` 메서드로 이동합니다.
2. 메서드 끝에 Enhancement(Implicit Enhancement 또는 Post-Exit)를 만듭니다.
3. `CT_SELOPT_ADD`의 플레이스홀더를 바꿉니다.

```abap
LOOP AT ct_selopt_add ASSIGNING FIELD-SYMBOL(<ls_selopt_add>).
  CASE <ls_selopt_add>-attribute_name.
    WHEN /scmtms/if_tor_c=>sc_query_attribute-stop_successor-fu_stage_data_by_attr-resp_person.
      " 프로파일의 플레이스홀더 → 로그인 사용자로 교체
      IF <ls_selopt_add>-low = 'SY-UNAME'.
        <ls_selopt_add>-low = sy-uname.
      ENDIF.
    WHEN OTHERS.
      CONTINUE.
  ENDCASE.
ENDLOOP.
```

위 Attribute 상수는 Freight Unit Stage 데이터 쿼리용입니다. 다른 쿼리나 Business Object로 만든 프로파일이라면 `/SCMTMS/IF_TOR_C=>SC_QUERY_ATTRIBUTE`에서 맞는 상수를 찾으세요.

### 3. 선택: 플레이스홀더 확장

같은 패턴으로 다른 "상대값"도 지원할 수 있습니다. 플레이스홀더는 한 곳에 모아 두어야 플래너가 무엇을 쓸 수 있는지 알 수 있습니다.

```abap
LOOP AT ct_selopt_add ASSIGNING FIELD-SYMBOL(<ls_sel>).
  CASE <ls_sel>-low.
    WHEN 'SY-UNAME'.
      <ls_sel>-low = sy-uname.
    WHEN 'SY-DATUM'.
      <ls_sel>-low = sy-datum.
  ENDCASE.
ENDLOOP.
```

Attribute 이름 대신 값으로 바꾸면 코드는 짧지만 모든 Attribute에 적용됩니다. 어느 쪽으로 할지 정하고 문서로 남기세요.

### 4. 테스트

1. 서로 다른 Freight Unit을 담당하는 플래너 두 명으로 각각 로그인합니다.
2. 같은 프로파일로 Cockpit을 엽니다.
3. 각자 본인 담당 Freight Unit만 보이면 성공입니다.

## 주의점

- **대문자.** 프로파일 값은 보통 대문자로 저장됩니다. 저장된 그대로 `'SY-UNAME'`과 비교하세요.
- **백그라운드 작업.** 같은 프로파일을 백그라운드 플래닝(예: VSR Optimization)에서 쓰면 `sy-uname`은 플래너가 아니라 Job 사용자입니다.
- **조회 범위일 뿐.** 이 방법은 불러오는 데이터만 바꿀 뿐, 수정 권한을 막지는 않습니다. 접근 통제는 권한으로 하세요.

## Clean Core 관점

| 방식 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| `/SCMTMS/CL_PROF_ACC` Implicit Enhancement / Post-Exit | Level D (비권장) | SAP 내부 클래스 동작 변경. 업그레이드마다 재테스트 필요. |
| Selection Profile 처리용 Released BAdI | Level A/B | 릴리스에서 제공한다면 이쪽이 우선. 클래스 Enhancement 전에 Planning 영역 BAdI를 먼저 찾아보세요(검증 필요). |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.

## 참고자료

- [Selection and Planning Profiles (SAP Learning)](https://learning.sap.com/courses/planning-and-execution-in-sap-s-4hana-transportation-management/selection-and-planning-profiles)
- [TKS #12: Enhancing buttons in the Transportation Cockpit (SAP Community)](https://community.sap.com/t5/supply-chain-management-blog-posts-by-sap/tks-12-enhancing-buttons-in-the-transportation-cockpit-the-future-of/ba-p/13533151)
- [Extend SAP S/4HANA Cloud the right way (SAP News)](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)
