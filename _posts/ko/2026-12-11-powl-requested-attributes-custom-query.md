---
title: "POWL: Custom Query에서 IT_REQUESTED_ATTRIBUTES가 사용자 컬럼 변경을 반영하지 않을 때"
date: 2026-12-11 19:00:00 +0900
categories: [UI, POWL]
tags: [powl, troubleshooting, performance, configuration]
mermaid: true
lang: ko
---

## 요약

**증상:** TM 표준 워크리스트(예: Freight Order)를 기반으로 만든 Custom POWL Query에서, 사용자가 어떤 컬럼을 표시하든 `DO_QUERY`의 `IT_REQUESTED_ATTRIBUTES`에는 Feeder의 `GET_FIELD_CATALOG`에서 `VISIBLE = 'X'`로 정의한 필드만 들어옵니다.

**원인:** Component Configuration `/SCMTMS/POWL_UI_COMP`에 Custom POWL Type이 **`READ_VISIBLE_COLUMNS`**(`readVisibleColumn`)와 함께 등록되어 있지 않습니다.

**해결:** `/SCMTMS/POWL_UI_COMP`를 Enhancement해서 Custom POWL Type을 추가하고 `readVisibleColumn`을 체크합니다.

## 배경

표준 POWL에서는 사용자가 톱니바퀴(설정) 아이콘으로 표시할 컬럼을 고를 수 있습니다. POWL은 현재 화면에 표시 중인 컬럼 목록을 `DO_QUERY`의 `IT_REQUESTED_ATTRIBUTES`로 Query 클래스에 넘깁니다. 잘 만든 Query는 이 컬럼만 조회하기 때문에, 데이터가 많은 워크리스트에서는 성능 차이가 큽니다.

```mermaid
flowchart LR
  U[사용자가 컬럼 변경<br/>톱니바퀴 아이콘] --> P[POWL UI]
  P --> C{"POWL Type에<br/>READ_VISIBLE_COLUMNS = X?"}
  C -->|Yes| A["IT_REQUESTED_ATTRIBUTES<br/>= 표시 중인 컬럼"]
  C -->|No| B["IT_REQUESTED_ATTRIBUTES<br/>= Field Catalog의 VISIBLE='X'"]
  A --> Q[DO_QUERY]
  B --> Q
```

## Step-by-Step 해결

1. 실행 중인 표준 워크리스트에서 마우스 오른쪽 클릭으로 Component Configuration **`/SCMTMS/POWL_UI_COMP`**를 엽니다(또는 Configuration Editor에서 직접 엽니다).
2. SAP Configuration을 직접 바꾸지 말고 **Enhancement**를 만듭니다.
3. POWL Type 목록에 **Custom POWL Type**을 추가합니다.
4. 해당 Type의 **`readVisibleColumn`** 속성을 체크합니다.
5. 저장 후 워크리스트를 다시 열어 컬럼을 바꾸고, `DO_QUERY`의 `IT_REQUESTED_ATTRIBUTES`를 다시 확인합니다.

## 디버깅으로 확인하는 방법

- Class `CL_POWL_MODEL`, Method `READ_CONFIG_PROPERTY` (Type 목록을 읽는 부분)
- `LR_TYPES_NODE->TABLE_REF`를 확인합니다. `/SCMTMS/POWL_UI_COMP`에 등록된 모든 POWL Type이 `POWL_TYPE`, `READ_VISBLE_COLUMNS`(SAP 표기 그대로) 같은 속성과 함께 들어 있습니다.
- Custom Type이 목록에 있고 플래그가 `X`여야 합니다.

## 결과

| | `IT_REQUESTED_ATTRIBUTES` 내용 |
| --- | --- |
| 설정 전 | `GET_FIELD_CATALOG`에서 `VISIBLE = 'X'`인 필드 |
| 설정 후 | 사용자가 실제로 표시한 컬럼 |

## 주의점

- **Query가 파라미터를 써야 의미가 있습니다.** 설정은 `IT_REQUESTED_ATTRIBUTES`를 제대로 채워 줄 뿐입니다. `DO_QUERY`가 이를 무시하고 전부 읽으면 빨라지지 않습니다.
- **숨겨진 키 필드.** 로직에 필요한 필드(키, 액션에 쓰는 필드)는 화면에 없을 수 있습니다. `DO_QUERY`에서 항상 직접 추가하세요.
- `READ_CONFIG_PROPERTY`의 라인 번호는 릴리스마다 다릅니다. 고정 라인이 아니라 Type 노드를 찾으세요.

## Clean Core 관점

| 방식 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| `/SCMTMS/POWL_UI_COMP` Configuration Enhancement | 설정 / Level B (추정) | UI 설정을 바꾸는 의도된 방법인 Web Dynpro Configuration Enhancement. |
| Custom POWL Type과 Feeder | Level C (추정) | TM 내부 POWL Feeder 클래스를 기반으로 함. |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.

## 참고자료

- [POWL: how to configure a custom TM query as a functional consultant (SAP Community)](https://community.sap.com/t5/supply-chain-management-blog-posts-by-members/powl-how-to-configure-a-custom-tm-query-as-a-functional-consultant/ba-p/14268633)
- [Enhancing BOPF queries in SAP TM: practical examples (LinkedIn)](https://www.linkedin.com/pulse/enhancing-bopf-queries-sap-tm-practical-examples-using-freight-rw74f)
