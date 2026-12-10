---
title: "Create a TM Driver (Business Partner Role TM0001) with ABAP"
date: 2026-12-10 21:20:00 +0900
categories: [Master Data, Development]
tags: [business-partner, driver, bapi, abap, master-data, clean-core]
mermaid: true
lang: en
---

## Summary

To create drivers in bulk (for example, during a data migration or from an HR interface), you need three calls:

| Step | Function module | What it does |
| --- | --- | --- |
| 1 | `BAPI_BUPA_CREATE_FROM_DATA` | Creates the business partner (category: person) |
| 2 | `BAPI_BUPA_ROLE_ADD_2` | Adds BP role `TM0001` (Driver) |
| 3 | `/SCMB/PRR_UPD` | Writes the driver-specific data shown on the **Driver** tab (home location, validity, etc.) |

Steps 1 and 2 are standard BP BAPIs. Step 3 is needed because the BP BAPIs do not cover the driver tab. Users on [SAP Community](https://community.sap.com/t5/supply-chain-management-q-a/bapi-for-business-partner-driver-role-related-attributes/qaq-p/12074813) report solving that gap with `/SCMB/PRR_UPD`.

## Background: what is a driver in TM?

In S/4HANA TM, a driver is a **business partner** of category *person* with BP role **TM0001 (Driver)**. The role adds driver-specific data such as home location, qualifications, shift sequences, validity periods and absences ([SAP Learning](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/using-business-partner-for-transportation-management_f49ecf0b-ff7b-474c-ba5b-8cc8ad969ce8)). Drivers can then be assigned to freight orders and used in resource planning.

Manually, you create one in transaction `BP`: create a person, then add role TM0001 and fill the Driver tab. The program below does the same thing.

```mermaid
flowchart TD
  A[Input: driver data<br/>name, phone, address, home location] --> B[BAPI_BUPA_CREATE_FROM_DATA<br/>category 1 = Person]
  B -->|BP number| C[BAPI_BUPA_ROLE_ADD_2<br/>role TM0001]
  C --> D{Errors in RETURN?}
  D -->|Yes| R[BAPI_TRANSACTION_ROLLBACK<br/>log the error]
  D -->|No| E[BAPI_TRANSACTION_COMMIT]
  E --> F["/SCMB/PRR_UPD<br/>Driver tab data"]
  F --> G[COMMIT WORK]
```

## Prerequisites

- A **BP grouping** for drivers, with its own number range (SPRO: *Cross-Application Components → SAP Business Partner → Business Partner → Basic Settings → Number Ranges and Groupings*). The example uses `Z001` as a placeholder.
- BP role `TM0001` available in your system (standard in S/4HANA TM).
- If you fill a home location, the location must already exist.

## Step-by-step

### 1. Create the business partner

```abap
DATA: lv_bpartner_ext   TYPE bapibus1006_head-bpartner,
      lv_bpartner       TYPE bapibus1006_head-bpartner,
      ls_central        TYPE bapibus1006_central,
      ls_central_person TYPE bapibus1006_central_person,
      ls_address        TYPE bapibus1006_address,
      lt_telefondata    TYPE STANDARD TABLE OF bapiadtel,
      lt_return         TYPE STANDARD TABLE OF bapiret2.

ls_central-searchterm1        = 'DRIVER'.
ls_central_person-firstname   = 'Jane'.
ls_central_person-lastname    = 'Doe'.
ls_central_person-correspondlanguage = sy-langu.

ls_address-country = 'KR'.
ls_address-city    = 'Seoul'.

APPEND VALUE #( telephone = '0101234567' r_3_user = '3' ) TO lt_telefondata.

CALL FUNCTION 'BAPI_BUPA_CREATE_FROM_DATA'
  EXPORTING
    businesspartnerextern = lv_bpartner_ext   " leave initial for internal numbering
    partnercategory       = '1'               " 1 = Person
    partnergroup          = 'Z001'            " your driver grouping
    centraldata           = ls_central
    centraldataperson     = ls_central_person
    addressdata           = ls_address
  IMPORTING
    businesspartner       = lv_bpartner
  TABLES
    telefondata           = lt_telefondata
    return                = lt_return.
```

`businesspartnerextern` is only needed when the grouping uses an external number range (e.g. when migrating driver IDs from a legacy system).

### 2. Add the driver role

```abap
IF NOT line_exists( lt_return[ type = 'E' ] ) AND
   NOT line_exists( lt_return[ type = 'A' ] ).

  CALL FUNCTION 'BAPI_BUPA_ROLE_ADD_2'
    EXPORTING
      businesspartner             = lv_bpartner
      businesspartnerrolecategory = 'TM0001'
      businesspartnerrole         = 'TM0001'
    TABLES
      return                      = lt_return.
ENDIF.
```

### 3. Commit or roll back

```abap
IF line_exists( lt_return[ type = 'E' ] ) OR
   line_exists( lt_return[ type = 'A' ] ).
  CALL FUNCTION 'BAPI_TRANSACTION_ROLLBACK'.
  " write lt_return to your application log
  RETURN.
ENDIF.

CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
  EXPORTING
    wait = abap_true.
```

### 4. Fill the Driver tab with `/SCMB/PRR_UPD`

```abap
CALL FUNCTION '/SCMB/PRR_UPD'
  EXPORTING
    iv_no_change_log          = abap_false
    iv_force_write_change_log = abap_false
    iv_tcode                  = sy-tcode
    it_prr                    = lt_prr       " driver header data
    it_prrloc                 = lt_prrloc    " home location(s)
    it_prrprocs               = lt_prrprocs. " further driver attributes
COMMIT WORK.
```

Look up the table types of `IT_PRR`, `IT_PRRLOC` and `IT_PRRPROCS` in `SE37` and fill them with the new BP number. The interface is not documented by SAP.

> Whether `/SCMB/PRR_UPD` needs its own `COMMIT WORK` (as shown), and whether it must run after the BP is committed, is based on project experience and not on SAP documentation (verification needed). Test with one driver and check the result in transaction `BP` → role TM0001 → Driver tab.
{: .prompt-warning }

## Pitfalls

- **Check RETURN after every call.** The BAPIs do not raise exceptions. An unchecked error leaves a BP without the driver role.
- **Commit before reading back.** Use `wait = abap_true` so later steps can read the new BP.
- **Personal data.** Driver data is personal data. Keep test data fictional and make sure your migration follows data protection rules (for example, blocking and deletion settings for BP).
- **Number ranges.** Decide early whether driver numbers are internal or external. Changing it later is painful.

## Clean Core view

| Call | Clean Core level | Note |
| --- | --- | --- |
| `BAPI_BUPA_CREATE_FROM_DATA`, `BAPI_BUPA_ROLE_ADD_2` | Level B (classic API, estimate) | Classic BAPIs. Check their status in the Cloudification Repository for your release (verification needed). |
| `/SCMB/PRR_UPD` | Level C | SAP-internal function module, not a released API. Encapsulate it in one wrapper class so it is easy to replace. |
| Released BP API (e.g. OData `API_BUSINESS_PARTNER` or the released BP RAP interface) | Level A | Preferred for BP and role creation. Whether the TM driver tab is covered must be checked per release (verification needed). |

The levels follow SAP's A–D clean core model ([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)).

## References

- [Using Business Partner for Transportation Management (SAP Learning)](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/using-business-partner-for-transportation-management_f49ecf0b-ff7b-474c-ba5b-8cc8ad969ce8)
- [BAPI for business partner driver role related attributes (SAP Community Q&A)](https://community.sap.com/t5/supply-chain-management-q-a/bapi-for-business-partner-driver-role-related-attributes/qaq-p/12074813)
- [Is there any BAPI to create driver BP in SAP TM? (SAP Community Q&A)](https://community.sap.com/t5/supply-chain-management-q-a/is-there-any-bapi-to-create-driver-bp-in-saptm/qaq-p/518962)
- [Extend SAP S/4HANA Cloud the right way (SAP News)](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)
