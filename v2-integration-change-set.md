# Change set for v2

> **IMPORTANT**: This page is still under development. Changes may be done.

> **IMPORTANT**: v2 is available as draft, and is not stable yet. The release date of the stable v2 version will be announced early in 2026. 

This document serves as an overview of the changes from version 1 to version 2. For migration steps, please refer to [the migration guide](v2-integration-migration-guide).

## Breaking Changes

### Legacy endpoints are discontinued

All endpoints prefixed with either `/dgm/api/funeral-home/` or `/dgm/api/graveyard-authority/` are removed. V1 already have established replacements for these, and most of those are continued directly in v2. Please refer to the table beneath to see how the legacy endpoints map to v1. This might be useful when migrating from v1 to v2. Endpoints from v1 that are discontinued or changed from v1 to v2 are highlighted in other sections under [Breaking Changes](#breaking-changes) and also briefly in [here](#overview-of-continuation-of-endpoints-from-v1-to-v2). 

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

### Petition flow behavior changes

V2 introduces some changes to the behavior of the petition endpoints. 

Previously, `POST: /dgm/api/v1/funeral-petitions` would not return anything. On receiving the `no.dgm.v1.funeral.updated` event, the `partyId` on the event would be used to fetch the state of the petition via `GET: /dgm/api/v1/funeral-petitions/{partyId}`.

We've changed the behavior of this to enhance auditability, transparency, and data integrity. 

The new behavior will return a `submissionId` from `POST: /dgm/api/v1/funeral-petitions`. When the signing process of the petition is completed, the `no.dgm.v2.funeral.updated` event will be emitted. This event will contain the `submissionId` for the signed petition. The `submissionId` can in turn be used to fetch the submission via `GET: /dgm/api/v1/funeral-petitions/{submissionId}`.

This means that the URL structure for `GET: /dgm/api/v1/funeral-petitions/{partyId}` is repurposed to `GET: /dgm/api/v1/funeral-petitions/{submissionId}`. This is a breaking change, because we have seen some adoptation of `GET: /dgm/api/v1/funeral-petitions/{partyId}` in production. `GET: /dgm/api/v1/funeral-petitions/{partyId}` is moved to a new URL in v2. The docs will be updated with the URL when it is ready.

This change enables us to build endpoints for read confirmation and statuses. Read more about the planned new endpoints that benefit from this change [here](#new-endpoints-for-funeral-petitions).

Please consult the [migration guide](v2-integration-migration-guide) to migrate from v1, or the [page on the funeral petition flow](v2-integration-pattern-petition) for more details on how it works.

### Removes `currentStatement` from funeral lookup response

Previously, the funeral lookup endpoint(`POST: /dgm/api/v1/funeral-lookup`) would return a property with information about the current responsibility statement on a funeral. 

This property has been removed in `POST: /dgm/api/v2/funeral-lookup`.

We're considering reintroducing this functionality as a separate thing that is aligned with how v2 works. More info on this will come at a later time.

### Removes `createIfNoEdm` from payload to party endpoint

More info coming soon

### Removes `hasDeclaration` from payload to party endpoint

More info coming soon

### Returns `400 Bad Request` when adding already existing bereaved

More info coming soon

### Renames `deprecatedFrom` on rite and grave type responses

More info coming soon

### Folkeregisteret relations has presedence over parties added manually

More info coming soon

### `responsibilityStatementId` removed from funeral updated event

More info coming soon

### Rite `timestamp` changes from datetime to datetimeoffset

In v1, this was a DateTime. From v2, this is now a DateTimeOffset.

**Example**

V1: `"2026-01-09T14:30:00"`   
V2: `"2026-01-09T14:30:00+02:00"`

### `dgm-actor-id` replaces other identifier headers

In version 2, you can no longer use the following headers:
- `x-synchronization-id`
- `x-organization-id`
- `x-location-id`

These will now be continued as `dgm-actor-id`.

In version 1, `dgm-actor-id` will be usable and will take precedence over the others.

## New features

### New endpoints for funeral-petitions

More information coming soon

## Overview of continuation of endpoints from v1 to v2

This section aims to provide an overview of what endpoints are continued or are changed from v1 to v2.

| V1 Endpoint | V2 Endpoint | Notes |
| - | - | - |
| `GET: /dgm/api/v1-preview/police-feed` | `GET: /dgm/api/v2-draft/police-feed` | Draft until approved by the police |
| `GET: /dgm/api/v1/definitions/grave-types` | `GET: /dgm/api/v2/definitions/grave-types` | More info coming |
| `GET: /dgm/api/v1/definitions/rite-types` | `GET: /dgm/api/v2/definitions/rite-types` | More info coming |
| `POST: /dgm/api/v1/documents` | `POST: /dgm/api/v2/documents` | No changes |
| `GET: /dgm/api/v1/documents` | `GET: /dgm/api/v2/documents` | No changes |
| `GET: /dgm/api/v1/documents/{id}` | `GET: /dgm/api/v2/documents/{id}` | No changes |
| `GET: /dgm/api/v1/funeral-homes` | `GET: /dgm/api/v2/funeral-homes` | No changes |
| `GET: /dgm/api/v1/funeral-homes/{id}/contact-details` | `GET: /dgm/api/v2/funeral-homes/{id}/contact-details` | No changes |
| `POST: /dgm/api/v1/funeral-lookup` | `POST: /dgm/api/v2/funeral-lookup` | More info coming |
| `GET: /dgm/api/v1/funeral-petitions/{partyId}` |  | More info coming |
| `POST: /dgm/api/v1/funeral-petitions` |  | More info coming |
| `POST: /dgm/api/v1/party` | `POST: /dgm/api/v2/party` | More info coming |
| `POST: /dgm/api/v1/party/{partyId}/addresses` | `POST: /dgm/api/v2/party/{partyId}/addresses` |  |
| `GET: /dgm/api/v1/party/{partyId}/addresses` | `GET: /dgm/api/v2/party/{id}/addresses` |  |
| `POST: /dgm/api/v1/party/{partyId}/addresses` | `POST: /dgm/api/v2/party/{id}/contact-details` |  |
| `GET: /dgm/api/v1/party/{partyId}/addresses` | `GET: /dgm/api/v2/party/{id}/contact-details` |  |
| `POST: /dgm/api/v1/responsibility-statements` | N/A | Discontinued |
| `GET: /dgm/api/v1/responsibility-statements/{id}` | N/A | Discontinued |
| `POST: /dgm/api/v1/responsibility-statements/{id}/attachment` | N/A | Discontinued |
| `GET: /dgm/api/v1/responsibility-statements/{id}/attachment` | N/A | Discontinued |
| `GET: /dgm/api/v1/responsibility-statements/{id}/status` | N/A | Discontinued |
| `GET: /dgm/api/v1/test-utility/funerals` | `GET: /dgm/api/v2/test-utility/funerals` | No changes |
| `GET: /dgm/api/v1/test-utility/{id}/trigger/funeral-updated` | `GET: /dgm/api/v2/test-utility/{id}/trigger/funeral-updated` | No changes |

## Deprecations

All v1 endpoints will be deprecated as the stable release of v2 becomes available. We encourage all our integrators to migrate to v2 as soon as possible. More information about this will be announced via the [newsletter](general-newsletter).

## General information

### v1 and v2 flows are mutually exclusive

Version 1 and version 2 are a different set of tracks. The data we keep for v1 is not compatible with v2, and the other way around. Thus, when a funeral first receives data via v1 or v2 endpoints, the version will be locked to that version for the remaining period of that funeral. 


This means that system providers for graveyard authorities and crematoriums must be able to handle both version 1 and version 2 while both versions exists. 

System providers for funeral homes will be able to use version 1 until they are ready with version 2.*

*Because a graveyard authority or crematorium won't have knowledge about what version any given funeral home system supports, we've decided that we will [introduce a constraint](#contraint-for-graveyard-authorities-and-crematoriums-during-transition).

### Contraint for graveyard authorities and crematoriums during transition

In extension to [v1 and v2 being mutually exclusive](#v1-and-v2-flows-are-mutually-exclusive), we've introduced another constraint to reduce data integrity problems during the transition to v2.

During the transition phase from v1 to v2, graveyard authorities and crematoriums won't be allowed to POST a petition to DGM when the following conditions apply:
- The petition specifies a funeral home
- It is the initial POST operation on that funeral

The reasons for this is that graveyard authorities and crematoriums won't know if a funeral home has a system that is compatible with version 1 or 2. And to avoid a situation where the data is not receivable by a funeral home, we've decided to block this situation entirely. In the transition phase, graveyard authorities and crematoriums should not use DGM when the conditions above applies.

We expect this to apply to only a small number of funerals as we've seen a tendency of data flowing from a funeral home first most of the times.

### Versioning information

More info coming soon.
<!-- TODO: Include information about how the events are versioned, and about `no.dgm.v1.funeral.updated` being succeeded by `no.dgm.v2.funeral.updated`. -->