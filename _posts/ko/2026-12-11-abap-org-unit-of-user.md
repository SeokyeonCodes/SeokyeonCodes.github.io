---
title: "ABAP: 사용자 ID로 조직(Org. Unit) 찾기 (HRP1000/HRP1001)"
date: 2026-12-11 20:20:00 +0900
categories: [Development, ABAP Snippets]
tags: [organizational-management, hrp1001, user, sql, abap]
mermaid: true
lang: ko
---

## 요약

로그인한 사용자의 조직(예: 플래닝 팀)을 찾으려면, Org Management 관계 **사용자 → Position → 조직**을 `HRP1001`(관계)과 `HRP1000`(오브젝트 이름)에 대한 Open SQL 한 문장으로 따라가면 됩니다.

## 배경

SAP Organizational Management(TM에서도 구매·플래닝 조직 같은 Org Unit에 사용)에서는 오브젝트끼리의 관계가 `HRP1001`에 저장됩니다.

| 오브젝트 타입 | 의미 |
| --- | --- |
| `US` | SAP 사용자 |
| `S` | Position |
| `O` | 조직 (Org Unit) |

```mermaid
flowchart LR
  U["US: SY-UNAME"] -->|HRP1001<br/>holder| S["S: Position"]
  S -->|HRP1001<br/>belongs to| O["O: Org Unit"]
  O --> T["HRP1000<br/>short / long text"]
```

## 쿼리

```abap
SELECT SINGLE h0~short
  FROM hrp1001 AS h1
  INNER JOIN hrp1000 AS h0 ON h0~objid  = h1~objid
                          AND h0~begda <= @sy-datum
                          AND h0~endda >= @sy-datum
  WHERE h1~sclas = 'S'                              " relationship from a position
    AND h1~sobid = ( SELECT objid FROM hrp1001 AS h2   " the user's position
                       WHERE h2~sclas = 'US'
                         AND h2~sobid = @sy-uname
                         AND h2~begda <= @sy-datum
                         AND h2~endda >= @sy-datum )
    AND h1~begda <= @sy-datum
    AND h1~endda >= @sy-datum
  INTO @DATA(lv_org_short).
```

동작 방식:

1. 서브쿼리가 관계 상대가 사용자(`SCLAS = 'US'`, `SOBID = SY-UNAME`)인 **Position**(`OBJID`)을 찾습니다.
2. 바깥 쿼리가 그 Position과 관계(`SCLAS = 'S'`)가 있는 오브젝트, 즉 조직을 찾습니다.
3. `HRP1000` 조인으로 오늘 기준 유효한 조직 약어를 가져옵니다.

## 더 안전하게 만들기

간단한 조직 구조에서는 위 버전으로 충분합니다. 운영 코드라면 다음을 추가하세요.

- `h1~plvar = '01'`, `h2~plvar = '01'` (활성 Plan Version)
- `h1~otype = 'O'`, `h0~otype = 'O'` (조직만 조회)
- 정확한 관계를 위해 `h1~rsign` / `h1~relat` (예: `A`/`003` "belongs to". 조직 모델에 맞게 확인, 검증 필요)
- 텍스트가 여러 언어라면 `h0~langu = @sy-langu`
- 사용자가 Position을 여러 개 가지면 서브쿼리가 **여러 행**을 반환해 런타임 오류가 납니다. `IN ( SELECT ... )`를 쓰거나 Position을 먼저 읽으세요.

## 주의점

- **유효 기간은 모든 테이블에.** HRP 테이블은 모든 라인에 `BEGDA`/`ENDDA`가 있습니다. 하나라도 빠지면 과거 할당이 나옵니다.
- **Position이 없는 사용자**는 결과가 없습니다. `sy-subrc <> 0`을 처리하세요.
- **권한.** 테이블 직접 조회는 HR Structural Authorization을 우회합니다. 용도에 맞는지 확인하세요.

## Clean Core 관점

| 방식 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| `HRP1000`/`HRP1001` 직접 SELECT | Level C | SAP 테이블 조회. Released API 아님. |
| `RH_STRUC_GET` 같은 FM | Level B/C (추정) | 조직 구조 평가용 Classic API(검증 필요). |
| 조직 데이터용 Released CDS View (있는 경우) | Level A | 릴리스의 Released 객체를 확인하세요. |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.
