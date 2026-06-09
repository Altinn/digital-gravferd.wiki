# Change set for v2

> **IMPORTANT**: This page is still under development. Changes may be done.

> **IMPORTANT**: v2 is available as draft, and is not stable yet. The release date of the stable v2 version will be announced early in 2026. 

This document serves as an overview of the changes from version 1 to version 2. For migration steps, please refer to [the migration guide](v2-integration-migration-guide).

## Breaking Changes

### Legacy endpoints are discontinued

All endpoints prefixed with either `/dgm/api/funeral-home/` or `/dgm/api/graveyard-authority/` are removed. V1 already have established replacements for these, and most of those are continued directly or with minor changes in v2. Please refer to the table beneath to see how the legacy endpoints map to v1. This might be useful when migrating from v1 to v2. Endpoints from v1 that are discontinued or changed from v1 to v2 are highlighted in other sections under [Breaking Changes](#breaking-changes) and also briefly in [here](#overview-of-continuation-of-endpoints-from-v1-to-v2). 

**Funeral Home**

| Legacy Endpoints | Corresponding v1 endpoint | 
| - | - |
| `POST: /dgm/api/funeral-home/attachments` | `POST: /dgm/api/v1/documents` |  
| `GET: /dgm/api/funeral-home/attachments` | `GET: /dgm/api/v1/documents` | 
| `GET: /dgm/api/funeral-home/attachments/{id}` | `GET: /dgm/api/v1/documents/{id}` | 
| `POST: /dgm/api/funeral-home/lookup` | `POST: /dgm/api/v1/funeral-lookup` | 
| `POST: /dgm/api/funeral-home/party` | `POST: /dgm/api/v1/party` | 
| `POST: /dgm/api/funeral-home/party/{id}/addresses` | `POST: /dgm/api/v1/party/{partyId}/addresses` | 
| `GET: /dgm/api/funeral-home/party/{id}/addresses` | `GET: /dgm/api/v1/party/{partyId}/addresses` | 
| `POST: /dgm/api/funeral-home/party/{id}/contact-details` | `POST: /dgm/api/v1/party/{partyId}/contact-details` | 
| `GET: /dgm/api/funeral-home/party/{id}/contact-details` | `GET: /dgm/api/v1/party/{partyId}/contact-details` | 
| `POST: /dgm/api/funeral-home/responsibility-statements` | `POST: /dgm/api/v1/responsibility-statements` | 
| `GET: /dgm/api/funeral-home/responsibility-statements/{id}` | `GET: /dgm/api/v1/responsibility-statements/{id}` | 
| `POST: /dgm/api/funeral-home/responsibility-statements/{id}/attachment` | `POST: /dgm/api/v1/responsibility-statements/{id}/attachment` | 
| `GET: /dgm/api/funeral-home/responsibility-statements/{id}/attachment` | `GET: /dgm/api/v1/responsibility-statements/{id}/attachment` | 
| `GET: /dgm/api/funeral-home/responsibility-statements/{id}/status` | `GET: /dgm/api/v1/responsibility-statements/{id}/status` | 

**Graveyard Authority**

| Legacy Endpoints | Corresponding v1 endpoint | 
| - | - |
| `POST: /dgm/api/graveyard-authority/attachments` | `POST: /dgm/api/v1/documents` |  
| `GET: /dgm/api/graveyard-authority/attachments` | `GET: /dgm/api/v1/documents` | 
| `GET: /dgm/api/graveyard-authority/attachments/{id}` | `GET: /dgm/api/v1/documents/{id}` | 
| `POST: /dgm/api/graveyard-authority/lookup` | `POST: /dgm/api/v1/funeral-lookup` | 
| `POST: /dgm/api/graveyard-authority/party` | `POST: /dgm/api/v1/party` | 
| `POST: /dgm/api/graveyard-authority/party/{id}/addresses` | `POST: /dgm/api/v1/party/{partyId}/addresses` | 
| `GET: /dgm/api/graveyard-authority/party/{id}/addresses` | `GET: /dgm/api/v1/party/{partyId}/addresses` | 
| `POST: /dgm/api/graveyard-authority/party/{id}/contact-details` | `POST: /dgm/api/v1/party/{partyId}/contact-details` | 
| `GET: /dgm/api/graveyard-authority/party/{id}/contact-details` | `GET: /dgm/api/v1/party/{partyId}/contact-details` | 
| `POST: /dgm/api/graveyard-authority/responsibility-statements` | `POST: /dgm/api/v1/responsibility-statements` | 
| `GET: /dgm/api/graveyard-authority/responsibility-statements/{id}` | `GET: /dgm/api/v1/responsibility-statements/{id}` | 
| `POST: /dgm/api/graveyard-authority/responsibility-statements/{id}/attachment` | `POST: /dgm/api/v1/responsibility-statements/{id}/attachment` | 
| `GET: /dgm/api/graveyard-authority/responsibility-statements/{id}/attachment` | `GET: /dgm/api/v1/responsibility-statements/{id}/attachment` | 
| `GET: /dgm/api/graveyard-authority/funeral-home/{id}/contact-details` | `GET: /dgm/api/v1/funeral-homes/{id}/contact-details` |

### Responsibility statement endpoints are discontinued

The following endpoints for working with a responsibility statement is discontinued in v2:
- `POST: /dgm/api/v1/responsibility-statements`
- `GET: /dgm/api/v1/responsibility-statements/{id}`
- `POST: /dgm/api/v1/responsibility-statements/{id}/attachment`
- `GET: /dgm/api/v1/responsibility-statements/{id}/attachment`
- `GET: /dgm/api/v1/responsibility-statements/{id}/status`
- The responsibility-statement endpoints that are a part of [the legacy endpoints](#legacy-endpoints-are-discontinued) are also discontinued in v2.

### Funeral-petitions renamed to petitions
 
The endpoint path segment `funeral-petitions` is renamed to `petitions` in v2.

### Party endpoints renamed to stakeholders

The endpoint path segment `party` is renamed to `stakeholders` in v2.

**Endpoint mapping:**
- `POST /v1/party` → `POST /v2/stakeholders`
- `POST /v1/party/{partyId}/addresses` → `POST /v2/stakeholders/{id}/addresses`
- `GET /v1/party/{partyId}/addresses` → `GET /v2/stakeholders/{id}/addresses`
- `POST /v1/party/{partyId}/contact-details` → `POST /v2/stakeholders/{id}/contact-details`
- `GET /v1/party/{partyId}/contact-details` → `GET /v2/stakeholders/{id}/contact-details`

### Rename funeral-homes endpoint

`dgm/api/v1/funeral-homes/{id}/contact-details` is moved to `dgm/api/v2/funeral-homes/{id}`. 

### Documents endpoints replaced with domain-specific endpoints

The generic `documents` endpoints have been replaced with domain-specific endpoints in v2 for improved API clarity and type safety.

**v1 approach:**
- `POST dgm/api/v1/documents` - Generic upload with enum indicating document type and associated entity(stakeholder)
- `GET dgm/api/v1/documents` - Get all metadata for documents
- `GET dgm/api/v1/documents/{id}` - Download document

**v2 approach:**

Domain-specific endpoints replace the generic documents API:

**Ash scattering permits:**
- `POST dgm/api/v2/stakeholders/{id}/ash-scattering-permits` - Upload ash scattering permit
- `GET dgm/api/v2/stakeholders/{id}/ash-scattering-permits` - List permits for stakeholder. Returns file metadata.
- `GET dgm/api/v2/stakeholders/{id}/ash-scattering-permits/{permitId}` - Get specific permit

**Declaration:**
- `POST dgm/api/v2/stakeholders/{id}/declaration` - Upload declaration
- `GET dgm/api/v2/stakeholders/{id}/declaration` - Get declaration for stakeholder

### Petition flow behavior changes

V2 introduces changes to the behavior of the petition endpoints.

**v1 behavior:**
- `POST /v1/funeral-petitions` - No return value
- `GET /v1/funeral-petitions/{partyId}` - Fetch petition by partyId. Returns a composite response including deceased info, party info, and petition data.

**v2 behavior:**
- `POST /v2/petitions` - Returns `submissionId`
- `GET /v2/petitions/{submissionId}` - Fetch petition by submissionId. Returns only the raw submitted petition data and `signedAt`.
- `GET /v2/funerals/{funeralId}` - Returns the current state of the funeral (deceased, stakeholders, funeral responsible). See [new endpoints for funerals](#new-endpoints-for-funerals).
 
**Key changes:**
- POST now returns a `submissionId` for tracking the specific submission
- GET uses `submissionId` instead of `partyId` as the identifier
- The `no.dgm.v2.funeral.updated` event contains the `submissionId`
 
Please consult the [migration guide](v2-integration-migration-guide) or [petition flow documentation](v2-integration-guides-petition) for details.

### V1 petition GET response is split across two V2 endpoints

In v1, `GET /v1/funeral-petitions/{partyId}` returned a composite response containing deceased info, party info, and the petition data (responsibility statement, grave, rites) in a single call.

In v2, this information is split:

- **Petition data:** `GET /v2/petitions/{submissionId}` returns the raw submitted petition data (`stakeholderId`, `data`, `signedAt`). It no longer includes deceased or party information.
- **Funeral state:** `GET /v2/funerals/{funeralId}` returns the current state of the funeral (`deceased`, `stakeholders`, `funeralResponsible`). It does not include petition details like responsibility statement, grave, or rites. Returns `404 Not Found` if the funeral has no confirmed death date (unconfirmed funeral).

Consumers who relied on the v1 composite response will need to call both endpoints to get the equivalent information.

### Changes to response from funeral lookup endpoint

v2 removes `currentStatement` and `hasResponsible` from the response. In replacement, `funeralResponsibleId` is introduced. `partyId` is renamed to `stakeholderId`.

**v1 behavior:**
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

**v2 behavior:**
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

The response can be used to determine if the stakeholder is funeral responsible or not, or if someone else is.

### Returns 400 when the lookup SSN belongs to a deceased stakeholder

**V1 behavior:**

`POST /dgm/api/v1/funeral-lookup` returns an empty list `[]` when the SSN belongs to a person who is deceased (i.e., any stakeholder record with that SSN has a `DeathDate` set). This is a non-breaking change — callers that already handle an empty list will continue to work.

**V2 behavior:**

`POST /dgm/api/v2-draft/funeral-lookup` returns `400 Bad Request` with a ProblemDetails body when the SSN belongs to a deceased person:

```json
{
    "title": "Person is deceased",
    "detail": "The person is deceased and cannot be responsible for a funeral",
    "status": 400,
    "type": "https://www.rfc-editor.org/rfc/rfc9110#section-15.5.1"
}
```

**Rationale:** A deceased person cannot be a funeral responsible (gravferdsansvarlig). Returning an explicit error in V2 makes the reason for the failed lookup clear to integrators, rather than silently returning an empty list.

**Action for integrators:** Handle `400 Bad Request` on `POST /v2/funeral-lookup`. 

### Removes createIfNoEdm from payload to stakeholder endpoint

**v1 behavior:** 

In v1, you could include the `createIfNoEdm` property in the payload to `POST: /dgm/api/v1/party`. This would create a funeral if it did not already exist.

**v2 behavior:** 

This functionality has been relocated to a dedicated endpoint in order to make this action explicit. It is not intended to be used with every funeral as funerals will be precreated by DGM when DGM receives a Folkeregisteret event that a person is dead.

You can now use this functionality via `POST: dgm/api/v2/funerals`.

### Removes hasDeclaration from payload to stakeholder endpoint

**v1 behavior:** 

In v1, you could include the `hasDeclaration` property in the payload to `POST: /dgm/api/v1/party`.

**v2 behavior:** 

The `hasDeclaration` property is no longer part of the payload. In the future, this will internally be infered when uploading the declaration via the `POST: /dgm/api/v2/stakeholders/{stakeholderId}/declaration` endpoint.

### Returns 400 Bad Request when adding already existing bereaved

**v1 behavior:**

Would just return OK as if the operation was executed.

**v2 behavior:**

Returns `400 Bad Request` when trying to add a stakeholder that already exists.

### Renames deprecatedFrom on rite and grave type responses

`deprecatedFrom` in v1 acted as a `validTo` in v1, so in v2, we've renamed it to `validTo` to better reflect its purpose.

### Stakeholder POST response shape changed

**v1 behavior:**

`POST /v1/party` returned a wrapped response:
```json
{
    "id": "06bfd3ce-2a81-4e7a-be75-d3a992ba0c89"
}
```

**v2 behavior:**

`POST /v2/stakeholders` returns a raw GUID:
```json
"06bfd3ce-2a81-4e7a-be75-d3a992ba0c89"
```

### Contact details response restructured

**v1 behavior:**

`GET /v1/party/{partyId}/contact-details` returned a single flat object:
```json
{
    "phone": "12345678",
    "email": "test@example.com",
    "source": "Other"
}
```

**v2 behavior:**

`GET /v2/stakeholders/{id}/contact-details` returns a list of envelope objects. Each source (KRR, manually added) is returned as a separate entry:
```json
[
    {
        "data": { "phone": "12345678", "email": "test@example.com" },
        "source": "Krr"
    },
    {
        "data": { "phone": "87654321", "email": "other@example.com" },
        "source": "Other"
    }
]
```

The same envelope pattern applies to the POST response.

### Address response restructured and field renamed

**v1 behavior:**

Address endpoints returned flat objects with the field `municipalityNumber`:
```json
{
    "streetName": "Testveien",
    "streetNumber": "1",
    "postalCode": "7030",
    "city": "Trondheim",
    "municipalityNumber": "5001",
    "source": "Other"
}
```

**v2 behavior:**

Address endpoints return envelope objects with the field renamed to `municipality`:
```json
{
    "data": {
        "streetName": "Testveien",
        "streetNumber": "1",
        "postalCode": "7030",
        "city": "Trondheim",
        "municipality": "5001"
    },
    "source": "Other"
}
```

Key changes:
- `municipalityNumber` is renamed to `municipality`
- Address data is nested inside a `data` property
- GET returns a list of envelopes (Folkeregisteret address + manually added address)

### Petition GET response no longer includes deceased and party information

**v1 behavior:**

`GET /v1/funeral-petitions/{partyId}` returned a composite response including deceased info, party info, and petition data:
```json
{
    "partyId": "...",
    "deceased": { "ssn": "...", "firstName": "...", ... },
    "party": { "id": "...", "ssn": "...", "firstName": "...", ... },
    "data": { "responsibilityStatement": { ... }, "grave": { ... }, "rites": [ ... ] }
}
```

**v2 behavior:**

`GET /v2/petitions/{submissionId}` returns only the raw submitted petition data:
```json
{
    "stakeholderId": "...",
    "data": { "responsibilityStatement": { ... }, "grave": { ... }, "rites": [ ... ] },
    "signedAt": "2026-01-09T14:30:00+02:00"
}
```

Deceased and party information is no longer part of this response. Use `GET /v2/funerals/{funeralId}` for funeral state information. See [V1 petition GET response is split](#v1-petition-get-response-is-split-across-two-v2-endpoints).

### Petition POST status code changed

**v1 behavior:**

`POST /v1/funeral-petitions` returned `202 Accepted` with no response body.

**v2 behavior:**

`POST /v2/petitions` returns `200 OK` with the `submissionId` as the response body.

### Folkeregisteret relations has presedence over parties added manually

More info coming soon

### responsibilityStatementId removed from funeral updated event

**v1 behavior:**

The `responsibilityStatementId` was included in the funeral updated event.

**v2 behavior:**

The `submissionId` is added to v2 of the funeral updated event.

### locationIds renamed on funeral updated event

`locationIds` is now named `graveyardAuthorities`

### partyId renamed on funeral updated event

`partyId` is now named `stakeholderId`

### Rite timestamp changes from datetime to datetimeoffset

In v1, this was a DateTime. From v2, this is now a DateTimeOffset.

**Example**

V1: `"2026-01-09T14:30:00"`   
V2: `"2026-01-09T14:30:00+02:00"`

### dgm-actor-id replaces other identifier headers

In version 2, you can no longer use the following headers:
- `x-synchronization-id`
- `x-organization-id`
- `x-location-id`

These will now be continued as `dgm-actor-id`.

In version 1, `dgm-actor-id` will be usable and will take precedence over the others.

## Overview of continuation of endpoints from v1 to v2

This section aims to provide an overview of what endpoints are continued or are changed from v1 to v2.

### Police feed

| V1 Endpoint | V2 Endpoint | Notes |
| - | - | - |
| `GET: /dgm/api/v1-draft/police-feed` | `GET: /dgm/api/v2-draft/police-feed` | Subject to change until approved by the police |

### Definitions

| V1 Endpoint | V2 Endpoint | Notes |
| - | - | - |
| `GET: /dgm/api/v1/definitions/grave-types` | `GET: /dgm/api/v2/definitions/grave-types` | [Rename property](#renames-deprecatedfrom-on-rite-and-grave-type-responses) |
| `GET: /dgm/api/v1/definitions/rite-types` | `GET: /dgm/api/v2/definitions/rite-types` | [Rename property](#renames-deprecatedfrom-on-rite-and-grave-type-responses) |

### Documents

| V1 Endpoint | V2 Endpoint | Notes |
| - | - | - |
| `POST: /dgm/api/v1/documents` | N/A | Discontinued ([Replaced by domain-specific endpoints](#documents-endpoints-replaced-with-domain-specific-endpoints)) |
| `GET: /dgm/api/v1/documents` | N/A | Discontinued ([Replaced by domain-specific endpoints](#documents-endpoints-replaced-with-domain-specific-endpoints)) |
| `GET: /dgm/api/v1/documents/{id}` | N/A | Discontinued ([Replaced by domain-specific endpoints](#documents-endpoints-replaced-with-domain-specific-endpoints)) |

### Funeral homes

| V1 Endpoint | V2 Endpoint | Notes |
| - | - | - |
| `GET: /dgm/api/v1/funeral-homes` | `GET: /dgm/api/v2/funeral-homes` | Response now includes `phone` field |
| `GET: /dgm/api/v1/funeral-homes/{id}/contact-details` | `GET: /dgm/api/v2/funeral-homes/{id}` | [Rename endpoint](#rename-funeral-homes-endpoint) |

### Funeral lookup

| V1 Endpoint | V2 Endpoint | Notes |
| - | - | - |
| `POST: /dgm/api/v1/funeral-lookup` | `POST: /dgm/api/v2/funeral-lookup` | [Changes to response](#changes-to-response-from-funeral-lookup-endpoint), [deceased stakeholder validation](#returns-400-when-the-lookup-ssn-belongs-to-a-deceased-stakeholder) |

### Funerals

| V1 Endpoint | V2 Endpoint | Notes |
| - | - | - |
| `GET: /dgm/api/v1/funeral-petitions/{partyId}` (funeral state part) | `GET: /dgm/api/v2/funerals/{funeralId}` | [V1 response split](#v1-petition-get-response-is-split-across-two-v2-endpoints) |

### Petitions (formerly funeral-petitions)

| V1 Endpoint | V2 Endpoint | Notes |
| - | - | - |
| `POST: /dgm/api/v1/funeral-petitions` | `POST: /dgm/api/v2/petitions` | [Behavioral changes](#petition-flow-behavior-changes), [status code changed](#petition-post-status-code-changed) |
| `GET: /dgm/api/v1/funeral-petitions/{partyId}` | `GET: /dgm/api/v2/petitions/{submissionId}` | [Behavioral changes](#petition-flow-behavior-changes), [response restructured](#petition-get-response-no-longer-includes-deceased-and-party-information) |

### Stakeholders (formerly party)

| V1 Endpoint | V2 Endpoint | Notes |
| - | - | - |
| `POST: /dgm/api/v1/party` | `POST: /dgm/api/v2/stakeholders` | [Renamed](#party-endpoints-renamed-to-stakeholders), [response shape changed](#stakeholder-post-response-shape-changed) |
| `POST: /dgm/api/v1/party/{partyId}/addresses` | `POST: /dgm/api/v2/stakeholders/{id}/addresses` | [Renamed](#party-endpoints-renamed-to-stakeholders), [response restructured](#address-response-restructured-and-field-renamed) |
| `GET: /dgm/api/v1/party/{partyId}/addresses` | `GET: /dgm/api/v2/stakeholders/{id}/addresses` | [Renamed](#party-endpoints-renamed-to-stakeholders), [response restructured](#address-response-restructured-and-field-renamed) |
| `POST: /dgm/api/v1/party/{partyId}/contact-details` | `POST: /dgm/api/v2/stakeholders/{id}/contact-details` | [Renamed](#party-endpoints-renamed-to-stakeholders), [response restructured](#contact-details-response-restructured) |
| `GET: /dgm/api/v1/party/{partyId}/contact-details` | `GET: /dgm/api/v2/stakeholders/{id}/contact-details` | [Renamed](#party-endpoints-renamed-to-stakeholders), [response restructured](#contact-details-response-restructured) |

### Responsibility statements

| V1 Endpoint | V2 Endpoint | Notes |
| - | - | - |
| `POST: /dgm/api/v1/responsibility-statements` | N/A | [Discontinued](#responsibility-statement-endpoints-are-discontinued) |
| `GET: /dgm/api/v1/responsibility-statements/{id}` | N/A | [Discontinued](#responsibility-statement-endpoints-are-discontinued) |
| `POST: /dgm/api/v1/responsibility-statements/{id}/attachment` | N/A | [Discontinued](#responsibility-statement-endpoints-are-discontinued) |
| `GET: /dgm/api/v1/responsibility-statements/{id}/attachment` | N/A | [Discontinued](#responsibility-statement-endpoints-are-discontinued) |
| `GET: /dgm/api/v1/responsibility-statements/{id}/status` | N/A | [Discontinued](#responsibility-statement-endpoints-are-discontinued) |

### Test utilities

| V1 Endpoint | V2 Endpoint | Notes |
| - | - | - |
| `GET: /dgm/api/v1/test-utility/funerals` | `GET: /dgm/api/v2/test-utility/funerals` | Response model changed: `parties`→`stakeholders`, `currentResponsibilityStatement`→`state`, relation property names updated |
| `GET: /dgm/api/v1/test-utility/{id}/trigger/funeral-updated` | `GET: /dgm/api/v2/test-utility/{id}/trigger/funeral-updated` | Now requires a signed submission to exist |

## Deprecations

All v1 endpoints will be deprecated as the stable release of v2 becomes available. We encourage all our integrators to migrate to v2 as soon as possible. More information about this will be announced via the [newsletter](general-newsletter).

## New features

### New endpoints for funeral-petitions

- `POST: /dgm/api/v2/petitions/{submissionId}/confirm`: Used to confirm that a petition has been read. This is expected to be used when your system can confirm that the petition has been received.
- `GET: /dgm/api/v2/petitions/{submissionId}/status`: Returns read status for recipients of the petition. 

### New endpoints for funerals

- `POST: /dgm/api/v2/funerals`: Creates a funeral if it does not exist in DGM yet. Takes a `deceasedSsn` in the request body. Please refer to the [guide on funeral creation](v2-integration-guides-createfuneral) for important details on this.
- `GET: /dgm/api/v2/funerals/{funeralId}`: Returns the current state that DGM holds on the funeral. The response contains:
  - `id` - Funeral ID
  - `deceased` - Name, address, date of death (`deathDate`), and place of death municipality (`placeOfDeathMunicipality`) of the deceased. `deathDate` and `placeOfDeathMunicipality` are nullable.
  - `stakeholders` - List of stakeholders with ID, SSN, phone, and email
  - `funeralResponsible` - The funeral responsible (nullable), same shape as a stakeholder
  
  Note: This endpoint does not return petition details such as responsibility statement, grave, or rites. Use `GET /v2/petitions/{submissionId}` for that.

  Note: Returns `404 Not Found` if the funeral has no confirmed death date in Folkeregisteret (unconfirmed funeral). The funeral becomes accessible once the death is confirmed.

## General information

### v1 and v2 flows are mutually exclusive

Version 1 and version 2 are a different set of tracks. The data we keep for v1 is not compatible with v2, and the other way around. Thus, when a funeral first receives data via v1 or v2 endpoints, the version will be locked to that version for the remaining period of that funeral. 

This means that system providers for graveyard authorities and crematoriums must be able to handle both version 1 and version 2 while both versions exists. 

System providers for funeral homes will be able to use version 1 until they are ready with version 2.*

*Because a graveyard authority or crematorium won't have knowledge about what version any given funeral home system supports, we've decided that we will [introduce a constraint](#contraint-for-graveyard-authorities-and-crematoriums-during-transition).

> ⚠️ **For detailed information about transition constraints, see the dedicated [Transition Constraints](v2-integration-transition-constraints) page.**

### Contraint for graveyard authorities and crematoriums during transition

In extension to [v1 and v2 being mutually exclusive](#v1-and-v2-flows-are-mutually-exclusive), we've introduced another constraint to reduce data integrity problems during the transition to v2.

During the transition phase from v1 to v2, graveyard authorities and crematoriums won't be allowed to POST a petition to DGM when the following conditions apply:
- The petition specifies a funeral home
- It is the initial POST operation on that funeral

The reasons for this is that graveyard authorities and crematoriums won't know if a funeral home has a system that is compatible with version 1 or 2. And to avoid a situation where the data is not receivable by a funeral home, we've decided to disallow this situation entirely. In the transition phase, graveyard authorities and crematoriums should not use DGM when the conditions above applies.

We expect this to apply to only a small number of funerals as we've seen a tendency of data flowing from a funeral home first most of the times.

> ⚠️ **See the [Transition Constraints](v2-integration-transition-constraints) page.**

### Versioning information

Moving from version 1 to version 2, the funeral updated event is also lifted in version. 

`no.dgm.v1.funeral.updated` is succeeded by `no.dgm.v2.funeral.updated`.

Refer to [this section](#responsibilitystatementid-removed-from-funeral-updated-event) for information about the changes.