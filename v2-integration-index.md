# DGM API - Version 2 (Work in progress)

> **IMPORTANT**: This page is still under development. Changes may be done.

> **IMPORTANT**: v2 is available as preview, and is not stable yet. The release date of the stable v2 version will be announced early in 2026.

## What's New in v2

- In V1, the main integration pattern revolved around posting a `responsibility statement` and attach a `v-0916 PDF` to it to convey the full funeral intent. This pattern is removed in v2.
- The new main integration pattern removes the need for the `v-0916 PDF`. It incorporates the data that was previously passed in the PDF as structured data, alongside the `responsibility statement`. The home of this data is inside a `petition`. In v2, `petition` contains 3 data parts; `responsibility statement`, `grave`, `rites`. For more details on the petition pattern, please refer to [the petition pattern page](v2-integration-pattern-petition)

Please refer to the [migration guide](v2-integration-migration-guide) for a detailed guide to move from v1 to v2.

## Getting Started from Scratch

This section is intended for those who haven't established an integration with DGM yet, but want to setup an integration. 

More info coming soon.