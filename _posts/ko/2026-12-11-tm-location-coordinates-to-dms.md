---
title: "SQL: TM Location 좌표(XPOS/YPOS)를 도·분·초로 변환하기"
date: 2026-12-11 20:30:00 +0900
categories: [Development, ABAP Snippets]
tags: [location, geo-coordinates, sql, hana, master-data]
mermaid: true
lang: ko
---

## 요약

TM Location 마스터의 좌표는 `/SAPAPO/LOC`에 십진수 도(Decimal Degrees)로 저장됩니다(`XPOS` = 경도, `YPOS` = 위도). 외부 시스템 중에는 **도/분/초(DMS)**와 부호를 요구하는 곳이 있습니다. 아래 SQL은 두 값을 한 번에 변환하고, 반올림하면 초가 60이 되는 경우까지 처리합니다.

## 배경

십진수 도 → DMS 변환:

1. 도 = `|값|`의 정수 부분
2. 분 = (소수 부분 × 60)의 정수 부분
3. 초 = 남은 소수 × 60을 반올림
4. 부호: 위도는 남위, 경도는 서경이면 `-`

함정은 3단계입니다. 반올림 결과가 **60초**가 되면 0초로 바꾸고 1분을 올려야 하고, **60분**이 되면 0분으로 바꾸고 1도를 올려야 합니다.

```mermaid
flowchart LR
  A["YPOS / XPOS<br/>십진수 도"] --> B["안쪽 쿼리:<br/>도, 분, 초 원값"]
  B --> C["중간 쿼리:<br/>60초 → 분 올림,<br/>60분 → 도 올림"]
  C --> D["바깥 쿼리:<br/>부호 + 정수 DMS"]
```

예: `37.566535` → 37° 33′ 59.5″인데, 반올림하면 60″가 되므로 올림 처리해서 정답은 37° 34′ 0″(`+`)입니다.

## 쿼리 (SAP HANA SQL)

```sql
SELECT
    LOCNO,
    /* latitude */
    CASE WHEN YPOS < 0 THEN '-' ELSE '+' END AS LAT_SIGN,
    CAST(LAT_DEG_FINAL AS INTEGER) AS LAT_DEG,
    CAST(LAT_MIN_FINAL AS INTEGER) AS LAT_MIN,
    CAST(LAT_SEC_FINAL AS INTEGER) AS LAT_SEC,
    /* longitude */
    CASE WHEN XPOS < 0 THEN '-' ELSE '+' END AS LON_SIGN,
    CAST(LON_DEG_FINAL AS INTEGER) AS LON_DEG,
    CAST(LON_MIN_FINAL AS INTEGER) AS LON_MIN,
    CAST(LON_SEC_FINAL AS INTEGER) AS LON_SEC
FROM (
    SELECT
        LOCNO, XPOS, YPOS,
        /* ---- latitude: carry 60 sec -> min, 60 min -> deg ---- */
        CASE WHEN LAT_SEC_RAW = 60 THEN 0 ELSE LAT_SEC_RAW END AS LAT_SEC_FINAL,
        CASE WHEN (CASE WHEN LAT_SEC_RAW = 60 THEN LAT_MIN_INT + 1 ELSE LAT_MIN_INT END) = 60
             THEN LAT_DEG + 1 ELSE LAT_DEG END AS LAT_DEG_FINAL,
        CASE WHEN (CASE WHEN LAT_SEC_RAW = 60 THEN LAT_MIN_INT + 1 ELSE LAT_MIN_INT END) = 60
             THEN 0
             ELSE (CASE WHEN LAT_SEC_RAW = 60 THEN LAT_MIN_INT + 1 ELSE LAT_MIN_INT END)
        END AS LAT_MIN_FINAL,
        /* ---- longitude: same logic ---- */
        CASE WHEN LON_SEC_RAW = 60 THEN 0 ELSE LON_SEC_RAW END AS LON_SEC_FINAL,
        CASE WHEN (CASE WHEN LON_SEC_RAW = 60 THEN LON_MIN_INT + 1 ELSE LON_MIN_INT END) = 60
             THEN LON_DEG + 1 ELSE LON_DEG END AS LON_DEG_FINAL,
        CASE WHEN (CASE WHEN LON_SEC_RAW = 60 THEN LON_MIN_INT + 1 ELSE LON_MIN_INT END) = 60
             THEN 0
             ELSE (CASE WHEN LON_SEC_RAW = 60 THEN LON_MIN_INT + 1 ELSE LON_MIN_INT END)
        END AS LON_MIN_FINAL
    FROM (
        SELECT
            LOCNO, XPOS, YPOS,
            /* raw latitude parts */
            FLOOR(ABS(YPOS)) AS LAT_DEG,
            FLOOR((ABS(YPOS) - FLOOR(ABS(YPOS))) * 60) AS LAT_MIN_INT,
            ROUND(((ABS(YPOS) - FLOOR(ABS(YPOS))) * 60
                   - FLOOR((ABS(YPOS) - FLOOR(ABS(YPOS))) * 60)) * 60) AS LAT_SEC_RAW,
            /* raw longitude parts */
            FLOOR(ABS(XPOS)) AS LON_DEG,
            FLOOR((ABS(XPOS) - FLOOR(ABS(XPOS))) * 60) AS LON_MIN_INT,
            ROUND(((ABS(XPOS) - FLOOR(ABS(XPOS))) * 60
                   - FLOOR((ABS(XPOS) - FLOOR(ABS(XPOS))) * 60)) * 60) AS LON_SEC_RAW
        FROM "/SAPAPO/LOC"
    ) A
) B
WHERE LOCNO = 'MY_LOCATION';
```

## Step-by-Step

1. SQL 콘솔(HANA Studio / DBACockpit / ADT SQL Console)에서 알고 있는 Location으로 실행하고 지도와 비교합니다.
2. ABAP에서 쓰려면 같은 로직을 CDS View나 AMDP로 감싸거나, ABAP의 `FLOOR`/`ROUND`로 계산합니다.
3. 상대 시스템이 기대하는 부호 형식(`+`/`-` 또는 `N/S`, `E/W`)을 확인합니다.

## 주의점

- **필드 혼동.** `/SAPAPO/LOC`에서 `XPOS`는 경도, `YPOS`는 위도입니다. 둘을 바꿔 쓰는 실수가 가장 흔합니다.
- **스키마와 클라이언트.** SQL 콘솔에서는 DB 스키마를 직접 조회하므로 필요하면 `MANDT = '...'`와 스키마를 지정하세요.
- **정밀도.** 여기서는 초를 정수로 반올림합니다. 상대 시스템이 소수 초를 원하면 `ROUND`를 빼면 되고 올림 로직도 단순해집니다.

## Clean Core 관점

| 방식 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| `/SAPAPO/LOC`에 대한 Native SQL | Level C | SAP 테이블 조회. 분석용으로는 괜찮지만 운영 인터페이스용은 아님. |
| Released Location API 기반 CDS View (있는 경우) | Level A | 릴리스에서 TM Location용 Released 객체를 확인하세요(검증 필요). |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.
