# V1/V2 Transition Constraints

> **IMPORTANT**: This page is still under development. Changes may be done.

This page explains the critical constraints that exist during the transition period between v1 and v2 of the DGM API.

---

## ⚠️ Key Constraints Overview

> **TL;DR** — If you're integrating with DGM during the transition period, you need to understand these three critical rules:

1. **Per-funeral version blocking**: A funeral is locked to a specific version once it has been interacted with by one of your systems. If you POST to a v1 endpoint, you block v2. If you POST to a v2 endpoint, you block v1. You cannot mix v1 and v2 on the same funeral. 

   Special case: When the stakeholders initiates the funeral process by submitting the Altinn funeral responsibility form, DGM cannot lock the funeral to a version yet, because DGM cannot know which version the recipients of the data support. This means in this case, you will receive an event of a funeral update for both V1 and V2. They share the same funeral ID, so it is possible to match these events.

2. **Graveyard authorities and crematoriums must support both versions**: During the transition, systems for graveyard authorities and crematoriums must handle both v1 and v2 funerals simultaneously because different funeral homes may use different versions. Without support for both versions, a funeral home system cannot submit via v2 because the data might not be receivable. We are avoiding this by requiring support for both versions. 

3. **Initial POST constraint for graveyard authorities and crematoriums**: You are **not allowed** to make the initial POST on a funeral when both of these conditions are true:
   - It is the first POST operation on that funeral (no data submitted yet)
   - The petition specifies a funeral home
   
    This is because you won't know which version the funeral home supports. This will be enforced by DGM as a validation rule as well.

---

## How Version Blocking Works

**Blocking happens when a system first interacts with a funeral:**

- First POST to v1 endpoints → v2 track blocked
- First POST to v2 endpoints → v1 track blocked
- Once blocked, the opposite track remains blocked permanently

**Special case: Altinn responsibility form**

When a stakeholder submits the responsibility form via Altinn as the first action, DGM doesn't know which version track will be used. Therefore:
- An event is emitted on **both** v1 and v2 tracks
- No track is blocked yet
- The track is only blocked when a system makes the first POST to either v1 or v2 endpoints

**Why mixing is not allowed:**

V1 uses responsibility statements + v0916 PDF attachments. V2 uses structured petition data (responsibility + grave + rites as JSON). These data models are incompatible under the hood.

**Detecting which track is active:**

- Receive `no.dgm.v1.funeral.updated` event → v1 active, v2 blocked
- Receive `no.dgm.v2.funeral.updated` event → v2 active, v1 blocked
- Receive events on both tracks → no track blocked yet (Altinn form submitted, waiting for first POST)

Subscribe to both event types and route based on which event you receive.

---

## Constraints by Actor Type

### Graveyard Authorities and Crematoriums

**Must support both v1 and v2 simultaneously** because - without support for both versions - a funeral home system won't be allowed to submit via v2 because the data might not be receivable in your end. 

**Initial POST constraint:**
- ❌ Cannot make initial POST when petition specifies a `funeralHomeId`
- ✅ Can make initial POST without specifying funeral home
- ✅ Can make subsequent POSTs on funerals that already have data

**Why:** You don't know if the funeral home supports v1 or v2. Blocking the wrong track would prevent them from interacting with the funeral.

**Impact:** Funeral homes typically initiate data flow, so this likely affects only a small number of cases.

### Funeral Homes

Before funeral home systems can go live with v2 in produciton, all graveyard authority- and crematorium systems must be in production with support for both versions.

You'll only need to support one version at a time, and you dictate to a larger degree what track is used on a funeral.

**Migration options:**
- **Hard cutover**: Switch all systems to v2 on a specific date. If you do this, keep in mind that funerals that are started on have to be completed outside DGM, as they can't be converted to version 2 from version 1.
- **Gradual rollout**: Run both versions in parallel temporarily. This would require more complexity to handle both tracks. You still can't mix v1 and v2 on the same funeral.

---

## Transition Phase Decision Guide

Use this decision tree to determine what actions you can take:

### For Graveyard Authorities and Crematoriums

```
Is this the FIRST POST on this funeral?
├─ YES
│  └─ Does the petition specify a funeralHomeId?
│     ├─ YES → ❌ NOT ALLOWED during transition
│     └─ NO → ✅ Allowed (use v2)
└─ NO (funeral already has data)
   └─ ✅ Allowed (use the same track that's already active)
```

### For Funeral Homes

```
Have you migrated to v2?
├─ YES
│  └─ ✅ Use v2 for all new funerals
└─ NO
   └─ ✅ Use v1 for all new funerals
```

---

## Related Documentation

- [Migration Guide](v2-integration-migration-guide) — Step-by-step guide for migrating from v1 to v2
- [Change Set](v2-integration-change-set) — Complete list of breaking changes and new features
- [Events](v2-integration-events) — Integration events and subscriptions for both versions
- [Getting Started](v2-integration-getting-started) — Introduction to DGM v2 concepts
