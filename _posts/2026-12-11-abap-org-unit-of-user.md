---
title: "ABAP: Find a User's Organizational Unit from HR Org Management (HRP1000/HRP1001)"
date: 2026-12-11 20:20:00 +0900
categories: [Development, ABAP Snippets]
tags: [organizational-management, hrp1001, user, sql, abap]
mermaid: true
lang: en
---

## Summary

To find the organizational unit (for example a planning team) of the logged-on user, follow the Org Management relationships **user → position → organizational unit** in one Open SQL statement on `HRP1001` (relationships) and `HRP1000` (object names).

## Background

In SAP Organizational Management (also used by TM for org units such as purchasing or planning organizations), objects are linked by relationships stored in `HRP1001`:

| Object type | Meaning |
| --- | --- |
| `US` | SAP user |
| `S` | Position |
| `O` | Organizational unit |

```mermaid
flowchart LR
  U["US: SY-UNAME"] -->|HRP1001<br/>holder| S["S: Position"]
  S -->|HRP1001<br/>belongs to| O["O: Org unit"]
  O --> T["HRP1000<br/>short / long text"]
```

## The query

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

How it works:

1. The subquery finds the **position** (`OBJID`) whose relationship partner is the user (`SCLAS = 'US'`, `SOBID = SY-UNAME`).
2. The outer query finds the object that has a relationship to that position (`SCLAS = 'S'`), which is the org unit.
3. The join to `HRP1000` returns the org unit's short name, valid today.

## Make it more robust

The short version works in simple org structures. For production code, add:

- `h1~plvar = '01'` and `h2~plvar = '01'` (active plan version).
- `h1~otype = 'O'` and `h0~otype = 'O'` so you only get organizational units.
- `h1~rsign` / `h1~relat` for the exact relationship (for example `A`/`003` "belongs to"; check your org model, verification needed).
- `h0~langu = @sy-langu` if texts exist in several languages.
- A subquery that returns **more than one row** (user holds several positions) causes a runtime error. Use `IN ( SELECT ... )` or read positions first.

## Pitfalls

- **Validity dates everywhere.** Every HRP table line has `BEGDA`/`ENDDA`; forgetting one returns historical assignments.
- **Users without a position** return nothing. Handle `sy-subrc <> 0`.
- **Authorization.** Direct table reads bypass HR structural authorizations. Make sure that is acceptable for your use case.

## Clean Core view

| Approach | Clean Core level | Note |
| --- | --- | --- |
| Direct SELECT on `HRP1000`/`HRP1001` | Level C | Read access to SAP tables; not a released API. |
| Function modules such as `RH_STRUC_GET` | Level B/C (estimate) | Classic API for org structure evaluation (verification needed). |
| Released CDS views for org data (if available) | Level A | Check the released objects for your release. |

Levels follow SAP's A–D clean core model ([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)).
