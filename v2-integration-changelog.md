# V2 Integration Documentation Changelog

Log of changes to the V2 integration documentation.

---

## 2026-05-20

- **Add Stakeholder - invalid SSN:** Fixed a bug ([#121](https://github.com/Altinn/digital-gravferd/issues/121)) where `POST /dgm/api/v2/stakeholders` returned `500 Internal Server Error` when the supplied `ssn` was not a valid Norwegian fødselsnummer. The endpoint now returns `400 Bad Request` with a problem details body. Updated `v2-integration-guides-addstakeholder.md` and `v2-llms-full.txt` (error response block).

## 2026-03-26

- **Funeral Lookup - deceased stakeholder validation:** Added documentation for the new `400 Bad Request` response on `POST /funeral-lookup` when the SSN belongs to a deceased person. Updated `v2-integration-change-set.md` (new breaking-changes section) and `v2-llms-full.txt` (error response block).
