# Authorization

> **IMPORTANT**: This page is still under development. Changes may be done.

This page describes how authorization works in the DGM API. For information about authentication, please refer to the [authentication](v2-integration-authentication) page.

## General principle

Funeral homes, graveyard authorities, and crematoriums only have access to funerals that they are an active part of. The `dgm-actor-id` header identifies your actor, and DGM uses it to determine whether you are authorized to access a given funeral's data.

## Funeral Homes

A funeral home can access a funeral when:
- No one has taken responsibility for the funeral yet (i.e., the funeral is still "open" for any funeral home to assist with).
- The funeral home has been chosen by the stakeholder as the funeral home for that funeral. The `funeralHomeId` in the petition must match the `dgm-actor-id` of the requesting funeral home.

The `dgm-actor-id` for funeral homes is the **listing ID**, not the organization number. See [Authentication — Funeral home listings](v2-integration-authentication#funeral-home-listings) for details.

## Graveyard Authorities

A graveyard authority can access a funeral when the municipality they operate in is relevant for the funeral. This is determined by the burial or cremation municipality specified in the petition:
- For **coffin burials**: the graveyard authority in the burial municipality has access.
- For **cremations with urn burial**: the graveyard authority in the urn burial municipality has access.
- When no burial municipality is specified yet: the graveyard authority in the deceased's municipality of residence has access.

The `dgm-actor-id` for graveyard authorities is the **municipality number**.

## Crematoriums

A crematorium can access a funeral when cremation has been chosen and their organization is specified as the crematorium for the funeral. The `crematoriumId` in the petition must match the `dgm-actor-id` of the requesting crematorium.

The `dgm-actor-id` for crematoriums is the **organization number**.

## Current status

> **Note**: The detailed authorization rules for V2 are being finalized and are not yet fully enforced. The principles described above reflect the intended behavior. This page will be updated as the authorization implementation is completed. If you have questions about access in the meantime, reach out to dgm@statsforvalteren.no.