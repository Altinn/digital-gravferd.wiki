# Guide: Add Stakeholder

> **IMPORTANT**: This page is still under development. Changes may be done.

This guide explain when and how to manually add a stakeholder that is not already part of the funeral.

DGM loads the deceased and their relations from Folkeregisteret. Folkeregisteret is limited to provide the following relations:
1. Spouse/partner
2. Children
3. Parents

This excludes other relations such as cohabiting partner, other relatives, neighbors, etc.

The operation was introduced mainly to facilitate the process of adding cohabiting partner to the funeral. The cohabitant has the same level of rights as a spouse/partner for claiming responsibility of the funeral of the deceased. DGM uses the funeral homes/crematoriums/graveyard authorities as authoritative sources for cohabiting partners, and trust that they do their due diligence to ensure it is correct.

To learn more about the rights to claim responsibility, please refer to [this page](https://prosjekt.statsforvalteren.no/nb/gravferd/ta-ansvar-for-gravferden/).

## When To Use

Use this endpoint when you need to add a stakeholder to the funeral that is not already added to the funeral.

Primarily, this is intended to beused to add cohabiting partners to the funeral, but it supports "other" relations as well.

## How It Works

Use the [add stakeholder](https://sfvt.apps.tt02.altinn.no/dgm/openapi/scalar-ui/#tag/stakeholder/POST/dgm/api/v2-draft/stakeholders) endpoint to manually add a stakeholder to the funeral.

Under the hood, DGM will fetch the subject from Folkeregisteret and add them to the funeral. A new funeral lookup on the subject after adding it as a stakeholder will show the funeral in the response.

## Errors

- `400 Bad Request` — the request was rejected. Common reasons:
  - The provided `ssn` is not a valid Norwegian fødselsnummer (Folkeregisteret rejected the lookup).
  - The person was not found in Folkeregisteret.
  - The stakeholder is already attached to the funeral.
- `404 Not Found` — no funeral was found for the provided `deceasedSsn`.

## ⚠️ Remarks 

- Stakeholders added in this way are notified when they have a petition to sign, but are not notified about changes to the funeral if other stakeholders have taken responsibility.
