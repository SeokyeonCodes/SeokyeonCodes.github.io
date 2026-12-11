---
title: "SQL: Convert TM Location Coordinates (XPOS/YPOS) to Degrees, Minutes, Seconds"
date: 2026-12-11 20:30:00 +0900
categories: [Development, ABAP Snippets]
tags: [location, geo-coordinates, sql, hana, master-data]
mermaid: true
lang: en
---

## Summary

TM location master data stores geo-coordinates as decimal degrees in `/SAPAPO/LOC` (`XPOS` = longitude, `YPOS` = latitude). Some external systems expect **degrees / minutes / seconds (DMS)** plus a sign. The SQL below converts both values in one query and handles the rounding edge case where seconds become 60.

## Background

Decimal degrees to DMS:

1. Degrees = integer part of `|value|`
2. Minutes = integer part of (fraction × 60)
3. Seconds = round(remaining fraction × 60)
4. Sign: `-` for south (latitude) or west (longitude)

The catch is step 3: rounding can produce **60 seconds**, which must become 0 seconds and +1 minute, and **60 minutes** must become 0 minutes and +1 degree.

```mermaid
flowchart LR
  A["YPOS / XPOS<br/>decimal degrees"] --> B["Inner query:<br/>raw deg, min, sec"]
  B --> C["Middle query:<br/>carry 60 sec → min,<br/>60 min → deg"]
  C --> D["Outer query:<br/>sign + integer DMS"]
```

Example: `37.566535` → 37° 33′ and 59.5″, which rounds to 60″ and must carry over: the correct result is 37° 34′ 0″ (`+`).

## The query (SAP HANA SQL)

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

## Step-by-step

1. Run it in the SQL console (HANA Studio / DBACockpit / ADT SQL console) with a known location and compare with a map.
2. For use in ABAP, wrap the same logic in a CDS view or AMDP, or compute it in ABAP with `FLOOR`/`ROUND`.
3. Check the sign convention your partner system expects (`+`/`-` vs. `N/S`, `E/W`).

## Pitfalls

- **Which field is which.** In `/SAPAPO/LOC`, `XPOS` is longitude and `YPOS` latitude. Swapping them is the most common bug.
- **Schema and client.** In the raw SQL console you query the database schema directly: add `MANDT = '...'` and the right schema if needed.
- **Precision.** Seconds are rounded to whole numbers here. If the partner needs decimal seconds, drop the `ROUND` and the carry logic becomes simpler.

## Clean Core view

| Approach | Clean Core level | Note |
| --- | --- | --- |
| Native SQL on `/SAPAPO/LOC` | Level C | Read access to an SAP table; fine for analysis, not for productive interfaces. |
| CDS view on released location APIs (if available) | Level A | Check released objects for TM locations in your release (verification needed). |

Levels follow SAP's A–D clean core model ([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)).
