# Migration from V1

> **IMPORTANT**: This page is still under development. Changes may be done.

> **IMPORTANT**: v2 is available as draft, and is not stable yet. The release date of the stable v2 version will be announced early in 2026. 

## Overview 

The guide is intended for those who use the DGM API at v1.

This document serves as a guide for migrating from v1 to v2 of the DGM API. It aims to highlight breaking changes, what's new and migration steps to get ready with v2.

We aim to have v2 available early in 2026. The exact time will be announced and updated in the docs when known.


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

From v1 the core flow was:
1. Posting a `responsibility statement` to the `POST /dgm/api/v1/responsibility-statements` endpoint, and 
2. with the ID that is returned, you uploaded the `v-0916 PDF` to `POST /dgm/api/v1/responsibility-statements/{id}/attachment`. 
3. Then the subject of the `responsibility statement` would log into Altinn to find an entry in their inbox. This they would open and sign. After signing, they would become funeral responsible, and 
4. we would emit a `no.dgm.v1.funeral.updated` integration event. 
5. On event receival on your end, you would fetch the `responsibility-statement` via `GET /dgm/api/v1/responsibility-statements/{id}` and 
6. download the `v-0916 PDF` at `GET /dgm/api/v1/responsibility-statements/{id}/attachment`. 

This flow is removed in v2 in place of [the petition flow.](v2-integration-pattern-petition)

`petition` isn't completely new for v2. V1 introduced petitions, but they were never made able in production. Therefore, if you've already integrated with the petitions flow in v1, not much changes to v2. 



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