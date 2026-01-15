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

## How to build the petition



### Responsibility Statement

### Grave

### Rites

## Usage

Overly simplified, the flow goes as illustrated below.

![Illustration of flow. POST leads to signing leads to an event leads to fetching leads to POST](image.png)

1. A petition is POST-ed to the system
2. The petition is signed by the bereaved
3. An event is issued about the funeral being updated
4. The petition can be fetched

The transition from fetching the data to posting data is relevant when updates needs to be made. For instance, the bereaved might decide they want a cremation instead of coffin burial.

Most likely, funeral homes will often start with posting a petiton, while a graveyard authority/crematorium will start by receiving an event that something happened on a funeral that is relevant for them.

The following sections will dive more in details into each of these steps. 

### Posting Data

When submitting a `petition` to `POST /dgm/api/v2/petitions`, we respond with a reference to that submission, a `submissionId`. This ID identifies the posted petition.

```mermaid
sequenceDiagram
    participant YS as Your system
    participant DGM

    YS->>DGM: POST /dgm/api/v2/petitions
    DGM->>YS: 200 OK: submissionId
```

### Bereaved Signing

When you post a petition and get a submission ID in return, it means the petition was accepted and that an async workflow has started. This workflow has the purpose of allowing the bereaved to see the data that was posted on their behalf and sign that they agree to that data.

> IMPORTANT: For now, the user can only see the information about the responsibility statement in the Altinn app.

The bereaved will receive an SMS indicating that there is a responsibility statement available for signing in their Altinn inbox. The bereaved can log into Altinn.no to find their inbox and the message from DGM. In this message, they can open the signing instance, review its content, and submit it.

A submitted signing instance will trigger an internal event in DGM and result in an update in the funeral. Whenever this happens, DGM publishes an external event to both event feeds(see [Events](v2-integration-events#altinn-events)).

### Receiving Event

Altinn Events will forward any events published by DGM to the subscribers of the given event. The event is POST-ed by Altinn Events to the webhook you have registered in your subscription. If it fails to be received, Altinn Events will retry according to the [retry schedule](https://docs.altinn.studio/en/events/subscribe-to-events/#retry-schedule). Please refer to the [Altinn Events documentation](https://docs.altinn.studio/en/events/) for more details on this.

You may also read more about [the DGM events here](v2-integration-events).

### Fetch data

Receiving an event gives you a chance to synchronize with DGM to get the most up-to-date data about a funeral. The event `no.dgm.v2.funeral.updated` includes a property for `submissionId`. 

You can at any time fetch this petition against with `GET: /dgm/api/v2/petitions/:submissionId`. 

As a mechanism to increase the integrity of DGM as a central data hub, it is expected that you confirm that you've fetched the data successfully. This helps us monitor that a funeral doesn't halt or fail to be received, potentially negatively impacting the bereaved family in a difficult time. To confirm they the data has been read, you are expected to call `POST: /dgm/api/v2/petitions/:submissionId/confirm`. The `dgm-actor-id` header identifies the customer you confirm read for, so it is essential that this is correct. For any system reading for both a crematorium and graveyard authority, it is expected that you call this endpoint twice, once for the crematorium and once for the graveyard authority.

```mermaid
sequenceDiagram
    participant YS as Your system
    participant DGM
    YS->>DGM: GET /dgm/api/v2/petitions/:submissionID
    DGM->>YS: 200 OK: petition 
    YS->>DGM: POST /dgm/api/v2/petitions/:submissionId/confirm
    DGM->>YS: 200 OK
```

## How petitions are handled inside DGM

When DGM receives a petition, it enters our ingestion pipeline. In simple terms, it consists of these steps:

1. Persist and respond with a `submissionId`
2. Enrich
3. Promote to bereaved for signing
4. Persist signed petition

```mermaid
flowchart LR
    Receive --> Enrich
    Enrich --> Signing
    Signing --> Completed
```

> Important: A petition has no effect on the funeral until it is signed by the bereaved.

More info coming soon.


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