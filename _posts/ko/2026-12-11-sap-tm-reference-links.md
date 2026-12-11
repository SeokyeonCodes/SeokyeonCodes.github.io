---
title: "SAP TM 참고 링크 모음: Help, Enhancement Guide, BOPF, POWL"
date: 2026-12-11 20:40:00 +0900
categories: [Resources]
tags: [references, bopf, powl, enhancement, best-practices]
lang: ko
---

## 요약

TM 프로젝트를 하며 자주 다시 찾게 되는 링크를 용도별로 모았습니다. 각 링크에서 무엇을 얻을 수 있는지 함께 적었습니다.

## 공식 문서

| 링크 | 용도 |
| --- | --- |
| [SAP Transportation Management – SAP Help Portal](https://help.sap.com/docs/SAP_TRANSPORTATION_MANAGEMENT) | 릴리스별 애플리케이션 도움말, 설정 가이드, 기능 범위. "표준은 어떻게 동작하지?"의 출발점입니다. |
| [TM 9.x Enhancement Guide (PDF)](https://help.sap.com/doc/c7dab057b713442294901f1f7cbe069d/9.5.0/en-US/TM9xEnhancementGuide_2017.pdf) | BOPF Enhancement, BAdI, UI(FBI/FPM) Enhancement 등 TM 확장 기법 전반. TM 9.x 기준이지만 개념은 S/4HANA TM에도 그대로 적용됩니다. |
| [Guideline – BOPF & FBI (SAP Help)](https://help.sap.com/docs/SAP_BS_Foundation/69204b1f7ed84d40989e2368811f052d/d5f4a367c06d4065b53d5366d6e66c93.html) | BOPF Business Object가 FBI(Floorplan Manager BOPF Integration)로 FPM UI와 연결되는 방식. |

## 샌드박스 구성

| 링크 | 용도 |
| --- | --- |
| [How-to: BC Set으로 SAP TM Best Practices 활성화 (SAP Community)](https://community.sap.com/t5/enterprise-resource-planning-blog-posts-by-sap/how-to-guide-for-the-activation-of-sap-best-practices-for-sap-tm-in-sap-s/ba-p/13518045) | S/4HANA에 Best Practice TM 콘텐츠를 활성화하는 방법. 데모·교육용 클라이언트 구성에 유용합니다. |

## BOPF

| 링크 | 용도 |
| --- | --- |
| [Quick BOPF debugging in SAP TM (SAP Community)](https://community.sap.com/t5/supply-chain-management-blog-posts-by-sap/quick-bopf-debugging-in-sap-transportation-management/ba-p/13490269) | 어떤 Determination, Validation, Action이 값을 바꿨는지 찾는 방법. 운영 지원 시간을 크게 줄여 줍니다. |
| [BOPF 범용 Retrieve 헬퍼 (이 블로그)](/posts/bopf-generic-retrieve-helper/) | 노드와 Association을 한 번에 조회. |

## POWL (워크리스트)

| 링크 | 용도 |
| --- | --- |
| [POWL: configure a custom TM query as a functional consultant (SAP Community)](https://community.sap.com/t5/supply-chain-management-blog-posts-by-members/powl-how-to-configure-a-custom-tm-query-as-a-functional-consultant/ba-p/14268633) | 개발 없이 Custom Query 탭 추가. |
| [Enhancing BOPF queries in SAP TM: practical examples (LinkedIn)](https://www.linkedin.com/pulse/enhancing-bopf-queries-sap-tm-practical-examples-using-freight-rw74f) | TM Query와 POWL에 Custom 검색 필드, 결과 필드 추가. |
| [POWL enhancement: standard hidden field and custom field (SAP Community)](https://community.sap.com/t5/technology-blog-posts-by-members/powl-enhancement-in-sap-tm-standard-hidden-field-and-custom-field-in/ba-p/13528542) | 숨겨진 표준 필드와 새 Custom 필드를 POWL 결과에 표시. |
| [POWL enhancement in SAP TM (SAP Community)](https://community.sap.com/t5/supply-chain-management-blog-posts-by-members/powl-enhancement-in-sap-tm/ba-p/13528615) | 결과 필드 Enhancement의 또 다른 설명. |

## Transportation Cockpit

| 링크 | 용도 |
| --- | --- |
| [TKS #12: Enhancing buttons in the Transportation Cockpit (SAP Community)](https://community.sap.com/t5/supply-chain-management-blog-posts-by-sap/tks-12-enhancing-buttons-in-the-transportation-cockpit-the-future-of/ba-p/13533151) | Cockpit Toolbar 액션 추가·변경. |

## Fiori Launchpad

| 링크 | 용도 |
| --- | --- |
| [Fiori Launchpad 타일·그룹 생성 (블로그)](https://mohading.tistory.com/25) | 타일과 그룹 생성 Step-by-Step (한국어). |
| [Fiori Launchpad 빠른 해결 (이 블로그)](/posts/fiori-launchpad-troubleshooting/) | 캐시, 그룹 숨기기, 이관 후 타일 미표시. |
