# V1/V2 Transition Constraints

> **IMPORTANT**: This page is still under development. Changes may be done.

This page explains the critical constraints that exist during the transition period between v1 and v2 of the DGM API.

---

## ⚠️ Key Constraints Overview

> **TL;DR** — If you're integrating with DGM during the transition period, you need to understand these critical rules:

1. **Per-funeral version locking**: A funeral is locked to a specific version once it has been POST-ed to by one of your systems. If you POST to a v1 endpoint, the funeral is locked to v1. If you POST to a v2 endpoint, the funeral is locked to v2. You cannot mix v1 and v2 on the same funeral.

   Special case: When the stakeholders initiates the funeral process by submitting the Altinn funeral responsibility form, DGM cannot lock the funeral to a version yet, because DGM cannot know which version the recipients of the data support. This means in this case, you will receive an event of a funeral update for both V1 and V2. They share the same funeral ID, so it is possible to match these events.

2. **Graveyard authorities and crematoriums must support both versions**: During the transition, systems for graveyard authorities and crematoriums must handle both v1 and v2 funerals simultaneously because different funeral homes may use different versions. Without support for both versions, a funeral home system cannot submit via v2 because the data might not be receivable. We are avoiding this by requiring support for both versions.

3. **Version lock initiation constraint**: Graveyard authorities and crematoriums cannot be the system that initiates the version lock on a funeral when a funeral home is already set on the funeral (from the Altinn responsibility form). The first POST that locks the version must come from the funeral home's system. Violating this returns **409 Conflict**.

4. **Funeral home change constraint**: Graveyard authorities and crematoriums cannot change the funeral home on a funeral. A petition may include a `funeralHomeId`, but only if it matches the value already on the funeral (which may be null). Violating this returns **409 Conflict**.

5. **HTTP response for violations**: Attempting to interact with a funeral via the wrong version returns **409 Conflict**. This is a permanent signal — the funeral will not become accessible from the other version.

6. **Lookup filtering**: Both v1 and v2 lookup endpoints silently exclude funerals that are locked to the other version, rather than returning a 409 Conflict. See the [Lookup Filtering](#lookup-filtering) section for details.

---

## How Version Locking Works

**Locking happens when a system first interacts with a funeral:**

- First POST to v1 endpoints → funeral locked to v1
- First POST to v2 endpoints → funeral locked to v2
- Once locked, the other version cannot be used for this funeral

**Special case: Altinn responsibility form**

When a stakeholder submits the responsibility form via Altinn as the first action, DGM doesn't know which version track will be used. Therefore:
- An event is emitted on **both** v1 and v2 tracks
- Funeral not yet locked to a version
- The funeral is only locked when a system makes the first POST to either v1 or v2 endpoints

**Why mixing is not allowed:**

V1 uses responsibility statements + v0916 PDF attachments. V2 uses structured petition data (responsibility + grave + rites as JSON). These data models are incompatible under the hood.

**Detecting which track is active:**

- Receive `no.dgm.v1.funeral.updated` event → funeral locked to v1
- Receive `no.dgm.v2.funeral.updated` event → funeral locked to v2
- Receive events on both tracks → funeral not yet locked (Altinn form submitted, waiting for first POST)

Subscribe to both event types and route based on which event you receive.

**API response for version-locked funerals:**

Attempting to write to a funeral via the wrong version returns `409 Conflict`. This applies to all write endpoints (POST petitions, add stakeholder, confirm read, etc.). Treat 409 as a permanent signal — the funeral will not become accessible from the other version at a later point.

---

## Constraints by Actor Type

### Graveyard Authorities and Crematoriums

**Must support both v1 and v2 simultaneously** because - without support for both versions - a funeral home system won't be allowed to submit via v2 because the data might not be receivable in your end. 

**Version lock initiation constraint:**
- ❌ Cannot make the first POST (that would lock the version) when the funeral already has a funeral home set → **409 Conflict**
- ✅ Can make the first POST if no funeral home is set on the funeral yet

**Why:** If the funeral has a funeral home, the version lock should be initiated by that funeral home's system — not yours. You cannot know which version the funeral home supports, and locking it to the wrong version would prevent the funeral home from interacting entirely.

**Funeral home change constraint:**
- ❌ Cannot send a `funeralHomeId` that differs from the one currently on the funeral → **409 Conflict**
- ✅ Can submit petitions that leave the funeral home unchanged from what it already is.

**Why:** You cannot know which version the funeral home supports. DGM must ensure the funeral home is always set by the funeral home's own system when a funeral home is engaged.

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
Does your petition include a `funeralHomeId` that differs from what is currently on the funeral?
├─ YES → ❌ NOT ALLOWED — GPM/CREM cannot change the funeral home (409 Conflict)
└─ NO
   └─ Is the funeral already version-locked?
      ├─ NO (not locked yet)
      │  └─ Does the funeral already have a funeral home set?
      │     ├─ YES → ❌ NOT ALLOWED — GPM/CREM cannot initiate the version lock (409 Conflict)
      │     └─ NO  → ✅ Allowed — your POST will lock the version
      └─ YES (already locked)
         └─ Is it locked to a different version than you are using?
            ├─ YES → ❌ NOT ALLOWED (409 Conflict)
            └─ NO  → ✅ Allowed
```

**Lookup endpoints filter by version:** If you query a funeral via a lookup endpoint and the funeral is locked to a different version, it will not appear in the results. You will receive an empty result — not a 409 error. Always use the lookup endpoint that matches the version track you are operating on.

### For Funeral Homes

```
Have you migrated to v2?
├─ YES
│  └─ ✅ Use v2 for all new funerals
└─ NO
   └─ ✅ Use v1 for all new funerals
```

---

## Lookup Filtering

Both v1 and v2 lookup endpoints filter results by version lock:

- **V1 lookup** returns only funerals that are unlocked or locked to v1. Funerals locked to v2 are silently excluded.
- **V2 lookup** returns only funerals that are unlocked or locked to v2. Funerals locked to v1 are silently excluded.

This means you will get a filtered set of funerals, not a 409 Conflict, if you query for a funeral that is locked to the other version.

---

## Related Documentation

- [Migration Guide](v2-integration-migration-guide) — Step-by-step guide for migrating from v1 to v2
- [Change Set](v2-integration-change-set) — Complete list of breaking changes and new features
- [Events](v2-integration-events) — Integration events and subscriptions for both versions
- [Getting Started](v2-integration-getting-started) — Introduction to DGM v2 concepts
