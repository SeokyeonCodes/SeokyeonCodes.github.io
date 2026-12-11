---
title: "Fiori Launchpad Quick Fixes: Clear Caches, Enable Hide Groups, Tiles Missing after Transport"
date: 2026-12-11 19:50:00 +0900
categories: [UI, Fiori]
tags: [fiori, launchpad, cache, transport, troubleshooting]
mermaid: true
lang: en
---

## Summary

Three Fiori launchpad (FLP) problems that come up in almost every TM project, and the quickest fix for each:

| Problem | Fix |
| --- | --- |
| Changed tiles, catalogs or apps do not show up | Run `/UI2/INVALIDATE_CLIENT_CACHES` and `/UI2/INVALIDATE_GLOBAL_CACHES` |
| Users can't hide groups (only "Reset" is offered) | Set FLP property `HOMEPAGE_PERSONALIZATION_HIDEGROUPS = true` in `/UI2/FLP_CUS_CONF` |
| Tile transported to QAS successfully, but not visible there | Enter `/$sync` in QAS, then re-import the transport |

## Background

The launchpad caches a lot: on the server (catalog and target mapping data, OData metadata) and in the browser. That is why a correct change is often invisible at first. Transports of launchpad content can also be "successful" while the content is not yet usable in the target system because buffers were not refreshed.

```mermaid
flowchart TD
  A[Change not visible in FLP] --> B{Where was the change?}
  B -->|Tiles / catalogs / apps<br/>in the same system| C["Invalidate client + global caches"]
  B -->|Transported from DEV| D["/$sync in target system<br/>then re-import transport"]
  B -->|Personalization option missing| E["/UI2/FLP_CUS_CONF<br/>set FLP property"]
  C --> F[Hard refresh browser]
  D --> F
  E --> F
```

## Fix 1: clear launchpad caches

1. Run report/transaction **`/UI2/INVALIDATE_CLIENT_CACHES`** to invalidate the browser-side caches of all users (or one user).
2. Run **`/UI2/INVALIDATE_GLOBAL_CACHES`** to invalidate the server-side caches (select *Execute in update mode* if your release asks for it).
3. In the browser, do a hard refresh (Ctrl+F5) or clear the browser cache.

If an OData service change is the problem (metadata), also clean up the Gateway caches. See [Cache cleanup in SAP NetWeaver Gateway (SAP Community)](https://community.sap.com/t5/technology-blog-posts-by-members/cache-cleanup-in-sap-netweaver-gateway/ba-p/13362971) and [Fiori cache refresh (SAP Technical Guru)](https://www.saptechnicalguru.com/fiori-cache-refresh/).

> `/UI2/INVALIDATE_GLOBAL_CACHES` affects all users of the system. In production, run it in a quiet period; the first launchpad start afterwards is slower.
{: .prompt-warning }

## Fix 2: enable "Hide group"

**Symptom:** In *Edit Home Page*, groups only show a **Reset** button; there is no **Hide** button. This is described in SAP KBA [2774854 – Hide Groups option is not available in Fiori Launchpad](https://me.sap.com/notes/0002774854) (S/4HANA 1809 and higher).

**Cause:** The hide option is not configured.

**Steps:**

1. Run transaction **`/UI2/FLP_CUS_CONF`**.
2. Choose *FLP Configuration*, switch to edit mode, and click *New Entries*.
3. Add FLP property ID **`HOMEPAGE_PERSONALIZATION_HIDEGROUPS`**.
4. Set the property value to **`true`** and save (a customizing transport is needed).
5. Clear the caches (Fix 1) and reopen the launchpad. In *Edit Home Page*, each group now has **Hide** next to **Reset**.

Use `/UI2/FLP_SYS_CONF` instead if you want to set it as a system-wide default rather than client-specific customizing (verification needed for your release).

## Fix 3: tile missing in QAS after a successful transport

**Symptom:** You created a tile (catalog, target mapping) in DEV, transported it to QAS, the import finished without errors, but the tile does not appear in QAS.

**Fix:**

1. In QAS, enter **`/$sync`** in the SAP GUI command field. This resets the table and program buffers of the application server.
2. Re-import the same transport.
3. Clear the launchpad caches (Fix 1) and check again.

## Pitfalls

- **`/$sync` resets buffers for the whole application server.** Avoid it in production during business hours; ask Basis first.
- **Personalization vs. configuration.** If a user has personalized the home page, some changes (group order, hidden groups) may stay as the user left them.
- **Spaces and pages.** Newer launchpads use *spaces and pages* instead of groups. The "hide group" setting only matters for the classic group-based home page.

## References

- [Fiori cache refresh (SAP Technical Guru)](https://www.saptechnicalguru.com/fiori-cache-refresh/)
- [Cache cleanup in SAP NetWeaver Gateway (SAP Community)](https://community.sap.com/t5/technology-blog-posts-by-members/cache-cleanup-in-sap-netweaver-gateway/ba-p/13362971)
- [SAP KBA 2774854 – Hide Groups option is not available in Fiori Launchpad](https://me.sap.com/notes/0002774854) (S-user required)
- [Create tile and group in the Fiori launchpad (Korean blog)](https://mohading.tistory.com/25)
