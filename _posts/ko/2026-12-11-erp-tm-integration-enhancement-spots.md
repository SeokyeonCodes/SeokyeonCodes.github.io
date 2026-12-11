---
title: "ERP–TM 연동: 납품문서에서 Freight Unit 생성 시 Enhancement 지점"
date: 2026-12-11 18:10:00 +0900
categories: [Integration, Enhancement]
tags: [integration, delivery, freight-unit, trq, badi, embedded-tm]
mermaid: true
lang: ko
---

## 요약

Embedded S/4HANA TM에서는 물류 문서(판매오더, 구매오더, 납품문서)를 저장하면 TM이 운송 요청(TRQ)과 Freight Unit을 생성하거나 업데이트합니다. TM으로 넘어가는 내용을 바꾸고 싶다면 아래 지점을 보면 됩니다.

| Class / BAdI | Method | 용도 |
| --- | --- | --- |
| `/SCMTMS/CL_(MM/SD/LE/EWM)_TM_INTEGRATION` | `EXECUTE_TM_UPDATE` | 진입점. 문서 테이블을 받아 FU 생성·업데이트를 시작합니다. |
| `/SCMTMS/CL_LE_TM_MAP_TTRQ` | `EXECUTE_MAPPING` | 납품 데이터를 Transient TRQ로 매핑하고 TRQ/FU를 생성·업데이트합니다. |
| `/SCMTMS/BADI_LI_BTD_CHG` | – | 매핑 전에 납품문서(BTD) 입력 파라미터를 변경합니다. |
| `/SCMTMS/BADI_LOGINT_CHG_TTRQ` | – | 매핑 마지막에 Transient TRQ 데이터를 변경합니다. |

먼저 두 BAdI로 해결해 보고, 클래스는 흐름 파악과 디버깅 지점을 찾는 용도로만 쓰세요.

## 배경

납품문서(DO)를 저장하면 해당 애플리케이션의 연동 클래스(납품은 `LE`, 판매는 `SD`, 구매는 `MM`, 창고는 `EWM`)가 문서 데이터를 모아 TM에 넘깁니다. TM은 먼저 **Transient TRQ**(메모리 상의 운송 요청)를 만들고, 그 다음 실제 TRQ와 **Freight Unit(FU)**을 생성하거나 업데이트합니다.

```mermaid
sequenceDiagram
  participant LE as 납품문서 저장 (LE)
  participant INT as /SCMTMS/CL_LE_TM_INTEGRATION<br/>EXECUTE_TM_UPDATE
  participant MAP as /SCMTMS/CL_LE_TM_MAP_TTRQ<br/>EXECUTE_MAPPING
  participant TM as TRQ / FU
  LE->>INT: 납품 테이블 전달
  INT->>INT: BAdI /SCMTMS/BADI_LI_BTD_CHG<br/>(입력 변경)
  INT->>MAP: Transient TRQ로 매핑
  MAP->>MAP: BAdI /SCMTMS/BADI_LOGINT_CHG_TTRQ<br/>(Transient TRQ 변경)
  MAP->>TM: TRQ / FU 생성·업데이트
```

## Step-by-Step: 어디를 고칠지 고르기

1. **입력이 잘못됐거나 부족한가?** 예를 들어 납품 필드를 하나 더 넘기거나 특정 품목을 빼고 싶다면 `/SCMTMS/BADI_LI_BTD_CHG`를 구현합니다. `EXECUTE_TM_UPDATE` 안에서 매핑 전에 실행됩니다.
2. **매핑 결과가 잘못됐나?** 예를 들어 TRQ/FU 필드를 다르게 결정해야 한다면 `/SCMTMS/BADI_LOGINT_CHG_TTRQ`를 구현합니다. `EXECUTE_MAPPING`의 맨 마지막에 실행되므로 매핑이 끝난 Transient TRQ 전체를 볼 수 있습니다.
3. **디버깅이 필요한가?** 위 클래스의 `EXECUTE_TM_UPDATE`, `EXECUTE_MAPPING`에 Breakpoint를 걸고 납품문서를 저장합니다.
4. `SE19`(또는 ADT)에서 BAdI를 구현·활성화하고, FU가 새로 생성되는 납품과 기존 FU가 업데이트되는 납품 두 경우 모두 테스트합니다.

## 주의점

- **생성과 변경.** 같은 BAdI가 신규 문서와 변경 문서 모두에서 실행됩니다. 플래너가 TM에서 바꾼 값을 업데이트 때 초기화하지 않도록 하세요.
- **원본 문서 저장 중에 실행됩니다.** BAdI에서 오류가 나거나 오래 걸리면 납품문서 저장이 느려지거나 막힙니다. 로직은 가볍게 두고 Commit은 하지 마세요.
- **애플리케이션별 클래스.** 위 표는 `LE`(납품) 기준입니다. `SD`, `MM`, `EWM`도 클래스 이름 패턴은 같지만, 어떤 BAdI가 호출되는지는 직접 확인하세요(검증 필요).

## Clean Core 관점

| 방식 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| `/SCMTMS/BADI_LI_BTD_CHG` / `/SCMTMS/BADI_LOGINT_CHG_TTRQ` 구현 | Level B 또는 C (추정) | ABAP Cloud용으로 Release되지 않은 Classic BAdI. 시스템에서 Release 상태 확인 필요(검증 필요). |
| 연동 클래스 직접 Enhancement | Level D | SAP 클래스 Implicit Enhancement는 비권장. |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.

## 참고자료

- [SAP Transportation Management – SAP Help Portal](https://help.sap.com/docs/SAP_TRANSPORTATION_MANAGEMENT)
- [TM 9.x Enhancement Guide (PDF, SAP)](https://help.sap.com/doc/c7dab057b713442294901f1f7cbe069d/9.5.0/en-US/TM9xEnhancementGuide_2017.pdf)
