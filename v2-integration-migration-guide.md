# Migration from V1

> **IMPORTANT**: This page is still under development. Changes may be done.

> **IMPORTANT**: v2 is available as draft, and is not stable yet. The release date of the stable v2 version will be announced early in 2026. 

## Overview 

This document serves as a guide for migrating from v1 to v2 of the DGM API. 

The full change set is [available here](v2-integration-change-set.md#change-set-for-v2).

We aim to have v2 available early in 2026. The exact time will be announced and updated in the docs when known.


## Steps

More info will come.

<!-- TOOO: V1 and V2 are mutually exclusive. -->

<!-- ### WIP 


From v1 the core flow was:
1. Posting a `responsibility statement` to the `POST /dgm/api/v1/responsibility-statements` endpoint, and 
2. with the ID that is returned, you uploaded the `v-0916 PDF` to `POST /dgm/api/v1/responsibility-statements/{id}/attachment`. 
3. Then the subject of the `responsibility statement` would log into Altinn to find an entry in their inbox. This they would open and sign. After signing, they would become funeral responsible, and 
4. we would emit a `no.dgm.v1.funeral.updated` integration event. 
5. On event receival on your end, you would fetch the `responsibility-statement` via `GET /dgm/api/v1/responsibility-statements/{id}` and 
6. download the `v-0916 PDF` at `GET /dgm/api/v1/responsibility-statements/{id}/attachment`. 

This flow is removed in v2 in place of [the petition flow.](v2-integration-pattern-petition)

`petition` isn't completely new for v2. V1 introduced petitions, but they were never made able in production. Therefore, if you've already integrated with the petitions flow in v1, not much changes to v2. You'll find more about the changes to the petition flow [here](v2-integration-change-set.md#petition-flow-behavior-changes) -->