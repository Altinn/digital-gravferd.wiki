> **IMPORTANT**: This page is still under development. Changes may be done.

# Petition pattern

> **IMPORTANT**: If you're on v1 and need to migrate to v2, please read the [migration guide](v2-integration-migration-guide). 

## What is a DGM petition?

V0916 is the official form for submitting a petition for burial or cremation in Norway. The title of the form is "Begjæring om gravlegging og/eller kremasjon". Directly translated, this means "Petition for burial and/or cremation". It is submitted and signed by the person who wants to claim responsibility for the funeral of the deceased, with everything that embodies.

<!-- Inherent in the word "petition" is that it is an intention, and not a factual statement of what has already been done or will be done. -->

<!-- A DGM petition is a digitally transformed version of the V0916 form, with some adjustments. -->

<!-- The person who sends a petition intends to become the funeral responsible.  -->

The core parts of a DGM petition are:
- Responsibility Statement
- Grave
- Rites

The **responsibility statement** contains data about funeral responsibility and how the funeral will be conducted. It dictates if the funeral should be a cremation or not, and how the coffin or the ashes should be handled. Read more about the responsibility statement [here](#responsibility-statement).

A **grave** is optional, and contains an object with data about the grave to be used or created. A coffin or urn may be buried in an existing grave, or may require a new grave. Read more about the grave [here](#grave).

Lastly, **rites** describes the rites that will be performed during the funeral. Each rite describes what will happen, when and where. Read more about the rites [here](#rites).

An example of a petition is as follows:

```json
{
    "partyId": "6EB51D2F-D2B8-4C72-B6BD-FCB0CA56E609",
    "data": {
        "responsibilityStatement": {
            "funeralHomeId": "8A7A3678-2CFD-4CA0-84ED-DA7770764B77",
            "placeOfDeathLocationId": "3019",
            "hasNotifiedNextOfKin": true,
            "allowFuneralHomeToContactNextOfKin": true,
            "cremation": null,
            "coffinBurial": {
                "burialLocationId": "3019"
            }
        },
        "grave": {
            "newGrave": {
                "graveyardId": "cd58cdc2-2601-439d-b45f-8444db886bdd",
                "graveTypeCode": "COFFIN_ORDINARY",
                "graveResponsibleSsn": "21833148955"
            }
        },
        "rites": [
            {
                "riteTypeCode": "COFFIN_BURIAL",
                "location": {
                    "name": "Vestby Kirke"
                },
                "timestamp": "2026-01-05T12:00:00"
            }
        ]
    }
}
```

<!-- As you might've noticed, the `data` property on the petition contains 3 parts: `responsibilityStatement`, `grave` and `rites`. Here, `responsibilityStatement` is the same semantic thing as what was earlier passed to the `POST /dgm/api/v1/responsibility-statements` endpoint. The other parts, `grave` and `rites`, are replacements for the rest of the data that was previously passed in the `v-0916 PDF`.

New for the v2 is that the petition endpoint will return a submission ID. That ID identifies the petition you submitted, and can be used in other endpoints.  -->

<!-- More info is coming soon. -->

## Flow

### Submitting data

```mermaid
graph TD
    Petition[Funeral Petition] --> RS[Responsibility Statement]
    Petition --> Grave[Grave Data]
    Petition --> Rites[Rites Data]
```

### Receiving data


<!-- 
## How to build a petition

### Responsibility Statement

This is the same thing as you earlier posted to `POST /dgm/api/v1/responsibility-statements`. If there is no funeral responsible for the funeral yet, this part is required.

## Grave

An example of a new grave.
```json
{
    "newGrave": {
        "graveyardId": "cd58cdc2-2601-439d-b45f-8444db886bdd",
        "graveTypeCode": "COFFIN_ORDINARY",
        "graveResponsibleSsn": "21833148955"
    }
}
```

With `grave`, there's a few things to be aware of. 

Firstly, a grave is either a `newGrave` or an `existingGrave`. A new grave intends to communicate that a new grave must be prepared for the burial. An existing grave intends to communicate that the deceased should be buried in an existing grave at the graveyard. `newGrave` and `existingGrave` are mutually exclusive.

Secondly, parts of the payload depends on lookup of data:
- `graveTypeCode` is owned and managed by the DGM system and is exposed at `GET /dgm/api/v2-preview/definitions/grave-types`. Read more about [grave type definitions here](v2-integration-term-definitions). 
- Then there is the `graveyardId`, which is [provided by Hovedorganisasjonen KA(Kirkens Arbeidsgiverorganisasjon)](https://gravplass.net/). KA owns the dataset of graveyards in Norway, and these graveyards are identified by a SOSI standard identifier. That identifier exists in their dataset and most be looked up at KA. Contact KA to get access to this data.

Then, if the grave responsible is someone different from the funeral responsible, a consent will be collected by the grave responsible. For a new grave, the consent means that the grave responsible consents to being the grave responsible for a new grave. For an existing grave, the consent means that the grave responsible allows the funeral responsible to use the grave that they are responsible for to bury the deceased.

More details about grave can be [found here](v2-integration-grave).

### Rites

With `rites`, there are some changes from the `v-0916 PDF`. While the PDF would allow one "rite" to be communicated, petition allows multiple rites. A rite consists of 3 things; where, when and what.

```json
// rite part of a petition
[
    {
        "riteTypeCode": "COFFIN_BURIAL",
        "location": {
            "name": "Vestby Kirke"
        },
        "timestamp": "2026-01-05T12:00:00"
    },
    ...
]
```

The above rite can be read as "a coffin burial in Vestby Kirke at 12:00 on 5th January 2026.

- The where: `location.name`. This is an arbitrary text string. Until there exists some registry of all rite locations in Norway, this is a simple solution. It is an object as we see it may be extended with more specifying data in the future.
- The when: `timestamp`. Indicates the time and date of the scheduled rite.
- The what: `riteTypeCode`. These type codes are defined and owned by DGM and exposed via the `GET /dgm/api/v2-preview/definitions/rite-types`. Read more about [type definitions here](v2-integration-term-definitions). -->