---
title: "Transportation Cockpit: Filter Selection Profiles by the Logged-on User"
date: 2026-12-10 21:10:00 +0900
categories: [Planning, Enhancement]
tags: [transportation-cockpit, selection-profile, abap, enhancement, clean-core]
mermaid: true
lang: en
---

## Summary

A selection profile in the Transportation Cockpit only accepts fixed values in its **additional selection attributes**. So if you want a profile like "show only the freight units I am responsible for", you would need one profile per planner.

The fix: store a placeholder such as `SY-UNAME` in the profile, and replace it with the logged-on user right before the query runs. The hook for this is:

| Item | Value |
| --- | --- |
| Class | `/SCMTMS/CL_PROF_ACC` (get selections for profiles) |
| Method | `GET_SEL_OPT_ADD` |
| Parameter | `CT_SELOPT_ADD` (changing, additional selection options) |

One shared profile then works for every planner.

## Background

A selection profile decides which documents (freight units, freight orders, freight bookings, transportation units) are loaded into the cockpit. It has three groups of criteria ([SAP Learning: Selection and Planning Profiles](https://learning.sap.com/courses/planning-and-execution-in-sap-s-4hana-transportation-management/selection-and-planning-profiles)):

- **Time-related**: the demand horizon, absolute or relative to today.
- **Geographical**: source and destination locations or zones.
- **Additional selection attributes**: any field of the selected business object with a condition (for example, `RESP_PERSON = ...`). These become query conditions on the database.

The third group is where a static value becomes a problem.

```mermaid
sequenceDiagram
  participant P as Planner
  participant C as Transportation Cockpit
  participant A as /SCMTMS/CL_PROF_ACC
  participant Q as TOR query
  P->>C: Open cockpit with profile "My FUs"
  C->>A: Read selection profile
  A->>A: GET_SEL_OPT_ADD<br/>LOW = 'SY-UNAME' → sy-uname
  A->>Q: Query with RESP_PERSON = current user
  Q-->>C: Only the planner's own freight units
```

## Step-by-step

### 1. Prepare the selection profile

1. Create (or edit) a selection profile for freight units.
2. Under **Additional Selection Attributes**, add a condition:
   - Business object: Freight Unit
   - Field: `RESP_PERSON` (responsible person)
   - Sign/option: `I` / `EQ`
   - Low value: the literal text `SY-UNAME`

Without the enhancement, this profile would search for a user literally called "SY-UNAME" and find nothing. That is expected at this point.

> Menu paths for maintaining selection profiles differ between releases and UI (SAP GUI menu, NWBC, Fiori launchpad). Use the one for your system (verification needed).
{: .prompt-info }

### 2. Enhance `GET_SEL_OPT_ADD`

1. Open `/SCMTMS/CL_PROF_ACC` in `SE24` or ADT and go to method `GET_SEL_OPT_ADD`.
2. Create an enhancement at the end of the method (implicit enhancement or post-exit).
3. Replace the placeholder in `CT_SELOPT_ADD`:

```abap
LOOP AT ct_selopt_add ASSIGNING FIELD-SYMBOL(<ls_selopt_add>).
  CASE <ls_selopt_add>-attribute_name.
    WHEN /scmtms/if_tor_c=>sc_query_attribute-stop_successor-fu_stage_data_by_attr-resp_person.
      " Placeholder in the profile → replace with the logged-on user
      IF <ls_selopt_add>-low = 'SY-UNAME'.
        <ls_selopt_add>-low = sy-uname.
      ENDIF.
    WHEN OTHERS.
      CONTINUE.
  ENDCASE.
ENDLOOP.
```

The attribute constant used above belongs to the query on freight unit stage data. If your profile is built on a different query or business object, look up the matching constant in `/SCMTMS/IF_TOR_C=>SC_QUERY_ATTRIBUTE`.

### 3. Optional: support more placeholders

The same pattern works for other "relative" values. Keep all placeholders in one place so planners know what is available:

```abap
LOOP AT ct_selopt_add ASSIGNING FIELD-SYMBOL(<ls_sel>).
  CASE <ls_sel>-low.
    WHEN 'SY-UNAME'.
      <ls_sel>-low = sy-uname.
    WHEN 'SY-DATUM'.
      <ls_sel>-low = sy-datum.
  ENDCASE.
ENDLOOP.
```

Replacing by value instead of by attribute name is shorter, but it applies to every attribute. Decide which behavior you want and document it.

### 4. Test

1. Log on as two different planners, each responsible for different freight units.
2. Open the cockpit with the same profile.
3. Each user should see only their own freight units.

## Pitfalls

- **Upper case.** Profile values are usually stored in upper case. Compare against `'SY-UNAME'` exactly as it is saved.
- **Background jobs.** If the same profile is used in a background planning job (for example, VSR optimization), `sy-uname` is the job user, not a planner.
- **Selection only.** This changes what is loaded, not what a user may change. Use authorizations for access control.

## Clean Core view

| Approach | Clean Core level | Note |
| --- | --- | --- |
| Implicit enhancement / post-exit in `/SCMTMS/CL_PROF_ACC` | Level D (not recommended) | Changes the behavior of an SAP-internal class. Re-test after each upgrade. |
| Released BAdI for selection profile processing | Level A/B | Preferable if your release offers one. Search the BAdIs of the planning area before you enhance the class (verification needed). |

The levels follow SAP's A–D clean core model ([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)).

## References

- [Selection and Planning Profiles (SAP Learning)](https://learning.sap.com/courses/planning-and-execution-in-sap-s-4hana-transportation-management/selection-and-planning-profiles)
- [TKS #12: Enhancing buttons in the Transportation Cockpit (SAP Community)](https://community.sap.com/t5/supply-chain-management-blog-posts-by-sap/tks-12-enhancing-buttons-in-the-transportation-cockpit-the-future-of/ba-p/13533151)
- [Extend SAP S/4HANA Cloud the right way (SAP News)](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)
