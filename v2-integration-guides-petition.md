# Guide: Petition

> **IMPORTANT**: This page is still under development. Changes may be done.

Before DGM, the official form for submitting a petition for burial and/or cremation in Norway was the v-0916 form. The v-0916 form was submitted and signed by the person who wants to claim responsibility for the funeral of the deceased, with everything that embodies. V-0916 itself communicates the intent of a stakeholder for a funeral, and how it should be conducted. V-0916 is important for funeral homes, graveyard authorities and the crematoriums. It contains the official documentation of the will of the stakeholder. 

In DGM, a `petition` represents the same thing. It is a structurized version of the v-0916 form, with some adjustments. The `petition` is a core part of the data that is exchanged between funeral homes, graveyard authorities and the crematoriums via DGM as the hub in the data exchange.
 
## When to use

The petition flow will likely be the core part of your integration with DGM. It is expected to be used whenever a funeral has updates to:
- Funeral responsibility
- How the funeral will be conducted
- The grave to be used or created
- The rites to be performed

When changes to these parts are made in your system, it is essential that the changes are submitted to DGM, as DGM is **THE SOURCE OF TRUTH** for multiple parties involved in the funeral, and they can be directly affected by changes to these parts.

When other parties makes changes to a funeral, it is expected that your systems stays in sync with these changes, via the events that are issued by DGM. DGM issues a `no.dgm.v2.funeral.updated` event whenever a funeral is updated by a petition being applied to it. The event contains a reference to the submission for that petition(`submissionId`), and that can be used to fetch the updated data.

DGM also exposes an endpoint to get the current state of the funeral (`GET /dgm/api/v2/funerals/{funeralId}`). However, DGM is designed to receive read confirmations on the events issued by DGM, and it is therefore expected that this endpoint will not replace the need to consume events.

## How it works

The petition flow is more complex than the other flows in DGM, in that it requires signature from the stakeholder before the data is accepted. 

The core parts of a DGM petition are:
- Responsibility Statement
- Grave
- Rites

The **responsibility statement** contains data about funeral responsibility and how the funeral will be conducted. It dictates if the funeral should be a cremation or not, and how the coffin or the ashes should be handled. Read more about the responsibility statement [here](#responsibility-statement).

A **grave** is optional, and contains an object with data about the grave to be used or created. A coffin or urn may be buried in an existing grave, or may require a new grave. Read more about the grave [here](#grave).

Lastly, **rites** describes the rites that will be performed during the funeral. Each rite describes what will happen, when and where. Read more about the rites [here](#rites).

### Before you begin

Before you can build and submit a petition, make sure the following prerequisites are in place:

- **Authentication**: All requests require a valid Maskinporten JWT in the `Authorization` header and a `dgm-actor-id` header identifying the customer you act on behalf of. See [Authentication](v2-integration-authentication) for details.
- **Stakeholder ID (`stakeholderId`)**: The petition must reference a stakeholder. Obtain this by looking up the funeral via `POST /dgm/api/v2/funeral-lookup` using the bereaved person's SSN. The response includes a `stakeholderId` which is used directly in the petition.
- **Funeral Home ID (`funeralHomeId`)**: This is the listing ID for the funeral home in DGM. A funeral home can have multiple listings (e.g., one per office or department). It is not the organization number. See [Authentication](v2-integration-authentication#funeral-home-listings) for details.
- **Location IDs (`placeOfDeathLocationId`, `burialLocationId`)**: These are Norwegian municipality numbers (kommunenummer). See [Kartverket](https://www.kartverket.no/til-lands/fakta-om-norge/norske-fylke-og-kommunar) for a full list.
- **Graveyard ID (`graveyardId`)**: Provided by [Hovedorganisasjonen KA](https://gravplass.net/). KA owns the dataset of graveyards in Norway, identified by SOSI standard identifiers. Contact KA for access.
- **Type codes**: Grave type codes and rite type codes are managed by DGM and can be fetched from:
  - `GET /dgm/api/v2/definitions/grave-types`
  - `GET /dgm/api/v2/definitions/rite-types`
- **Swagger docs**: The full API specification is available at the [API documentation](https://sfvt.apps.tt02.altinn.no/dgm/openapi/scalar-ui/) (test environment).

### Example petition

An example of a petition is as follows:

```json
{
    "stakeholderId": "6EB51D2F-D2B8-4C72-B6BD-FCB0CA56E609",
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
                "timestamp": "2026-01-05T12:00:00+01:00"
            }
        ]
    }
}
```

## How to build the petition

The `data` property of a petition contains three parts: `responsibilityStatement`, `grave` and `rites`. Each part is individually optional because DGM uses a **merge strategy** — if you omit a part, DGM will carry forward that part from the last applied petition during ingestion. See [Update semantics](#update-semantics) for details.

> ⚠️ **At least one part must be provided.** A petition with all three parts set to `null` will be rejected.

The first petition for a funeral must at least contain the `responsibilityStatement`, as there is no prior data to merge from.

### Responsibility Statement

The responsibility statement contains the core decisions about the funeral. It dictates who the funeral home is, where the death occurred, and whether the funeral involves a cremation or a coffin burial.

| Field | Type | Description |
|-------|------|-------------|
| `funeralHomeId` | string | The DGM identifier of the funeral home handling the funeral. Assigned at DGM registration. |
| `placeOfDeathLocationId` | string | Municipality number (kommunenummer, 4 digits) where the death occurred. |
| `hasNotifiedNextOfKin` | boolean | Whether the next of kin have been notified about the death. DGM notifies others of the funeral immidiately if true, else after 24 hours. |
| `allowFuneralHomeToContactNextOfKin` | boolean | Whether the funeral home is allowed to contact the next of kin. |
| `cremation` | object or null | If the funeral involves cremation, this object contains the cremation details. **Mutually exclusive with `coffinBurial`**. |
| `coffinBurial` | object or null | If the funeral involves coffin burial, this object contains the burial details. **Mutually exclusive with `cremation`**. |

#### Validation rules

- **`cremation` / `coffinBurial`**: Exactly one must be provided — both `null` or both set will be rejected.
- **`allowFuneralHomeToContactNextOfKin`**: Must be provided when `funeralHomeId` is set. Must be `null` when `funeralHomeId` is not set.
- **Funeral home actors**: If you are authenticated as a funeral home (via `dgm-actor-id`), the `funeralHomeId` must match your `dgm-actor-id` header value.

#### Cremation vs. Coffin Burial

A funeral is either a cremation or a coffin burial — never both. Set one to an object with its details and the other to `null`.

**Coffin burial example:**
```json
"cremation": null,
"coffinBurial": {
    "burialLocationId": "3019",
    "shipCoffinAbroad": false
}
```

| Field | Type | Description |
|-------|------|-------------|
| `burialLocationId` | string or null | Municipality number (kommunenummer) where the burial will take place. |
| `shipCoffinAbroad` | boolean or null | Whether the coffin should be shipped abroad. |

> ⚠️ `burialLocationId` and `shipCoffinAbroad` are **mutually exclusive** — either the coffin is buried at a location in Norway, or it is shipped abroad. Exactly one must be provided.

**Cremation example:**
```json
"cremation": {
    "crematoriumId": "123456789",
    "ashHandling": "UrnBurial",
    "urnBurialLocationId": "3019",
    "hasAshSpreadingPermit": false,
    "urnProvider": null
},
"coffinBurial": null
```

| Field | Type | Description |
|-------|------|-------------|
| `crematoriumId` | string or null | Organization number of the crematorium. Must be exactly 9 digits. |
| `ashHandling` | string (**required**) | How the ashes should be handled. One of: `UrnBurial`, `ShipAbroad`, `SpreadAshes`, `DecideLater`. |
| `urnBurialLocationId` | string or null | Municipality number where the urn should be buried. **Required** when `ashHandling` is `UrnBurial`, must be `null` otherwise. |
| `hasAshSpreadingPermit` | boolean or null | Whether an ash spreading permit has been obtained. **Required** when `ashHandling` is `SpreadAshes`, must be `null` otherwise. |
| `urnProvider` | string or null | Who provides the urn. One of: `Other`, `Crematorium`. |

### Grave

The `grave` part is optional, and communicates which grave the coffin or urn should be buried in. A grave is either a `newGrave` or an `existingGrave` — they are **mutually exclusive**.

- **`newGrave`**: Communicates that a new grave must be prepared for the burial.
- **`existingGrave`**: Communicates that the deceased should be buried in an existing grave at the graveyard.

> ⚠️ **Grave requires a burial location.** A `grave` can only be provided when the responsibility statement (or the existing funeral state) specifies a burial location (`burialLocationId` for coffin burial, or `urnBurialLocationId` for cremation). If no burial location is specified, the `grave` will be rejected.

#### Validation rules

- The `graveyardId` must reference an existing graveyard. KA provides this data, which DGM validates with.
- For new graves, the `graveResponsibleSsn` must not be the SSN of the deceased.

The `grave` object also has a `deceasedGraveResponsibleMunicipalityIds` field — an array of municipality IDs indicating municipalities the deceased had responsibility for graves in.

#### Grave type attributes

Some grave types may require additional attributes beyond the `graveTypeCode`. These are modeled as key/value pairs in `graveTypeAttributes`.

The expected attributes for each grave type are defined by DGM and can be looked up from:

- `GET /dgm/api/v2/definitions/grave-types`

Each grave type includes an `expectedAttributes` array describing which attribute keys are supported (and whether they are required):

| Field | Type | Description |
|-------|------|-------------|
| `expectedAttributes[].key` | string | The attribute key to use in `graveTypeAttributes`. |
| `expectedAttributes[].name` | string | Human friendly name of the attribute (may be Norwegian). |
| `expectedAttributes[].expectedType` | string | The expected type of the value. The payload itself is key/value strings, so this defines how DGM validates/parses it. |
| `expectedAttributes[].isRequired` | boolean | Whether the attribute is required for this grave type. |

When posting a petition, include attributes under `grave.newGrave.graveTypeAttributes` as an object of string values:

```json
"graveTypeAttributes": {
    "someKey": "someValue"
}
```

##### Example from TT02 (current state)

In TT02, grave types currently return `expectedAttributes: []` for all grave types. That means that `graveTypeAttributes` is not currently needed for the existing set of grave types.

```json
[
    {
        "name": "Anonym kistegrav",
        "code": "COFFIN_ANONYMOUS",
        "validTo": null,
        "expectedAttributes": []
    },
    {
        "name": "Tilrettelagt kistegrav",
        "code": "COFFIN_FACILITATED",
        "validTo": null,
        "expectedAttributes": []
    },
    {
        "name": "Kistegrav",
        "code": "COFFIN_ORDINARY",
        "validTo": null,
        "expectedAttributes": []
    },
    {
        "name": "Anonym urnegrav",
        "code": "URN_ANONYMOUS",
        "validTo": null,
        "expectedAttributes": []
    },
    {
        "name": "Tilrettelagt urnegrav",
        "code": "URN_FACILITATED",
        "validTo": null,
        "expectedAttributes": []
    },
    {
        "name": "Urne i navnet minnelund",
        "code": "URN_NAMED_MEMORIAL_GROVE",
        "validTo": null,
        "expectedAttributes": []
    },
    {
        "name": "Urnegrav",
        "code": "URN_ORDINARY",
        "validTo": null,
        "expectedAttributes": []
    },
    {
        "name": "Urne i urnevegg",
        "code": "URN_WALL",
        "validTo": null,
        "expectedAttributes": []
    }
]
```

##### Illustrative example (non-authoritative)

In the future, DGM may add attributes to grave types when the domain requirements are clarified. For example, a grave type could allow an attribute to describe whether a grave is *dobbel dybde*.

This is an illustrative example only (not a statement of what TT02/production currently returns):

```json
{
    "name": "Kistegrav",
    "code": "COFFIN_ORDINARY",
    "validTo": null,
    "expectedAttributes": [
        {
            "key": "isDoubleDepth",
            "name": "Dobbel dybde",
            "expectedType": "boolean",
            "isRequired": false
        }
    ]
}
```

If the `expectedAttributes` list contains `isDoubleDepth`, you can provide it in the petition like this:

```json
"newGrave": {
    "graveyardId": "cd58cdc2-2601-439d-b45f-8444db886bdd",
    "graveTypeCode": "COFFIN_ORDINARY",
    "graveResponsibleSsn": "21833148955",
    "graveTypeAttributes": {
        "isDoubleDepth": "true"
    }
}
```

##### Validation semantics

DGM validates `graveTypeAttributes` against the `expectedAttributes` of the selected `graveTypeCode`.

- **Required attributes**: Any attribute marked `isRequired: true` must be present.
- **No unexpected keys**: Keys not present in `expectedAttributes` may be rejected.
- **Type validation**: DGM may validate and parse values based on `expectedType` (for example booleans).

Because `expectedAttributes` is part of the public contract, integrators should implement support for it even if it is currently empty in TT02.

 **New grave example:**
```json
"grave": {
    "newGrave": {
        "graveyardId": "cd58cdc2-2601-439d-b45f-8444db886bdd",
        "graveTypeCode": "COFFIN_ORDINARY",
        "graveResponsibleSsn": "21833148955"
    }
}
```

| Field | Required | Type | Description |
|-------|----------|------|-------------|
| `graveyardId` | Yes | string (uuid) | SOSI standard identifier for the graveyard. Provided by [Hovedorganisasjonen KA](https://gravplass.net/). Contact KA to get access to this data. |
| `graveTypeCode` | Yes | string | Type of grave. Managed by DGM, fetch valid values from `GET /dgm/api/v2/definitions/grave-types`. |
| `graveResponsibleSsn` | No | string or null | SSN of the person who will be responsible for the grave. |
| `graveTypeAttributes` | No | object or null | Key-value pairs for grave type specific attributes. The expected attributes for each grave type are defined in the grave type definitions endpoint. |

**Existing grave example:**
```json
"grave": {
    "existingGrave": {
        "graveyardId": "cd58cdc2-2601-439d-b45f-8444db886bdd",
        "graveReference": "A-1-23",
        "graveResponsibleSsn": "21833148955",
        "lastBuriedPersonName": "Ola Nordmann",
        "lastBurialYear": "2015"
    }
}
```

| Field | Required | Type | Description |
|-------|----------|------|-------------|
| `graveyardId` | Yes | string (uuid) | SOSI standard identifier for the graveyard. |
| `graveReference` | Yes | string | Reference to the existing grave at the graveyard. |
| `graveResponsibleSsn` | Yes | string | SSN of the person responsible for the existing grave. |
| `lastBuriedPersonName` | Yes | string | Name of the last person buried in the grave. |
| `lastBurialYear` | Yes | string | Year of the last burial in the grave. |
| `graveResponsibleEmail` | No | string or null | Email of the grave responsible. |
| `graveResponsiblePhone` | No | string or null | Phone number of the grave responsible. |

#### Grave responsible consent

When the petition is signed and the grave data is applied to the funeral, DGM evaluates whether a grave consent flow should be initiated. Consent is required when all of the following conditions are met:
- A `graveResponsibleSsn` is provided
- The grave responsible is **not** the deceased
- The grave responsible is **not** the funeral responsible

When consent is required, DGM automatically creates a separate Altinn signing instance for the grave responsible. This is a different Altinn app from the petition signing — no action is needed from the integrating system.

The consent flow has two variants depending on the grave type:
- **New grave**: The grave responsible consents to becoming responsible for a new grave.
- **Existing grave**: The grave responsible consents to allow the funeral responsible to use their existing grave for the burial.

DGM deduplicates consent requests. If a petition is resubmitted with the same grave data as a previous consent, no new consent instance will be created. This prevents unnecessary notifications to the grave responsible.

> Grave consent status is currently not exposed via the API, but may be added to the funeral state endpoint in the future.

### Rites

The `rites` part is an array of rites to be performed during the funeral. Unlike the v-0916 PDF which only allowed one rite, the petition supports **multiple rites**. Each rite describes three things: **what**, **when**, and **where**.

```json
"rites": [
    {
        "riteTypeCode": "COFFIN_BURIAL",
        "location": {
            "name": "Vestby Kirke"
        },
        "timestamp": "2026-01-05T12:00:00+01:00"
    }
]
```

The above rite can be read as: _"a coffin burial at Vestby Kirke at 12:00 on 5th January 2026"_.

| Field | Type | Description |
|-------|------|-------------|
| `riteTypeCode` | string | What will happen. Type codes are managed by DGM, fetch valid values from `GET /dgm/api/v2/definitions/rite-types`. |
| `timestamp` | DateTimeOffset | When the rite is scheduled. |
| `location.name` | string | Where the rite will take place. This is a free-text string. Location is an object because it may be extended with more properties in the future. |

## Usage

Overly simplified, the flow goes as illustrated below.

![Illustration of flow. POST leads to signing leads to an event leads to fetching leads to POST](image.png)

1. A petition is POST-ed to the system
2. The petition is signed by the bereaved
3. An event is issued about the funeral being updated
4. The petition can be fetched

The transition from fetching the data to posting data is relevant when updates needs to be made. For instance, the bereaved might decide they want a cremation instead of coffin burial.

Most likely, funeral homes will often start with posting a petition, while a graveyard authority/crematorium will start by receiving an event that something happened on a funeral that is relevant for them.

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

### Update semantics

When you submit a petition for a funeral that already has an applied petition, DGM uses a **merge strategy** during ingestion. You only need to include the parts that have changed. DGM will carry forward unchanged parts from the last applied petition.

The possible parts in a petition are:
- `responsibilityStatement`
- `grave`
- `rites`

> IMPORTANT: ⚠️ Each part must be included in its full form, not partial.

> IMPORTANT: We recommend submitting the entire petition data to avoid unforseen merging issues.

**Example:** A funeral home first submits a petition with `responsibilityStatement` and `grave`. Later, rites are decided. The funeral home can submit a new petition containing only `rites`, and DGM will merge the previously applied `responsibilityStatement` and `grave` into this new submission.

Every petition submission — including updates — can trigger a new signing flow or grave consent flow. For responsibility statement signing, the stakeholder will receive an SMS and must sign the petition again in Altinn before the changes take effect. 

> ⚠️ **Avoid unnecessary re-posts.** Each submission with a new `responsibilityStatement` generates an SMS notification to the stakeholder. Implement safeguards in your system to prevent accidental duplicate submissions, as this creates unnecessary noise for the bereaved.

### Bereaved Signing

When you post a petition and get a submission ID in return, it means the petition was accepted and that an async workflow has started. This workflow has the purpose of allowing the bereaved to review and sign the responsibility statement that was posted on their behalf.

> ⚠️ **What the stakeholder sees and signs**: Currently, only the **responsibility statement** is presented to the stakeholder in the Altinn signing app. The grave and rites data that may also be part of the petition are **not** visible to the stakeholder during signing. When the stakeholder signs the responsibility statement, DGM applies the full petition (including grave and rites) to the funeral. This follows the same approach as v1, where signing the responsibility statement was sufficient for the rest of the v-0916 form to be accepted on the back channel. This may change in the future when other means of signing the full petition become available.

The bereaved will receive an SMS indicating that there is a responsibility statement available for signing in their Altinn inbox. The bereaved can log into Altinn.no to find their inbox and the message from DGM. In this message, they can open the signing instance, review the responsibility statement, and submit it.

A submitted signing instance will trigger an internal event in DGM and result in an update in the funeral, because the full petition gets applied to the funeral. Whenever this happens, DGM publishes an external event to both event feeds (see [Events](v2-integration-events#altinn-events)).

### Receiving Event

Altinn Events will forward any events published by DGM to the subscribers of the given event. The event is POST-ed by Altinn Events to the webhook you have registered in your subscription. If it fails to be received, Altinn Events will retry according to the [retry schedule](https://docs.altinn.studio/en/events/subscribe-to-events/#retry-schedule). Please refer to the [Altinn Events documentation](https://docs.altinn.studio/en/events/) for more details on this.

You may also read more about [the DGM events here](v2-integration-events).

### Fetch data

Receiving an event gives you a chance to synchronize with DGM to get the most up-to-date data about a funeral. The event `no.dgm.v2.funeral.updated` includes a property for `submissionId`. 

You can at any time fetch this petition with `GET /dgm/api/v2/petitions/{submissionId}`. The response includes the petition data along with metadata:

| Field | Type | Description |
|-------|------|-------------|
| `stakeholderId` | string (uuid) | The stakeholder the petition is associated with. |
| `data` | object | The petition data (`responsibilityStatement`, `grave`, `rites`). |
| `signedAt` | datetime or null | When the petition was signed by the stakeholder. `null` if not yet signed. |

As a mechanism to increase the integrity of DGM as a central data hub, it is expected that you confirm that you've fetched the data successfully. This helps us monitor that a funeral doesn't halt or fail to be received, potentially negatively impacting the bereaved family in a difficult time.

To confirm that the data has been read, you are expected to call `POST /dgm/api/v2/petitions/{submissionId}/confirm`. The `dgm-actor-id` header identifies the customer you confirm read for, so it is essential that this is correct. For any system reading for both a crematorium and graveyard authority, it is expected that you call this endpoint twice — once for the crematorium and once for the graveyard authority.

The confirm endpoint returns a `SubmissionStatus` object:

| Field | Type | Description |
|-------|------|-------------|
| `funeralId` | string (uuid) | The funeral this submission belongs to. |
| `submissionId` | string (uuid) | The submission that was confirmed. |
| `recipients` | array | List of recipients and their read status. |
| `recipients[].recipientId` | string | The actor ID of the recipient. |
| `recipients[].hasConfirmedRead` | boolean | Whether this recipient has confirmed reading the petition. |

```mermaid
sequenceDiagram
    participant YS as Your system
    participant DGM
    YS->>DGM: GET /dgm/api/v2/petitions/{submissionId}
    DGM->>YS: 200 OK: petition (with signedAt)
    YS->>DGM: POST /dgm/api/v2/petitions/{submissionId}/confirm
    DGM->>YS: 200 OK: submissionStatus
```

### Check submission status

You can check the status of a submission at any time using `GET /dgm/api/v2/petitions/{submissionId}/status`. This returns read status for recipients of the petition, allowing you to verify whether other parties have confirmed receipt of the data.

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

> Important: A petition has no effect on the funeral until it is signed by the bereaved. It is then applied to the funeral

## End-to-end walkthrough

This section provides a complete walkthrough of the petition flow from two perspectives: a funeral home submitting a petition, and a graveyard authority receiving and reacting to it.

### Funeral home: Submitting a petition

**1. Look up the funeral**

The bereaved contacts the funeral home. The funeral home system looks up the funeral using the bereaved person's SSN:

```http
POST /dgm/api/v2/funeral-lookup HTTP/1.1
Authorization: Bearer <token>
dgm-actor-id: <funeralHomeId>

{
    "ssn": "21833148955"
}
```

The response includes the `stakeholderId` and `funeralId`:

```json
[
    {
        "deceasedName": "SKJØR FARGE",
        "deceasedSsn": "30874996692",
        "funeralId": "06dd9f48-bd18-4479-a43f-414596717fb2",
        "stakeholderId": "6EB51D2F-D2B8-4C72-B6BD-FCB0CA56E609",
        "funeralResponsibleId": null
    }
]
```

**2. Build and submit the petition**

The funeral home agent prepares the petition in their system. When ready, the system submits it:

```http
POST /dgm/api/v2/petitions HTTP/1.1
Authorization: Bearer <token>
dgm-actor-id: <funeralHomeId>

{
    "stakeholderId": "6EB51D2F-D2B8-4C72-B6BD-FCB0CA56E609",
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
                "timestamp": "2026-01-05T12:00:00+01:00"
            }
        ]
    }
}
```

DGM responds with the `submissionId` as a bare UUID:

```
b13b9cbd-5abe-4ff5-bd2c-227d12f924f2
```

**3. Bereaved signs**

The bereaved receives an SMS, logs into Altinn, reviews the petition, and signs it. No action is required from the funeral home system at this point.

**4. Receive event and fetch data**

After signing, DGM publishes a `no.dgm.v2.funeral.updated` event. The funeral home system receives it via its Altinn Events webhook and uses the `submissionId` from the event to fetch and confirm:

```http
GET /dgm/api/v2/petitions/b13b9cbd-5abe-4ff5-bd2c-227d12f924f2 HTTP/1.1
Authorization: Bearer <token>
dgm-actor-id: <funeralHomeId>
```

```http
POST /dgm/api/v2/petitions/b13b9cbd-5abe-4ff5-bd2c-227d12f924f2/confirm HTTP/1.1
Authorization: Bearer <token>
dgm-actor-id: <funeralHomeId>
```

### Graveyard authority / crematorium: Receiving and reacting

**1. Receive event**

When a petition is signed and applied to a funeral, DGM publishes the `no.dgm.v2.funeral.updated` event to the `dgm-external-graveyard-authority-events` feed. The event data includes actor identifiers:

```json
{
    "data": {
        "funeralId": "06dd9f48-bd18-4479-a43f-414596717fb2",
        "stakeholderId": "6EB51D2F-D2B8-4C72-B6BD-FCB0CA56E609",
        "graveyardAuthorities": ["3019"],
        "crematoriumId": null,
        "funeralHomeId": "8A7A3678-2CFD-4CA0-84ED-DA7770764B77",
        "submissionId": "b13b9cbd-5abe-4ff5-bd2c-227d12f924f2"
    }
}
```

Your system should filter events based on `graveyardAuthorities` (for graveyard authorities) or `crematoriumId` (for crematoriums) to determine if the event is relevant for any of your customers.

**2. Fetch and confirm**

If the event is relevant, fetch the petition and confirm receipt. Note: if your system serves both a graveyard authority and a crematorium that are both relevant for the same funeral, you must confirm separately for each:

```http
GET /dgm/api/v2/petitions/b13b9cbd-5abe-4ff5-bd2c-227d12f924f2 HTTP/1.1
Authorization: Bearer <token>
dgm-actor-id: 3019
```

```http
POST /dgm/api/v2/petitions/b13b9cbd-5abe-4ff5-bd2c-227d12f924f2/confirm HTTP/1.1
Authorization: Bearer <token>
dgm-actor-id: 3019
```

**3. Submit an updated petition (if needed)**

If a change is needed — for example, the stakeholder no longer wants a cremation — the graveyard authority system can submit an updated petition. Because of the [merge strategy](#update-semantics), you only need to include the changed parts:

```http
POST /dgm/api/v2/petitions HTTP/1.1
Authorization: Bearer <token>
dgm-actor-id: 3019

{
    "stakeholderId": "6EB51D2F-D2B8-4C72-B6BD-FCB0CA56E609",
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
        }
    }
}
```

This triggers a new signing flow for the stakeholder. Once signed, all parties receive a new event and the cycle repeats.

## ⚠️ Remarks

- Although DGM offers a merge strategy for petitions, we recommend sending the full petition every time. This is to avoid any unintended race conditions or side effects.