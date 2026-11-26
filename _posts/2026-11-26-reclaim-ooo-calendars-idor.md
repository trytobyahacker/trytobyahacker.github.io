---
title: "Reclaim.ai (Dropbox): Unauthorized Access to Private Admins/Members OOO-Calendars via IDOR"
date: 2026-11-26 00:00:00 +0000
categories: [Web, IDOR]
tags: [bugbounty, idor, api, access-control, broken-access-control]
---

## Target

**api.app.reclaim.ai**: Reclaim.ai, a scheduling platform owned by Dropbox. Tested under Dropbox's Public Managed Bug Bounty program on Intigriti.

![alt text](/assets/img/posts/Screenshot%202026-11-26%20153700.png)


## Background

Reclaim.ai supports **Teams**, where the user who creates the team is assigned the **ADMIN** role, and any user invited afterwards is assigned the **USER** role. Teams can configure **Out-of-Office (OOO) calendars**, which let each member connect a personal Google Calendar so the team can see when someone is away.

By design:

- The **ADMIN** can see the status of every member's OOO calendar in the team, including whether it's connected and any underlying Google Calendar data.
- A **USER**-role member should only be able to see and manage **their own** OOO calendar entry. Other members' calendars are expected to stay private to them (or visible only as a generic "Setup incomplete" / owner placeholder, with no direct access to the connected calendar's content).

![alt text](/assets/img/posts/2026-11-26_15-19.png)

![alt text](/assets/img/posts/2026-11-26_15-24.png)

## Summary

While testing as a low-privileged **USER** (Luis), I found that the OOO calendar detail endpoint does not verify that the requested calendar belongs to the requesting user, nor does it check the caller's role within the team. This allows any team member, regardless of role, to enumerate and retrieve **any other member's OOO calendar object**, including the team **ADMIN's**, simply by requesting it by numeric ID.

The listing endpoint (`GET /api/team/ooo-calendars/`) correctly scopes results to the caller's own calendar. However, the detail endpoint:

```
GET /api/team/ooo-calendars/{id}
```

performs **no ownership or role check** on `{id}`, and returns the full calendar object for any ID that exists within the team, regardless of who owns it.

## Steps to Reproduce

1. As the team **ADMIN** (toroyo), create a team and invite a second user (Luis), who is automatically assigned the **USER** role.

![alt text](/assets/img/posts/2026-11-26_15-20.png)

3. Log in as the **USER** (Luis) and, from "Team OOO calendars," create your own OOO calendar entry by clicking **"+ Add calendar."**

![alt text](/assets/img/posts/2026-11-26_15-29.png)
 
5. Intercept the request with Burp. When the calendar entry is created/viewed, the application calls:

```
GET /api/team/ooo-calendars/{id}
```

![alt text](/assets/img/posts/2026-11-26_15-27.png)

where `{id}` is the numeric ID of **your own** calendar object.

4. Send this request to **Intruder** and set `{id}` as a numeric payload position, iterating sequential IDs.

5. Observe the responses:
- **200 OK** → the ID exists and belongs to a calendar in the team (owner can be ADMIN or any other USER member).
- **404 Not Found** → the ID does not exist / is not part of the team.

6. For every `200 OK`, the response discloses the full calendar object, even for calendars you have no UI access to as a USER:

```json
{
  "id": 15436,
  "name": "toroyo",
  "ownerUserId": "624da228-5d78-4043-befd-ce2f416e796c",
  "ownerEmail": "toroyoXXXXXXX@gmail.com",
  "type": "ACL",
  "status": "NEEDS_SETUP",
  "memberCount": 0,
  "canManage": false,
  "createdAt": "2026-11-24T15:23:30.613076Z",
  "updatedAt": "2026-11-24T15:23:30.613076Z",
  "members": []
}
```

In this case, ID `15436` belongs to **toroyo, the team ADMIN**, an object the authenticated USER (Luis) has no legitimate access to through the UI, since the frontend only renders "No admin calendar" / blank for the admin's section.

## Impact

- **Horizontal privilege escalation / IDOR:** any authenticated team member, even the lowest-privileged **USER** role, can enumerate and access OOO calendar objects belonging to **any other member, including the ADMIN**, bypassing the role-based visibility enforced in the UI.
- Disclosed data includes the calendar owner's **email address**, internal **user ID**, calendar **status**, and metadata, information that the application's own access model intends to keep private between the owner and the ADMIN.
- Since OOO calendars can be linked to a real **Google Calendar** that may contain event data, the underlying access-control flaw increases the risk of exposing a connected member's calendar activity, not just metadata, depending on how deeply the API trusts the calendar ID elsewhere in the product.
- The vulnerability requires no special privileges beyond a standard USER account in the team and is trivially automatable (simple ID enumeration via Intruder).

## Root Cause

The `GET /api/team/ooo-calendars/{id}` endpoint validates that the ID exists but does not verify that:
1. The calendar belongs to the requesting user, **or**
2. The requesting user holds the **ADMIN** role for that team.

The listing endpoint correctly scopes by the authenticated user, creating a false sense of security, the flaw only appears when the resource is addressed directly by ID, a classic **Insecure Direct Object Reference (IDOR)**.

## Remediation

- Enforce a server-side authorization check on every object-level endpoint (`/ooo-calendars/{id}`), verifying that the requesting user is either the calendar's owner **or** holds ADMIN privileges within that specific team.
- Return `403 Forbidden` (not `404`) for IDs that exist but are out of scope for the caller, to avoid leaking existence via status-code enumeration, while still not returning object data for unauthorized requests.
- Apply the same object-level check consistently across every endpoint that accepts a resource ID directly, not just the listing/collection endpoints.
