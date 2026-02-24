# Migration from V1 to V2

> **IMPORTANT**: This page is still under development. Changes may be done.

> **IMPORTANT**: v2 is available as draft, and is not stable yet. The release date of the stable v2 version will be announced early in 2026. 

This guide walks you through migrating your integration from v1 to v2 of the DGM API. It is organized around the workflows you already use, showing what changed and what to do differently. For the full list of changes, see the [change set](v2-integration-change-set).

The guide applies to all system providers — funeral homes, graveyard authorities, and crematoriums. Where a step differs between actor types, it is called out explicitly.

---

## Before you begin

### V1 and V2 are mutually exclusive

When a funeral first receives data via v1 or v2 endpoints, the version is locked for that funeral. You cannot mix v1 and v2 on the same funeral. This means:

- **Graveyard authorities and crematoriums** must support both v1 and v2 simultaneously during the transition, because different funeral homes may use different versions.
- **Funeral homes** can migrate at their own pace — once you switch to v2, all new funerals you initiate will use v2.

Read more in [the change set](v2-integration-change-set#v1-and-v2-flows-are-mutually-exclusive).

### Transition constraint for graveyard authorities and crematoriums

During the transition, graveyard authorities and crematoriums are **not allowed** to POST a petition when both of the following are true:
- It is the initial POST on that funeral
- The petition specifies a funeral home

This prevents data from being locked to a version the funeral home's system can't handle. Read more in [the change set](v2-integration-change-set#contraint-for-graveyard-authorities-and-crematoriums-during-transition).

### Useful links

- [Full change set](v2-integration-change-set)
- [V2 API reference (Swagger)](https://sfvt.apps.tt02.altinn.no/dgm/openapi/scalar-ui/)
- [V2 guides overview](v2-integration-guides-overview)
- [V2 glossary](v2-integration-glossary)

---

## Step 1: Update authentication headers

**What changed:** The headers `x-synchronization-id`, `x-organization-id`, and `x-location-id` are replaced by a single `dgm-actor-id` header. 

**Good news:** `dgm-actor-id` already works in v1 and takes precedence over the old headers. You can migrate this step immediately, before touching any other endpoint.

| Actor type | `dgm-actor-id` value |
| - | - |
| Graveyard authority | Municipality number (e.g. `0301`) |
| Crematorium | Organization number (9 digits) |
| Funeral home | Listing ID (assigned at DGM registration, retrievable via `GET /v2/funeral-homes`) |

**Action:** Replace all old identifier headers with `dgm-actor-id` in your HTTP client configuration. See [Authentication](v2-integration-authentication) for full details.

---

## Step 2: Update event subscriptions

The integration event is versioned alongside the API. V2 uses a new event type with a different payload.

### Event type rename

| V1 | V2 |
| - | - |
| `no.dgm.v1.funeral.updated` | `no.dgm.v2.funeral.updated` |

### Payload changes

**V1 payload:**
```json
{
    "funeralId": "...",
    "responsibilityStatementId": "...",
    "partyId": "...",
    "locationIds": ["0301"],
    "crematoriumId": null,
    "funeralHomeId": "12345"
}
```

**V2 payload:**
```json
{
    "funeralId": "...",
    "submissionId": "...",
    "stakeholderId": "...",
    "graveyardAuthorities": ["0301"],
    "crematoriumId": null,
    "funeralHomeId": "12345"
}
```

**Summary of changes:**

| V1 field | V2 field | Notes |
| - | - | - |
| `responsibilityStatementId` | _(removed)_ | Replaced by `submissionId` |
| _(new)_ | `submissionId` | Identifies the petition submission that triggered the event |
| `partyId` | `stakeholderId` | Renamed |
| `locationIds` | `graveyardAuthorities` | Renamed |

**How to filter events (unchanged pattern):**

- **Funeral homes:** Filter on `funeralHomeId` matching your listing ID
- **Graveyard authorities:** Filter on `graveyardAuthorities` containing your municipality number
- **Crematoriums:** Filter on `crematoriumId` matching your organization number

**Action:** Update your event handler to expect the v2 event type and payload shape. The `submissionId` is now the key identifier you'll use to fetch petition data. See [Events](v2-integration-events) for full details.

---

## Step 3: Migrate the core workflow

This section covers the main integration flows. In v1, the typical workflow was:

1. Look up funerals for a bereaved person
2. Attach the bereaved as a party (if not found)
3. Create a responsibility statement and upload a v0916 PDF
4. Wait for the bereaved to sign in Altinn
5. Receive an event, fetch the responsibility statement and petition data

In v2, this becomes:

1. Look up funerals for a bereaved person
2. Add the bereaved as a stakeholder (if not found)
3. Submit a petition (contains responsibility statement + grave + rites as structured data)
4. Wait for the bereaved to sign in Altinn
5. Receive an event, fetch the petition, and confirm receipt

The following subsections walk through each part.

### 3a. Looking up funerals

The endpoint is the same, but the response model has changed.

| | V1 | V2 |
| - | - | - |
| **Endpoint** | `POST /dgm/api/v1/funeral-lookup` | `POST /dgm/api/v2/funeral-lookup` |
| **Request** | `{ "ssn": "..." }` | `{ "ssn": "..." }` (unchanged) |

**V1 response:**
```json
[
    {
        "deceasedName": "SKJØR FARGE",
        "deceasedSsn": "30874996692",
        "funeralId": "06dd9f48-bd18-4479-a43f-414596717fb2",
        "partyId": "06bfd3ce-2a81-4e7a-be75-d3a992ba0c89",
        "currentStatement": null,
        "hasResponsible": false
    }
]
```

**V2 response:**
```json
[
    {
        "deceasedName": "SKJØR FARGE",
        "deceasedSsn": "30874996692",
        "funeralId": "06dd9f48-bd18-4479-a43f-414596717fb2",
        "stakeholderId": "06bfd3ce-2a81-4e7a-be75-d3a992ba0c89",
        "funeralResponsibleId": null
    }
]
```

**What to change in your code:**
- Rename `partyId` → `stakeholderId` in your response parsing
- Replace `currentStatement` and `hasResponsible` with `funeralResponsibleId` — if it is `null`, nobody has claimed responsibility yet; if set, it contains the `stakeholderId` of the funeral responsible

### 3b. Adding a stakeholder (was: attaching a party)

| | V1 | V2 |
| - | - | - |
| **Endpoint** | `POST /dgm/api/v1/party` | `POST /dgm/api/v2/stakeholders` |

**V1 request:**
```json
{
    "deceasedSsn": "30874996692",
    "ssn": "21833148955",
    "relationToDeceasedPerson": "Cohabitant",
    "hasDeclaration": false,
    "createIfNoEdm": false
}
```

**V2 request:**
```json
{
    "deceasedSsn": "30874996692",
    "ssn": "21833148955",
    "relationToDeceasedPerson": "Cohabitant"
}
```

**What changed:**
- `hasDeclaration` is removed. Declarations are now uploaded separately via `POST /v2/stakeholders/{id}/declaration`. See [Guide: Declarations](v2-integration-guides-declaration).
- `createIfNoEdm` is removed. Creating a funeral manually is now a separate explicit action. See [3c. Creating a funeral manually](#3c-creating-a-funeral-manually).
- The **response shape changed**: V1 returned `{ "id": "..." }`, V2 returns a raw GUID string `"06bfd3ce-..."`.
- V2 returns **400 Bad Request** if the stakeholder already exists on the funeral. V1 silently returned OK.

**Action:** Update request payloads, adjust response parsing for the raw GUID, and handle 400 errors for duplicate stakeholders. See [Guide: Add Stakeholder](v2-integration-guides-addstakeholder) for details.

### 3c. Creating a funeral manually

In v1, you could set `createIfNoEdm: true` on the `POST /v1/party` request to create a funeral when the electronic death certificate had not yet been issued.

In v2, this is a **separate, explicit endpoint**:

```http
POST /dgm/api/v2/funerals
{
    "deceasedSsn": "30874996692"
}
```

**When to use:** Only when the funeral does not yet exist in DGM (the deceased hasn't been confirmed in Folkeregisteret) and the funeral process needs to start immediately.

**Important:** Funerals created this way are in an **unconfirmed state** — no integration events or SMS notifications are sent to other stakeholders until Folkeregisteret confirms the death. See [Guide: Creating a Funeral](v2-integration-guides-createfuneral) for full details and caveats.

### 3d. Submitting a petition

This is the most significant change in v2. The v1 flow of creating a responsibility statement and uploading a v0916 PDF is replaced by a single `petition` endpoint that accepts all funeral data as structured JSON.

> **Note on V1 funeral petitions:** V1 did have `POST /v1/funeral-petitions`, and some system providers may have started or completed an integration against it. However, this endpoint was never enabled in production. If you built against it, the V2 petition flow is conceptually similar but has significant differences (see the comparison table below). Regardless, the primary migration path for most providers is from the responsibility statement + v0916 PDF pattern described below.

#### What you had in V1

In v1, submitting funeral data was a multi-step process:

1. `POST /v1/responsibility-statements` → create an unsigned responsibility statement, get its ID
2. `POST /v1/responsibility-statements/{id}/attachment` → upload the v0916 PDF containing grave, rites, and other details
3. Wait for the bereaved to sign the responsibility statement in Altinn
4. Receive a `no.dgm.v1.funeral.updated` event

The responsibility statement carried the core decisions (funeral home, cremation/burial, place of death), while the v0916 PDF carried everything else (grave details, rites, etc.) as an unstructured document.

#### What you do in V2

In v2, a single `petition` replaces both the responsibility statement and the v0916 PDF. All data — responsibility statement, grave, and rites — is submitted as structured JSON in one request:

```http
POST /dgm/api/v2/petitions
{
    "stakeholderId": "6EB51D2F-D2B8-4C72-B6BD-FCB0CA56E609",
    "data": {
        "responsibilityStatement": {
            "funeralHomeId": "8A7A3678-2CFD-4CA0-84ED-DA7770764B77",
            "placeOfDeathLocationId": "3019",
            "hasNotifiedNextOfKin": true,
            "allowFuneralHomeToContactNextOfKin": true,
            "cremation": null,
            "coffinBurial": {
                "burialLocationId": "3019"
            }
        },
        "grave": {
            "newGrave": {
                "graveyardId": "cd58cdc2-2601-439d-b45f-8444db886bdd",
                "graveTypeCode": "COFFIN_ORDINARY",
                "graveResponsibleSsn": "21833148955"
            }
        },
        "rites": [
            {
                "riteTypeCode": "COFFIN_BURIAL",
                "location": { "name": "Vestby Kirke" },
                "timestamp": "2026-01-05T12:00:00+01:00"
            }
        ]
    }
}
```

The response is `200 OK` with a `submissionId` as a raw GUID:
```
b13b9cbd-5abe-4ff5-bd2c-227d12f924f2
```

This `submissionId` is your reference for tracking, fetching, and confirming the petition going forward.

#### What changed — summary

| Aspect | V1 (responsibility statement + v0916 PDF) | V2 (petition) |
| - | - | - |
| Submitting data | Two calls: `POST /v1/responsibility-statements` + `POST .../attachment` | One call: `POST /v2/petitions` |
| Funeral data format | Core fields as JSON + remaining details as v0916 PDF | All data as structured JSON — no PDF needed |
| Identifier for the bereaved | `partyId` | `stakeholderId` |
| Response | Responsibility statement ID | `submissionId` (for tracking, fetching, confirming) |
| Signing | Bereaved signs responsibility statement in Altinn | Bereaved signs petition in Altinn (same UX, different scope) |

#### How to migrate

1. **Map your responsibility statement fields** to the `responsibilityStatement` part of the petition. The fields are largely the same (funeral home, cremation/burial, place of death, notification flags).
2. **Extract structured data from your v0916 PDF generation logic** and map it to the `grave` and `rites` parts of the petition. See [Guide: Petition](v2-integration-guides-petition) for the full schema, validation rules, and examples.
3. **Replace the two POST calls** with a single `POST /v2/petitions`.
4. **Store the returned `submissionId`** — you'll use it to fetch the petition after signing, and to confirm receipt.

### 3e. Receiving events and fetching data

After the bereaved signs the petition, DGM publishes a `no.dgm.v2.funeral.updated` event. The event contains the `submissionId`.

#### V1 flow

1. Receive `no.dgm.v1.funeral.updated` event
2. `GET /v1/responsibility-statements/{responsibilityStatementId}` → responsibility statement data
3. `GET /v1/responsibility-statements/{responsibilityStatementId}/attachment` → V0916 PDF
4. `GET /v1/documents?...` → other attachments (declarations, ash scattering permits)

`GET /v1/funeral-petitions/{partyId}` → Never made it to production, but returned a composite response with deceased info, party info, and petition data

#### V2 flow

1. Receive `no.dgm.v2.funeral.updated` event
2. `GET /v2/petitions/{submissionId}` → petition data (responsibility statement, grave, rites) + `signedAt`
3. `POST /v2/petitions/{submissionId}/confirm` → **confirm that you've read the data** _(new in V2)_
4. Optionally: `GET /v2/funerals/{funeralId}` → current funeral state (deceased info, stakeholders, funeral responsible)

**Important changes:**

- **The v1 composite response is split.** In v1, `GET /v1/funeral-petitions/{partyId}` returned everything in one call — deceased info, party info, and petition data. In v2, this is separated:
  - **Petition data** → `GET /v2/petitions/{submissionId}` (what was submitted: responsibility statement, grave, rites, signedAt)
  - **Funeral state** → `GET /v2/funerals/{funeralId}` (who is involved: deceased, stakeholders, funeral responsible)

- **Read confirmation is new and expected.** After fetching the petition, call `POST /v2/petitions/{submissionId}/confirm` with the correct `dgm-actor-id` header. This allows DGM to track that the data reached all relevant parties. If your system serves multiple actors (e.g., both a graveyard authority and a crematorium), confirm separately for each.

- **No more responsibility statement endpoints.** All the `GET /v1/responsibility-statements/{id}` and attachment endpoints are discontinued. The responsibility statement data is now part of the petition response.

**Action:** Replace your event handler and data fetching logic. Use `submissionId` from the event to fetch via `GET /v2/petitions/{submissionId}`, then confirm via `POST /v2/petitions/{submissionId}/confirm`. See [Guide: Petition — Fetch data](v2-integration-guides-petition#fetch-data) for details.

### 3f. Updating funeral data

The pattern for submitting updates is the same as the initial submission — `POST /v2/petitions`.

DGM uses a **merge strategy**: you only need to include the parts that changed. For example, if only the rites need updating, you can submit a petition with only `rites` filled in, and DGM will carry forward the previously applied `responsibilityStatement` and `grave`. However, we recommend submitting the entire petition data to avoid unforseen merging issues.

Every update triggers a new signing flow for the stakeholder. Avoid unnecessary re-posts, as each one generates an SMS notification.

See [Guide: Petition — Update semantics](v2-integration-guides-petition#update-semantics) for details.

---

## Step 4: Migrate supporting endpoints

### 4a. Stakeholder contact details and addresses

The path segment `party` is renamed to `stakeholders`, and the response format has changed to an **envelope pattern** where data is nested inside a `data` property alongside a `source` field.

**Contact details:**

| | V1 | V2 |
| - | - | - |
| **GET** | `/v1/party/{partyId}/contact-details` | `/v2/stakeholders/{id}/contact-details` |
| **POST** | `/v1/party/{partyId}/contact-details` | `/v2/stakeholders/{id}/contact-details` |

V1 returned a single flat object:
```json
{ "phone": "12345678", "email": "test@example.com", "source": "Other" }
```

V2 returns a list of envelope objects:
```json
[
    { "data": { "phone": "12345678", "email": "test@example.com" }, "source": "Krr" },
    { "data": { "phone": "87654321", "email": "other@example.com" }, "source": "Other" }
]
```

**Addresses:**

| | V1 | V2 |
| - | - | - |
| **GET** | `/v1/party/{partyId}/addresses` | `/v2/stakeholders/{id}/addresses` |
| **POST** | `/v1/party/{partyId}/addresses` | `/v2/stakeholders/{id}/addresses` |

V1 returned flat objects with `municipalityNumber`:
```json
{ "streetName": "Testveien", "streetNumber": "1", "postalCode": "7030", "city": "Trondheim", "municipalityNumber": "5001", "source": "Other" }
```

V2 returns envelope objects with the field renamed to `municipality`:
```json
{
    "data": { "streetName": "Testveien", "streetNumber": "1", "postalCode": "7030", "city": "Trondheim", "municipality": "5001" },
    "source": "Other"
}
```

**What to change in your code:**
- Update all URL paths from `party/{partyId}` to `stakeholders/{id}`
- Parse the new envelope structure: access fields via `item.data.phone` instead of `item.phone`
- Rename `municipalityNumber` → `municipality` in address parsing
- Expect a **list** instead of a single object for both contact details and addresses

See [Guide: Contact Details and Addresses](v2-integration-guides-contactdetails) for details.

### 4b. Documents → domain-specific endpoints

The generic `documents` endpoints are **discontinued** in v2. They are replaced by domain-specific endpoints under the stakeholder resource.

| V1 | V2 replacement | Purpose |
| - | - | - |
| `POST /v1/documents` (type: AshScatteringPermit) | `POST /v2/stakeholders/{id}/ash-scattering-permits` | Upload ash scattering permit |
| `GET /v1/documents` (type: AshScatteringPermit) | `GET /v2/stakeholders/{id}/ash-scattering-permits` | List permits |
| `GET /v1/documents/{id}` (type: AshScatteringPermit) | `GET /v2/stakeholders/{id}/ash-scattering-permits/{permitId}` | Download permit |
| `POST /v1/documents` (type: Declaration) | `POST /v2/stakeholders/{id}/declaration` | Upload declaration |
| `GET /v1/documents/{id}` (type: Declaration) | `GET /v2/stakeholders/{id}/declaration` | Download declaration |

**Action:** Replace generic document upload/download calls with the appropriate domain-specific endpoint. See [Guide: Ash Scattering Permits](v2-integration-guides-ashscatteringpermit) and [Guide: Declarations](v2-integration-guides-declaration).

### 4c. Funeral home information

| V1 | V2 | Notes |
| - | - | - |
| `GET /v1/funeral-homes/{id}/contact-details` | `GET /v2/funeral-homes/{id}` | Endpoint renamed; returns funeral home info including phone |
| `GET /v1/funeral-homes` | `GET /v2/funeral-homes` | Response now includes `phone` field |

The v2 response for a single funeral home now directly includes the phone number and organization number, so there is no longer a separate contact-details sub-resource.

### 4d. Definitions (grave types, rite types)

| V1 | V2 | Notes |
| - | - | - |
| `GET /v1/definitions/grave-types` | `GET /v2/definitions/grave-types` | Property rename |
| `GET /v1/definitions/rite-types` | `GET /v2/definitions/rite-types` | Property rename |

The `deprecatedFrom` field is renamed to `validTo` to better reflect its purpose. If your code references `deprecatedFrom`, rename it to `validTo`.

Additionally, rite timestamps now use `DateTimeOffset` instead of `DateTime`:
- V1: `"2026-01-09T14:30:00"`
- V2: `"2026-01-09T14:30:00+02:00"`

Ensure your date parsing handles the timezone offset.

---

## Step 5: Quick-reference endpoint mapping

| V1 Endpoint | V2 Endpoint | Section |
| - | - | - |
| `POST /v1/funeral-lookup` | `POST /v2/funeral-lookup` | [3a](#3a-looking-up-funerals) |
| `POST /v1/party` | `POST /v2/stakeholders` | [3b](#3b-adding-a-stakeholder-was-attaching-a-party) |
| `POST /v1/party` (with `createIfNoEdm`) | `POST /v2/funerals` + `POST /v2/stakeholders` | [3c](#3c-creating-a-funeral-manually) |
| `POST /v1/responsibility-statements` | `POST /v2/petitions` | [3d](#3d-submitting-a-petition) |
| `POST /v1/responsibility-statements/{id}/attachment` | _(not needed — data is structured)_ | [3d](#3d-submitting-a-petition) |
| `GET /v1/responsibility-statements/{id}` | `GET /v2/petitions/{submissionId}` | [3e](#3e-receiving-events-and-fetching-data) |
| `GET /v1/responsibility-statements/{id}/attachment` | _(discontinued)_ | [3d](#3d-submitting-a-petition) |
| `GET /v1/responsibility-statements/{id}/status` | `GET /v2/petitions/{submissionId}/status` | [Change set](v2-integration-change-set#new-endpoints-for-funeral-petitions) |
| `POST /v1/funeral-petitions` | `POST /v2/petitions` | [3d](#3d-submitting-a-petition) |
| `GET /v1/funeral-petitions/{partyId}` | `GET /v2/petitions/{submissionId}` + `GET /v2/funerals/{funeralId}` | [3e](#3e-receiving-events-and-fetching-data) |
| `POST /v1/party/{id}/addresses` | `POST /v2/stakeholders/{id}/addresses` | [4a](#4a-stakeholder-contact-details-and-addresses) |
| `GET /v1/party/{id}/addresses` | `GET /v2/stakeholders/{id}/addresses` | [4a](#4a-stakeholder-contact-details-and-addresses) |
| `POST /v1/party/{id}/contact-details` | `POST /v2/stakeholders/{id}/contact-details` | [4a](#4a-stakeholder-contact-details-and-addresses) |
| `GET /v1/party/{id}/contact-details` | `GET /v2/stakeholders/{id}/contact-details` | [4a](#4a-stakeholder-contact-details-and-addresses) |
| `POST /v1/documents` | Domain-specific endpoints | [4b](#4b-documents--domain-specific-endpoints) |
| `GET /v1/documents` | Domain-specific endpoints | [4b](#4b-documents--domain-specific-endpoints) |
| `GET /v1/documents/{id}` | Domain-specific endpoints | [4b](#4b-documents--domain-specific-endpoints) |
| `GET /v1/funeral-homes/{id}/contact-details` | `GET /v2/funeral-homes/{id}` | [4c](#4c-funeral-home-information) |
| `GET /v1/funeral-homes` | `GET /v2/funeral-homes` | [4c](#4c-funeral-home-information) |
| `GET /v1/definitions/grave-types` | `GET /v2/definitions/grave-types` | [4d](#4d-definitions-grave-types-rite-types) |
| `GET /v1/definitions/rite-types` | `GET /v2/definitions/rite-types` | [4d](#4d-definitions-grave-types-rite-types) |
| _(new)_ | `POST /v2/petitions/{submissionId}/confirm` | [3e](#3e-receiving-events-and-fetching-data) |
| _(new)_ | `GET /v2/petitions/{submissionId}/status` | [Change set](v2-integration-change-set#new-endpoints-for-funeral-petitions) |
| _(new)_ | `POST /v2/funerals` | [3c](#3c-creating-a-funeral-manually) |
| _(new)_ | `GET /v2/funerals/{funeralId}` | [3e](#3e-receiving-events-and-fetching-data) |
| _(new)_ | `POST /v2/stakeholders/{id}/ash-scattering-permits` | [4b](#4b-documents--domain-specific-endpoints) |
| _(new)_ | `GET /v2/stakeholders/{id}/ash-scattering-permits` | [4b](#4b-documents--domain-specific-endpoints) |
| _(new)_ | `GET /v2/stakeholders/{id}/ash-scattering-permits/{permitId}` | [4b](#4b-documents--domain-specific-endpoints) |
| _(new)_ | `POST /v2/stakeholders/{id}/declaration` | [4b](#4b-documents--domain-specific-endpoints) |
| _(new)_ | `GET /v2/stakeholders/{id}/declaration` | [4b](#4b-documents--domain-specific-endpoints) |

---

## Step 6: Data format changes checklist

Use this checklist to verify that your parsing code handles all the data format changes between v1 and v2.

- [ ] **`partyId` → `stakeholderId`** — renamed in funeral lookup response, petition payload, and event data
- [ ] **`currentStatement` / `hasResponsible` → `funeralResponsibleId`** — funeral lookup response restructured
- [ ] **Stakeholder POST response** — was `{ "id": "..." }`, now raw GUID string
- [ ] **Contact details response** — was a single flat object, now a list of `{ data, source }` envelopes
- [ ] **Address response** — was a flat object, now a `{ data, source }` envelope; `municipalityNumber` → `municipality`
- [ ] **Petition GET response** — no longer includes deceased/party info; only `stakeholderId`, `data`, `signedAt`
- [ ] **Petition POST status code** — was `202 Accepted` (no body), now `200 OK` (returns `submissionId`)
- [ ] **Event type** — `no.dgm.v1.funeral.updated` → `no.dgm.v2.funeral.updated`
- [ ] **Event payload** — `responsibilityStatementId` removed, `submissionId` added, `locationIds` → `graveyardAuthorities`
- [ ] **`deprecatedFrom` → `validTo`** — in grave type and rite type definition responses
- [ ] **Rite timestamps** — `DateTime` → `DateTimeOffset` (now includes timezone offset)
- [ ] **Identifier headers** — `x-synchronization-id` / `x-organization-id` / `x-location-id` → `dgm-actor-id`
- [ ] **Read confirmations** — implement `POST /v2/petitions/{submissionId}/confirm` after fetching petition data
- [ ] **Funeral home listing response** — now includes `phone` field