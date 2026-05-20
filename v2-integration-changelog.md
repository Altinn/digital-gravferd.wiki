# V2 Integration Documentation Changelog

Log of changes to the V2 integration documentation.

---

## 2026-05-20

- **Invalid SSN handling:** Fixed a bug ([#121](https://github.com/Altinn/digital-gravferd/issues/121)) where endpoints returned `500 Internal Server Error` when the supplied SSN was not a valid Norwegian fødselsnummer. Affected endpoints (`POST /dgm/api/v2/stakeholders`, `POST /dgm/api/v2/funerals`) now return `400 Bad Request` with a problem details body. Updated `v2-integration-guides-addstakeholder.md`, `v2-integration-guides-createfuneral.md`, and `v2-llms-full.txt` (error response blocks).

## 2026-03-26

- **Funeral Lookup - deceased stakeholder validation:** Added documentation for the new `400 Bad Request` response on `POST /funeral-lookup` when the SSN belongs to a deceased person. Updated `v2-integration-change-set.md` (new breaking-changes section) and `v2-llms-full.txt` (error response block).
