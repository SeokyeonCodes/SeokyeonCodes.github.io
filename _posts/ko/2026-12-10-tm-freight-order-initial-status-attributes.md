---
title: "Freight Order 커스텀 상태 필드에 초기값 넣기 (TOR ROOT Determination)"
date: 2026-12-10 21:00:00 +0900
categories: [Freight Order, Enhancement]
tags: [bopf, determination, tor, status, abap, clean-core]
mermaid: true
lang: ko
---

## 요약

Freight Order, Freight Booking, Freight Unit 같은 운송 문서에 직접 추가한 상태 필드가 문서 생성 시점부터 기본값을 갖게 하려면, **TOR ROOT 노드**의 초기 상태 로직을 보면 됩니다.

| 항목 | 값 |
| --- | --- |
| Business Object | `/SCMTMS/TOR` |
| Node | `ROOT` |
| Determination | `DET_ROOT_AC` |
| 구현 클래스 | `/SCMTMS/CL_TOR_D_ROOT_AC` |
| 메서드 | `SET_INITIAL_STATUS_ATTRIBUTES` |

표준 TM은 이 메서드에서 Lifecycle, Execution, Planning 등 자체 상태값을 세팅합니다. 커스텀 기본값도 같은 자리에 두면 "초기 상태" 로직이 한 곳에 모여서 다음 담당자가 찾기 쉽습니다.

> SAP 클래스를 직접 Enhancement 하기 전에, TOR ROOT 노드에 **별도 Determination을 추가하는 방법**(아래 방법 B)을 먼저 검토하세요. 유지보수가 쉽고 Clean Core 관점에서도 유리합니다.
{: .prompt-tip }

## 배경: TM은 초기값을 어떻게 세팅하나

S/4HANA TM의 운송 문서는 모두 하나의 BOPF Business Object `/SCMTMS/TOR`(Transportation Order)의 인스턴스입니다. 자동으로 채워지는 필드는 **Determination**이 세팅합니다. Determination은 특정 조건(예: ROOT 인스턴스 생성 후)이 만족되면 BOPF가 호출하는 작은 로직 단위입니다.

```mermaid
flowchart LR
  A[사용자 또는 프로그램이<br/>Freight Order 생성] --> B[BOPF: ROOT 인스턴스 생성]
  B --> C{생성 시 트리거되는<br/>Determination}
  C --> D[DET_ROOT_AC<br/>/SCMTMS/CL_TOR_D_ROOT_AC]
  D --> E[SET_INITIAL_STATUS_ATTRIBUTES<br/>표준 상태값]
  C --> F[커스텀 Determination<br/>ZCL_..._D_INIT_STATUS]
  E --> G[초기 상태값이 채워진<br/>ROOT 저장]
  F --> G
```

커스텀 상태 필드는 보통 Append Structure(또는 Custom Field)로 ROOT 노드에 추가합니다. 누가 채워주지 않으면 빈 값으로 남기 때문에 Determination이 필요합니다.

## Step-by-Step

### 1. BOPF 모델에서 Determination 찾기

1. 트랜잭션 `/BOBF/CONF_UI`(BOPF Configuration UI, 조회용)를 실행합니다.
2. Business Object `/SCMTMS/TOR` → Node `ROOT` → **Determinations**를 엽니다.
3. `DET_ROOT_AC`를 찾아 구현 클래스 `/SCMTMS/CL_TOR_D_ROOT_AC`를 확인합니다.
4. 트리거 조건(Create/Update)과 Determination 시점을 확인합니다. 커스텀 기본값도 같은 조건에서 돌아야 생성 시점에 반영됩니다.

> `DET_ROOT_AC`의 정확한 트리거 조건은 릴리스마다 다를 수 있습니다. 사용하는 시스템에서 직접 확인하세요(검증 필요).
{: .prompt-warning }

### 2. 방법 A: `SET_INITIAL_STATUS_ATTRIBUTES` Enhancement

가장 빠른 방법은 표준 메서드 끝에 Enhancement(Implicit Enhancement 또는 Post-Method Exit)를 만드는 것입니다.

1. `SE24`(또는 ADT)에서 클래스 `/SCMTMS/CL_TOR_D_ROOT_AC`를 엽니다.
2. 메서드 `SET_INITIAL_STATUS_ATTRIBUTES`로 이동합니다.
3. 메서드 끝에 Enhancement Implementation(또는 Post-Exit)을 만듭니다.
4. 호출 측에서 넘긴 값을 덮어쓰지 않도록, 필드가 비어 있을 때만 값을 넣습니다.

메서드 시그니처는 릴리스마다 다르므로 아래 코드는 개념 예시입니다. 실제 시스템의 파라미터 이름에 맞춰 바꿔 쓰세요.

```abap
" SET_INITIAL_STATUS_ATTRIBUTES 끝부분 Enhancement 안
" <ls_root>는 표준 로직이 처리 중인 ROOT 라인을 뜻함
IF <ls_root>-zz_custom_status IS INITIAL.
  <ls_root>-zz_custom_status = zif_tm_status_c=>sc_custom_status-open.
ENDIF.
```

### 3. 방법 B: 별도 Determination 추가 (권장)

SAP 클래스를 건드리지 않고 **BOPF Enhancement Workbench**(`/BOBF/CUST_UI`)로 ROOT 노드에 Determination을 추가합니다.

1. `/BOBF/CUST_UI`에서 `/SCMTMS/TOR`용 Enhancement Object를 만듭니다(없는 경우).
2. `ROOT` 노드에 새 Determination(예: `ZDET_ROOT_INIT_STATUS`)을 생성합니다.
3. 트리거 조건: ROOT **Create**. 저장 전에 실행되는 Determination 시점을 고릅니다.
4. `/BOBF/IF_FRW_DETERMINATION`을 구현하는 클래스를 만듭니다.

```abap
METHOD /bobf/if_frw_determination~execute.
  DATA lt_root TYPE /scmtms/t_tor_root_k.

  io_read->retrieve(
    EXPORTING iv_node = is_ctx-node_key
              it_key  = it_key
    IMPORTING et_data = lt_root ).

  LOOP AT lt_root REFERENCE INTO DATA(lr_root)
       WHERE zz_custom_status IS INITIAL.
    lr_root->zz_custom_status = zif_tm_status_c=>sc_custom_status-open.

    io_modify->update(
      iv_node           = is_ctx-node_key
      iv_key            = lr_root->key
      is_data           = lr_root
      it_changed_fields = VALUE #( ( |ZZ_CUSTOM_STATUS| ) ) ).
  ENDLOOP.
ENDMETHOD.
```

5. 특정 문서 유형(예: 도로 운송 Freight Order)에만 적용하려면 값을 넣기 전에 `TOR_TYPE` 또는 `TOR_CAT`을 확인합니다.

## 주의점

- **덮어쓰지 않기.** 항상 `IS INITIAL`을 먼저 확인하세요. 복사나 인터페이스로 생성된 문서는 이미 값이 있을 수 있습니다.
- **문서 카테고리 확인.** `/SCMTMS/TOR`에는 Freight Unit, Freight Order, Freight Booking 등이 모두 들어 있습니다. 일부에만 의미 있는 상태라면 `TOR_CAT`으로 거르세요.
- **Determination 실행 순서.** 표준 상태값이 먼저 세팅되어야 한다면, Enhancement Workbench에서 커스텀 Determination이 `DET_ROOT_AC`에 의존하도록 설정합니다.
- **상태 vs 일반 필드.** 이 "상태"로 액션이나 블록을 제어하려는 것이라면, 커스텀 필드를 만들기 전에 표준 상태나 Blocking Reason으로 해결되는지 먼저 보세요.

## Clean Core 관점

| 방식 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| 방법 A: SAP 클래스 Implicit Enhancement | Level D (비권장) | SAP가 Implicit Enhancement를 비권장 기법으로 분류. 업그레이드마다 재테스트 필요. |
| 방법 B: `/SCMTMS/TOR`에 커스텀 Determination | Level C (추정) | Released API가 아닌 SAP 내부 BOPF 객체 사용. ATC Clean Core 체크로 확인 필요(검증 필요). |
| Custom Fields 앱 + Released BAdI로 값 세팅 | Level A/B (가능한 경우) | TM이 해당 필드에 Released 확장 포인트를 제공할 때만 가능. 릴리스별 확인 필요. |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.

## 참고자료

- [Extend SAP S/4HANA Cloud the right way: clean and clear (SAP News)](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)
- SAP Help: *Business Object Processing Framework* (BOPF Enhancement Workbench)
