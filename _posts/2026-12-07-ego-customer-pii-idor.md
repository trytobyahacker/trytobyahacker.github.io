---
title: "EGO: IDOR in getCustomerById Endpoint Exposes Customer PII and Store Credit"
date: 2026-12-08 00:00:00 +0000
categories: [Web, IDOR]
tags: [idor, api, bugbounty, access-control, ego]
---
 
## Target
 
EGO (`ego.co.uk`) is the UK e-commerce storefront for EGO Power+, an outdoor power equipment brand (cordless mowers, chainsaws, hedge trimmers, leaf blowers) owned by Chervon. Customers hold an account with a numeric customer ID, used by the storefront to fetch their own profile (name, email, store-credit balance) after login.

![texto alternativo](/assets/img/posts/Screenshot%202026-12-08%20015855.png)
 
## Summary
 
The customer-lookup endpoint lacks any object-level authorization check. Any caller can retrieve another customer's profile, email, first name, last name and store-credit balance, simply by supplying that customer's numeric ID, with no authentication of any kind required. Because customer IDs are sequential, the endpoint is trivially enumerable, and low IDs in the sequence resolve to internal/corporate accounts rather than ordinary customers.
 
## Vulnerability Details
 
- **Endpoint:** `POST /api/commerce/custom/getCustomerById`
- **Host:** `ego.co.uk`
- **Authentication:** None required
- **Authorization check:** Missing, the API does not verify that the requester has any relationship with the requested `id`, nor does it require a session at all
 
## Steps to Reproduce
 
1. Send a request to the endpoint with a known customer ID, no cookies or auth headers attached:
 
   ```http
   POST /api/commerce/custom/getCustomerById HTTP/1.1
   Host: ego.co.uk
   Content-Type: application/json
   Origin: https://ego.co.uk
   Referer: https://ego.co.uk/
 
   {"id":<customer_id>}
   ```

![texto alternativo](/assets/img/posts/Screenshot%202026-12-08%20015452.png)
 
2. Observe the server returns `200 OK` with the full profile for that ID, from a disposable test account:
 
   ```json
   {"customer":{
     "email":"<test_account_email>",
     "firstName":"<first_name>",
     "id":"<customer_id>",
     "lastName":"<last_name>",
     "storeCreditsAmounts":[{"amount":<balance>}]
   }}
   ```
 
3. Repeat the request using a `customerId` that does **not** belong to the test account, one obtained incidentally from an unrelated order lookup, while still sending no authentication. The server again returns `200 OK` with a full profile for that unrelated account:
 
   ```text
   customerId: <redacted>
   has_email: true
   has_first_name: true
   has_last_name: true
   storeCreditsAmounts: [{"amount": 0}]
   ```

![texto alternativo](/assets/img/posts/Screenshot%202026-12-08%20015259.png)
 
4. Query a low value at the start of the ID range. The response resolves to an account on EGO's own corporate email domain rather than an ordinary customer, consistent with an internal or staff account created early in the ID sequence.
 
#### Actual result
 
The server returns another account's email, name and store-credit balance to an unauthenticated caller, based solely on a guessable numeric ID, including, at low IDs, what are plausibly internal/staff accounts.
 
#### Expected result
 
The server should require authentication and verify that the caller is only requesting their own customer record (or holds an administrative role) before returning any profile data.
 
## Impact
 
This vulnerability breaks account-data isolation and allows anyone, authenticated or not, to harvest personal data for the entire customer base by walking a sequential ID space. Potential consequences include:
 
- **Mass PII exposure:** email and full name for every customer, obtainable with no authentication and no rate limiting observed.
- **Exposure of financial information:** store-credit balance is returned alongside the profile.
- **Internal identity exposure:** low IDs resolve to corporate/staff accounts, letting an attacker harvest internal email addresses by enumerating from the start of the range.
- **Downstream account takeover:** any email obtained this way can be fed into other flows (e.g. password reset) to escalate from a PII leak into full account compromise. The actual impact scales with how far down the ID range an attacker is willing to enumerate.
 
## Remediation
 
- Require authentication on `getCustomerById`, and restrict it to returning only the authenticated caller's own record, or require an administrative role for any other lookup.
- Avoid relying on identifier secrecy alone, enforce ownership checks regardless of how predictable the ID is.
- Return only the fields strictly necessary for the calling context; never a store-credit balance from a public, unauthenticated lookup.
- Add rate limiting and ID-enumeration detection.
