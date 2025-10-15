# Standard data access pattern (Legacy Approach)

!!! warning "Deprecated"
    This page describes the legacy approach for consuming funeral data. For the recommended approach using structured data, please see [Consuming funerals (Structured API)](api-pattern-consume-funerals-structured.md).

!!! note
    Funeral homes will be using the `dgm/api/funeral-home` endpoints, while graveyard authorities will be using the
    `dgm/api/graveyard-authority` endpoints. The following sequence diagram uses the graveyard authority as an example.

Both funeral homes and graveyard authorities can consume funeral events by subscribing to the `no.dgm.v1.funeral.updated`.

## Data Access Pattern

```mermaid
sequenceDiagram

participant AE as Altinn Events
participant FS as Specialist system
participant DGM as DGM API

note over AE, FS: Specialist system must subscribe to events

AE -) FS: event "no.dgm.v1.funeral.updated"

FS -) FS: Evaluate if event is relevant

FS -) DGM: GET dgm/api/graveyard-authority/responsibility-statements/{id}
DGM -) FS: 200 OK w/ responsibility statement

FS -) DGM: GET dgm/api/graveyard-authority/responsibility-statements/{id}/attachment
DGM -) FS: 200 OK w/ v0916b attachment or 404 Not Found

FS -) DGM: GET dgm/api/graveyard-authority/attachments?Id=..&associatedEntityType=party
DGM -) FS: 200 OK w/ list of metadata for attachments associated with the given party

loop metadata
    FS -) DGM: GET dgm/api/graveyard-authority/attachments/{fileId}
    DGM -) FS: 200 OK w/ attachment - for instance ashSpreadingPermit - or 404 Not Found
end

FS -) FS: Do what you need to do with the data

FS -) AE: Return success to avoid retries from Altinn Events
```

## 1. Subscribing to events
See [Subscribing to events](https://docs.altinn.studio/events/subscribe-to-events/).

## 2. Evaluating if the event is relevant
The payload of the event contains some values that can be used for filtering out irrelevant events. For the graveyard 
authority specialist systems, `locationIds` list may be useful to filter out events that are not relevant for the
given graveyard authority.

For funeral homes, `funeralHomeId` can be used to filter out events that are not relevant for the given funeral home.

## 3. Getting the responsibility statement
Use the responsibility statement id from the event to get the responsibility statement from DGM.

## 4. Getting the v0916B attachment
Use the responsibility statement id from the event to get the v0916B attachment from DGM. If it returns 404 Not Found,
the attachment has not been uploaded yet.

## 5. Getting other attachments
Use the party id from the event to get a list of metadata for attachments associated with the given party.
Then use the fileId from the metadata to get the actual attachment.