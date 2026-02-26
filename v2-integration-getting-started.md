# Getting Started

> **IMPORTANT**: This page is still under development. Changes may be done.

This page provides a high-level introduction to DGM and how to begin integrating with the V2 API. It is intended as a starting point — each section links to detailed guides for the full picture.

## What is DGM?

Digital Gravferdsmelding (DGM) is a centralized system for exchanging funeral data between funeral homes, graveyard authorities, crematoriums, and the bereaved in Norway. It acts as a hub that keeps all parties in sync throughout the funeral process — from the moment a person dies until the coffin or urn is buried, or the ashes scattered.

Before DGM, the primary mechanism for communicating funeral intent was the v-0916 paper form. DGM replaces this with a structured, API-driven flow.

## How it works

The following is a simplified overview of how a funeral flows through DGM. For the full picture, see the [Guides Overview](v2-integration-guides-overview).

### 1. A funeral is created

When a person dies in Norway, a doctor issues an electronic death certificate. Folkeregisteret is updated, and DGM is notified. DGM creates a `funeral` internally, containing information about the deceased and their relatives from Folkeregisteret.

> In some cases, the death certificate takes time to be issued. DGM supports [creating a funeral manually](v2-integration-guides-createfuneral) for these situations.

### 2. A stakeholder engages a funeral home

The bereaved relatives are called `stakeholders` in DGM. A stakeholder typically contacts a funeral home to help arrange the funeral. With DGM, this can happen in two ways:

1. The stakeholder reaches out directly to the funeral home
2. The stakeholder submits the Altinn responsibility form, and the funeral home receives this via an event from Altinn Events.

The funeral home system looks up the funeral in DGM using the stakeholder's SSN, which returns a `stakeholderId` — the key identifier for all subsequent operations.

### 3. A petition is submitted

The funeral home prepares a `petition` on behalf of the stakeholder. A petition contains three parts:
- **Responsibility statement** — who is responsible, which funeral home, cremation or coffin burial
- **Grave** — which graveyard, new or existing grave
- **Rites** — what ceremonies, when, and where

The petition is submitted to DGM via `POST /dgm/api/v2/petitions`. DGM returns a `submissionId` to track the submission.

### 4. The stakeholder signs

The stakeholder receives an SMS notification and signs the petition in their Altinn inbox. The petition has no effect on the funeral until it is signed.

### 5. An event is emitted

After signing, DGM applies the petition to the funeral and publishes a `no.dgm.v2.funeral.updated` event via Altinn Events. The event includes the `submissionId` and actor identifiers so that subscribing systems can determine if the event is relevant for their customers.

### 6. Systems fetch, confirm, and react

Subscribing systems (funeral homes, graveyard authorities, crematoriums) receive the event, fetch the petition data using the `submissionId`, and confirm receipt. This read confirmation is an important part of DGM's integrity model — it ensures that no party is left out of the loop.

If changes are needed (e.g., switching from cremation to coffin burial), any party can submit an updated petition, triggering a new signing cycle. DGM uses a merge strategy, so you only need to include the data parts that changed, even though we recommend submitting the entire petition to avoid any unexpected behavior.

```mermaid
graph TB
    DGM[("DGM")]
    
    FH["Funeral Home"]
    Crem["Crematorium"]
    GA["Graveyard Authority"]
    Stakeholders["Stakeholders"]
    
    FH <--> DGM
    Crem <--> DGM
    GA <--> DGM
    Stakeholders <--> DGM
```

## Key concepts

| Concept | Description |
| - | - |
| **Funeral** | A record in DGM representing the funeral process for a deceased person |
| **Stakeholder** | A bereaved person's relationship to a specific funeral (same person = different stakeholder per funeral) |
| **Petition** | A structured request containing responsibility statement, grave, and rites — replaces the v-0916 form |
| **Submission** | What enters DGM's ingestion pipeline when a petition is posted or the Altinn form is submitted |
| **Event** | A `no.dgm.v2.funeral.updated` notification published via Altinn Events when a funeral changes |
| **Read confirmation** | An explicit acknowledgment from a system that it has received and processed a submission |

For a complete list of terms, see the [Glossary](v2-integration-glossary).

## Prerequisites

Before you can integrate with the DGM API, you need:

1. **Maskinporten access** — your organization must be enrolled with Maskinporten. See [Digdir's guide](https://samarbeid.digdir.no/maskinporten/konsument/119).
2. **DGM scope** — request access to the appropriate scope (`dgm:funeralhome` or `dgm:graveyardauthority`) by contacting dgm@statsforvalteren.no.
3. **DGM Actor ID** — understand which identifier your system should use in the `dgm-actor-id` header. See [Authentication](v2-integration-authentication#what-is-a-dgm-actor-id).
4. **⚠️ Understand transition constraints** — if integrating during the v1/v2 transition period, read the [Transition Constraints](v2-integration-transition-constraints) page to understand version locking and actor-specific requirements.

## Quick start

1. **Authenticate** — set up Maskinporten and obtain a JWT. Configure the `dgm-actor-id` header. → [Authentication](v2-integration-authentication)
2. **Subscribe to events** — set up an Altinn Events subscription for the relevant DGM resource. → [Events](v2-integration-events)
3. **Explore the API** — browse the endpoints in the [Swagger / Scalar UI](https://sfvt.apps.tt02.altinn.no/dgm/openapi/scalar-ui/) (test environment).
4. **Read the guides** — understand the full funeral flow and the petition pattern. → [Guides Overview](v2-integration-guides-overview), [Guide: Petition](v2-integration-guides-petition)
5. **Migrating from V1?** — follow the step-by-step migration guide. → [Migration Guide](v2-integration-migration-guide)

## API design

The DGM API uses path-based versioning: `/dgm/api/{version}/{topic}`. For example:
- `POST /dgm/api/v2/petitions`
- `GET /dgm/api/v2/funerals/{funeralId}`
- `POST /dgm/api/v2/funeral-lookup`

All requests require a Maskinporten JWT in the `Authorization` header and a `dgm-actor-id` header identifying the actor you operate on behalf of.

## Further reading

| Resource | Description |
| - | - |
| [Guides Overview](v2-integration-guides-overview) | End-to-end funeral flow with sequence diagrams |
| [Guide: Petition](v2-integration-guides-petition) | Building, submitting, signing, fetching, and confirming petitions |
| [Guide: Add Stakeholder](v2-integration-guides-addstakeholder) | Manually adding a stakeholder (e.g., cohabitant) |
| [Guide: Create Funeral](v2-integration-guides-createfuneral) | Creating a funeral before the electronic death certificate |
| [Guide: Contact Details](v2-integration-guides-contactdetails) | Updating stakeholder contact information and addresses |
| [Guide: Ash Scattering Permit](v2-integration-guides-ashscatteringpermit) | Uploading and consuming ash scattering permits |
| [Guide: Declaration](v2-integration-guides-declaration) | Uploading and consuming declarations |
| [Change Set](v2-integration-change-set) | All breaking changes and new features in V2 |
| [Migration Guide](v2-integration-migration-guide) | Step-by-step V1 → V2 migration |
| [Authentication](v2-integration-authentication) | Maskinporten JWT and `dgm-actor-id` |
| [Authorization](v2-integration-authorization) | Access rules per actor type |
| [Glossary](v2-integration-glossary) | Definitions of key terms and identifiers |
| [API Reference](v2-integration-api-reference) | Swagger / Scalar UI |
| [FAQ](v2-integration-faq) | Frequently asked questions |
