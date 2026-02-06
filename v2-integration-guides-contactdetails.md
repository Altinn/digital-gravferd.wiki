# Updating contact details and address on a stakeholder

> **IMPORTANT**: This page is still under development. Changes may be done.

This guide explains how to update contact details and address on a stakeholder.

DGM uses Folkeregisteret as source for addresses on both the deceased and stakeholders. For contact information, DGM fetches the KRR-data that is available in the Altinn form or signing app. 

From feedback we've receive, we've added the possibilities to supply an additional address and an additional contact details for stakeholders. This is useful for purposes outside DGM, but it is helpful that it is transmitted via DGM.

## When To Use

When you need to update contact details or address on a stakeholder so that other relevant parties of the funeral can use it.

## How It Works

Conceptually, a stakeholder would have these properties:
- `folkeregisteretAddress`
- `krrContactDetails`
- `additionalAddress`
- `additionalContactDetails`

`folkeregisteretAddress` and `krrContactDetails` are not mutable by the API. However, `additionalAddress` and `additionalContactDetails` are mutable. This means that the last write wins.

For example:
1. A funeral home updates the phone number and email on the stakeholder
2. A crematorium updates the phone number and email on the stakeholder
3. The graveyard authority fetches the contact details

The graveyard authority will receive the contact details from the crematorium, because it was the last write.

When you fetch either contact details or addresses via the GET endpoints, you receive a list containing the dgm entry and the additional one. The entries has a source so you know what is what. Following is an example of a response:

```http
GET /dgm/api/v2/stakeholders/{stakeholderId}/addresses

Response: 200 OK
```json
[
    {
        "data": {
            "city": "MIDSUND",
            "municipality": "MIDSUND",
            "postalCode": "6475",
            "streetName": "Innsidevegen",
            "streetNumber": "725"
        },
        "source": "folkeregisteret"
    },
    {
        "data": {
            "city": "Oslo",
            "municipality": null,
            "postalCode": "0164",
            "streetName": "Storgata",
            "streetNumber": "1"
        },
        "source": "other"
    }
]
```

### Contact details

Here are api document links to [update contact details](https://sfvt.apps.tt02.altinn.no/dgm/openapi/scalar-ui/#tag/stakeholder/POST/dgm/api/v2-draft/stakeholders/{stakeholderId}/contact-details) and [get contact details](https://sfvt.apps.tt02.altinn.no/dgm/openapi/scalar-ui/#tag/stakeholder/GET/dgm/api/v2-draft/stakeholders/{stakeholderId}/contact-details)

### Addresses

Here are api document links to [update addresses](https://sfvt.apps.tt02.altinn.no/dgm/openapi/scalar-ui/#tag/stakeholder/POST/dgm/api/v2-draft/stakeholders/{stakeholderId}/addresses) and [get addresses](https://sfvt.apps.tt02.altinn.no/dgm/openapi/scalar-ui/#tag/stakeholder/GET/dgm/api/v2-draft/stakeholders/{stakeholderId}/addresses)

## ⚠️ Remarks

- DGM does not use additional contact details when notifying stakeholders. DGM orders notifications from Altinn, and they use KRR for this purpose.
- Updating contact details or address will overwrite whatever is in the additional slot for that information, but you will never accidentally overwrite what DGM holds from Folkeregisteret or KRR.
- There are no events issued when contact details or addresses are updated.