---
title: "Charge Calculation: 중간 경유지 기준 Custom Calculation Base 만들기"
date: 2026-12-11 18:00:00 +0900
categories: [Charge Management, Enhancement]
tags: [charge-calculation, calculation-base, tcc, freight-order, abap, clean-core]
mermaid: true
lang: ko
---

## 요약

표준 Calculation Base는 출발지·도착지 Location 기준으로 Rate Table을 찾을 수 있지만, 경로 중간의 경유지는 기준으로 쓸 수 없습니다. "Stage 2가 시작되는 Location"을 운임 기준으로 써야 한다면 **Custom Calculation Base**를 만듭니다.

1. SPRO에서 새 Calculation Base를 정의합니다.
2. Communication Structure `/SCMTMS/S_TCC_COMM_CALC_BASE`에 필드를 추가합니다.
3. `/SCMTMS/IF_TCC_CALC_BASE`를 구현하는 Helper Class를 만들고 `GET_CALC_BASE_VALUES`에서 값을 채웁니다.
4. Calculation Base에 필드와 Helper Class를 지정합니다(Data Source Binding).

그 다음부터는 Scale이나 Rate Table에서 표준 Base처럼 사용할 수 있습니다.

## 배경

Charge Calculation에서 **Calculation Base**는 엔진이 Scale이나 Rate Table에서 찾는 기준값입니다(중량, 거리, 출발지, 도착지 등). **Data Source Binding**은 각 Calculation Base가 어디서 값을 가져오는지 정합니다. Communication Structure의 필드이고, 필요하면 값을 계산하는 Helper Class를 붙입니다.

이 예시의 요구사항은 이랬습니다. 내륙운송 매입 운임을 계산할 때 Freight Order나 Freight Booking에 Stage가 2개 이상이면, 최종 목적지가 아니라 **중간 경유지(Intermediate Stop)** 기준으로 Tariff를 정해야 했습니다.

| Stage | 출발 | 도착 |
| --- | --- | --- |
| 1 | Seoul | Busan |
| 2 | Busan | Ulsan |
| 3 | Ulsan | Pohang |

표준 로직은 도착지 *Pohang* 기준 운임을 찾습니다. 현업은 Stage 2의 출발지인 *Busan* 기준 운임을 원했습니다.

```mermaid
flowchart LR
  A["FO / FB<br/>운임 계산"] --> B[Data Source Binding<br/>ZINTERMEDIATE_STOP]
  B --> C[Helper Class<br/>GET_CALC_BASE_VALUES]
  C --> D["Stage 조회<br/>/SCMTMS/CL_TOR_HELPER_STAGE"]
  D --> E[Stage 2 출발 Location]
  E --> F[Location ID와<br/>UUID 반환]
  F --> G["Scale / Rate Table 조회"]
```

## Step-by-Step

### Step 1. Calculation Base 정의

SPRO: *Transportation Management → Basic Functions → Charge Calculation → Data Source Binding → Define Calculation Bases*

새 Calculation Base를 만듭니다(예: `ZINTERMEDIATE_STOP`). Scale에서 표준 Location Base와 똑같이 동작하도록 데이터 타입, 단위 처리 등은 표준 Location Base와 같게 설정합니다.

### Step 2. Communication Structure 확장

`/SCMTMS/S_TCC_COMM_CALC_BASE`에 Append Structure로 Custom 필드를 추가합니다. 엔진은 이 필드에서 Calculation Base 값을 읽습니다.

### Step 3. Helper Class 생성

`/SCMTMS/IF_TCC_CALC_BASE`를 구현하는 클래스를 만듭니다. 채워야 하는 메서드는 `GET_CALC_BASE_VALUES` 하나입니다.

표준 Location Base를 SAP가 어떻게 구현했는지 보려면 `/SCMTMS/CL_TCC_CB_LOCATION_ID`를 참고하세요. Location 유형 Calculation Base를 만들 때 가장 좋은 템플릿입니다.

### Step 4. Data Source Binding

SPRO의 Calculation Base 설정으로 돌아가 다음을 지정합니다.

- **Field**: Step 2에서 추가한 Custom 필드
- **Helper Class**: Step 3에서 만든 클래스

### Step 5. Scale에서 사용

`ZINTERMEDIATE_STOP`을 Base로 쓰는 Scale을 만들거나 수정하고 Location별 운임을 등록합니다. 그 다음 Stage가 3개인 테스트 Freight Order에서 운임을 재계산합니다.

## Helper Class

로직은 세 부분입니다. 문서의 Stage를 읽고, Stage 2를 고르고, 그 출발 Location을 반환합니다.

```abap
METHOD /scmtms/if_tcc_calc_base~get_calc_base_values.

  DATA: lt_stage TYPE /scmtms/t_tor_stage,
        lt_key   TYPE /bobf/t_frw_key.

  " 1. 운송 문서의 Stage 조회 (Stage 순서대로 정렬됨)
  lt_key = CORRESPONDING #( it_requests MAPPING key = key ).

  /scmtms/cl_tor_helper_stage=>get_stage(
    EXPORTING it_root_key = lt_key
    IMPORTING et_stage    = lt_stage ).

  " 2. 중간 경유지 = Stage 2의 출발 Location
  READ TABLE lt_stage ASSIGNING FIELD-SYMBOL(<ls_stage>) INDEX 2.
  IF sy-subrc <> 0.
    RETURN.   " Stage가 하나뿐인 문서: 중간 경유지 없음
  ENDIF.

  " 3. Location을 Calculation Base 값으로 반환
  LOOP AT it_calc_base_keys ASSIGNING FIELD-SYMBOL(<ls_calc_base_key>).
    READ TABLE ct_calc_base_values ASSIGNING FIELD-SYMBOL(<ls_value>)
         WITH TABLE KEY calc_base_key COMPONENTS calc_base_key = <ls_calc_base_key>.
    CHECK sy-subrc = 0.

    <ls_value>-qty_value_char = <ls_stage>-source_stop-log_locid.     " Location ID
    <ls_value>-qty_value_raw  = <ls_stage>-source_stop-log_loc_uuid.  " Location UUID
  ENDLOOP.

ENDMETHOD.
```

Location ID 외에 다른 정보(예: Location 속성)가 필요하면, `source_stop-log_loc_uuid`를 키로 `/SCMTMS/IF_LOCATION_C=>SC_BO_KEY`의 서비스 매니저로 `ROOT` 노드를 조회하면 됩니다.

## 결과

| | 운임 조회 기준 |
| --- | --- |
| 기존 | 도착지 (Pohang) |
| 개선 후 | 중간 경유지 (Busan) |

## 주의점

- **한 번에 여러 문서가 들어오는 경우.** 엔진은 `IT_REQUESTS`로 문서를 여러 건 넘길 수 있습니다. 예시 코드는 모든 문서의 Stage를 한 테이블에 읽고 2번째 줄을 쓰기 때문에 문서가 한 건일 때만 맞습니다. 대량 계산이라면 문서(Root Key)별로 Stage를 나누고 결과를 각 문서의 Calculation Base 값에 매핑해야 합니다(검증 필요: 사용하는 릴리스에서 `CT_CALC_BASE_VALUES`가 각 Request와 어떻게 연결되는지 확인).
- **"Stage 2"는 업무 규칙입니다.** 이 예시의 경로 패턴에서만 맞습니다. Pre-carriage 같은 다른 패턴이 있다면 어떤 Stop을 중간 경유지로 볼지 정하고 그 규칙을 코드에 명시하세요.
- **Stage가 하나인 문서.** Stage 2가 없으면 값이 반환되지 않습니다. Scale에 기본값을 두지 않으면 Charge Line 계산이 실패합니다.

## Clean Core 관점

| 구성 요소 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| SPRO의 Calculation Base + Data Source Binding | 설정 | SAP가 이 용도로 제공하는 확장 지점입니다. |
| `/SCMTMS/IF_TCC_CALC_BASE` 구현 Helper Class | Level C (추정) | Released API가 아닌 TM 내부 인터페이스와 Helper(`/SCMTMS/CL_TOR_HELPER_STAGE`) 사용. ATC Clean Core 체크로 확인 필요(검증 필요). |
| `/SCMTMS/S_TCC_COMM_CALC_BASE` Append | Level C (추정) | SAP 구조체에 대한 Classic DDIC Append. |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.

## 참고자료

- [SAP Transportation Management – SAP Help Portal](https://help.sap.com/docs/SAP_TRANSPORTATION_MANAGEMENT)
- 비교용 표준 Helper Class: `/SCMTMS/CL_TCC_CB_LOCATION_ID`
