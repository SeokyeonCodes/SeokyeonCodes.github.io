---
title: "SAP TM 아카이브를 시작합니다"
date: 2026-12-09 15:00:00 +0900
categories: [Blog]
tags: [intro]
mermaid: true
lang: ko
pin: true
---

SAP TM 프로젝트를 하며 정리해 온 설정, 개발, 확장 노하우를 이곳에 모읍니다. 영어와 한국어로 함께 쓰고, 일부 글은 SAP Community에도 올릴 계획입니다. 왼쪽 메뉴 아래의 EN | 한국어 버튼으로 언어를 바꿀 수 있습니다.

## 다룰 주제

| 영역 | 내용 |
| --- | --- |
| SAP TM 기능 | Order Management, Freight Order, Planning, Charge Management, Freight Settlement |
| 개발 | ABAP, BOPF, RAP, BAdI·Enhancement |
| Clean Core | 확장 방식 Tier 1/2/3 비교, 전환 전략 |
| 커리어 | SAP 컨설턴트로 일하며 배운 것 |

## 표현 방식 미리보기

글에서는 다이어그램과 ABAP 코드를 자주 씁니다.

```mermaid
flowchart LR
  FU[Freight Unit] --> P{Planning}
  P --> FO[Freight Order]
  FO --> CC[Charge Calculation]
  CC --> FSD[Freight Settlement Document]
```

```abap
" BOPF 서비스 매니저로 Freight Order ROOT 읽기
DATA(lo_srv_mgr) = /bobf/cl_tra_serv_mgr_factory=>get_service_manager(
                     /scmtms/if_tor_c=>sc_bo_key ).

DATA lt_root TYPE /scmtms/t_tor_root_k.

lo_srv_mgr->retrieve(
  EXPORTING
    iv_node_key = /scmtms/if_tor_c=>sc_node-root
    it_key      = lt_tor_key
  IMPORTING
    et_data     = lt_root ).
```

> 고객사 고유 정보는 다루지 않습니다. 모든 예시는 일반화한 것입니다.
{: .prompt-info }
