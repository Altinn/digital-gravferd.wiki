# V2 Integration Documentation Changelog

Log of changes to the V2 integration documentation.

---

## SCHEDULED FOR 2026-06-24

- **BREAKING: ash scattering terminology unified (issue #1038):** Two V2 contract changes that require consumer updates. 

    1. The `cremation.ashHandling` enum value `SpreadAshes` is renamed to `AshScattering`.

    2.  The `cremation` field `hasAshSpreadingPermit` is renamed to `hasAshScatteringPermit`. 
    
    V1 is unaffected: `SpreadAshes` and `hasAshSpreadingPermit` remain the correct V1 wire values.

## 2026-06-15

- **existingGrave: three fields now optional (issue #979, PR #732):** `graveReference`, `lastBuriedPersonName`, and `lastBurialYear` on the `existingGrave` block of `POST /dgm/api/v2-draft/petitions` are now optional (nullable). Only `graveResponsibleSsn` and `graveyardId` remain required. Conditional format validation still applies when the field is present. This is non-breaking for senders; GET consumers (GFB, GPM, KREM) must now handle these three fields as potentially null. Senders should omit fields they do not know rather than sending guessed or placeholder values. An explicit "vet ikke" mechanism and stricter validation rules are planned for v2.1+. Updated `v2-integration-guides-petition.md` and `v2-llms-full.txt`.

## 2026-06-10

- **Grave consent auto-trigger removed:** DGM V2 no longer automatically starts a grave-consent flow when a petition's `graveResponsibleSsn` differs from the funeral responsible and the deceased. Grave information continues to reach the graveyard authority via the standard `no.dgm.v2.funeral.updated` event. An explicit consent-initiation API for graveyard authorities is planned for v2.1. Updated `v2-integration-guides-overview.md`, `v2-integration-guides-petition.md`, and `v2-llms-full.txt`.

## 2026-06-09

- **New fields on funeral-state endpoint:** `GET /dgm/api/v2/funerals/{funeralId}` now returns two additional fields on the `deceased` object: `deathDate` (nullable date, `YYYY-MM-DD`) and `placeOfDeathMunicipality` (nullable string, municipality number). Both fields are always present in the JSON response; `null` when the value is not available. Updated `v2-llms-full.txt` and `v2-integration-change-set.md`.
- **Unconfirmed funerals now return 404:** `GET /dgm/api/v2/funerals/{funeralId}` now returns `404 Not Found` when the funeral exists internally but has no confirmed death date from Folkeregisteret. Previously the endpoint returned a partial funeral object. Updated `v2-llms-full.txt` and `v2-integration-change-set.md`.

## 2026-05-20

- **Invalid SSN handling:** Fixed a bug ([#121](https://github.com/Altinn/digital-gravferd/issues/121)) where endpoints returned `500 Internal Server Error` when the supplied SSN was not a valid Norwegian fødselsnummer. Affected endpoints (`POST /dgm/api/v2/stakeholders`, `POST /dgm/api/v2/funerals`) now return `400 Bad Request` with a problem details body. Updated `v2-integration-guides-addstakeholder.md`, `v2-integration-guides-createfuneral.md`, and `v2-llms-full.txt` (error response blocks).

## 2026-03-26

- **Funeral Lookup - deceased stakeholder validation:** Added documentation for the new `400 Bad Request` response on `POST /funeral-lookup` when the SSN belongs to a deceased person. Updated `v2-integration-change-set.md` (new breaking-changes section) and `v2-llms-full.txt` (error response block).
