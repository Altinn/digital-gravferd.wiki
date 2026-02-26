# DGM API — Version 2

> **IMPORTANT**: This page is still under development. Changes may be done.

> **IMPORTANT**: V2 is available in the test environment (TT02). It is not yet released to production.

Version 2 of the DGM API replaces the V1 pattern of posting a `responsibility statement` + `v-0916 PDF` with a unified `petition` that carries all funeral data as structured JSON. A petition contains three parts: `responsibility statement`, `grave`, and `rites`.

V2 also introduces read confirmations, a submission-based audit trail, and several endpoint renames and restructurings to improve consistency.

## Key resources

| Resource | Description |
| - | - |
| [Getting Started](v2-integration-getting-started) | Introduction to DGM and how to begin integrating |
| [Guides Overview](v2-integration-guides-overview) | How a typical funeral flows through DGM, end to end |
| [Guide: Petition](v2-integration-guides-petition) | The core petition flow — building, submitting, signing, fetching, confirming |
| [Migration Guide](v2-integration-migration-guide) | Step-by-step guide for moving from V1 to V2 |
| [Transition Constraints](v2-integration-transition-constraints) | ⚠️ Critical rules about V1/V2 mutual exclusivity and actor-specific constraints |
| [Change Set](v2-integration-change-set) | Complete list of breaking changes and new features in V2 |
| [Authentication](v2-integration-authentication) | Maskinporten JWT and `dgm-actor-id` |
| [Authorization](v2-integration-authorization) | Access rules for funeral homes, graveyard authorities, and crematoriums |
| [Events](v2-integration-events) | Integration events and Altinn Events subscriptions |
| [Glossary](v2-integration-glossary) | Definitions of key terms and identifiers |
| [API Reference](v2-integration-api-reference) | Swagger / Scalar UI for the test environment |
| [FAQ](v2-integration-faq) | Frequently asked questions |