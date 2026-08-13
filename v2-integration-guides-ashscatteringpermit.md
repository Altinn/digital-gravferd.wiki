# Guide: Ash Scattering Permit

> **IMPORTANT**: This page is still under development. Changes may be done.

This guide explains how to handle ash scattering permits in DGM.

Ash scattering in Norway requires a permit from Statsforvalteren. Crematoriums needs the ash scattering permits before they can hand over the ashes to the person who is authorized to scatter them. 

By uploading the permit to DGM, the crematorium can retrieve any permits that are associated with the stakeholder responsible for the funeral.

There may exist multiple permits, issued by different Statsforvalters.

## When To Use

### Uploading the permit

When there will be cremation, the stakeholder wishes to scatter the ashes, and there is a document that authorizes the ash scattering.

### Fetching the permit

The crematorium will need to fetch the permit to hand over the ashes to the person authorized to scatter them.

There are currently no event issued on permit upload. It is expected that the endpoint for listing permits is used until further notice. 

## How It Works

DGM allows multiple ash scattering permits to be uploaded for a stakeholder. This is to support the case where there are multiple permits, issued by different Statsforvalters.

Therefore, there are three endpoints:

1. [Upload permit](https://sfvt.apps.tt02.altinn.no/dgm/openapi/scalar-ui/#dgm-api-v2/tag/stakeholder/POST/dgm/api/v2/stakeholders/{stakeholderId}/ash-scattering-permits)
2. [Get list of permits](https://sfvt.apps.tt02.altinn.no/dgm/openapi/scalar-ui/#dgm-api-v2/tag/stakeholder/POST/dgm/api/v2/stakeholders/{stakeholderId}/ash-scattering-permits)
3. [Download permit](https://sfvt.apps.tt02.altinn.no/dgm/openapi/scalar-ui/#dgm-api-v2/tag/stakeholder/GET/dgm/api/v2/stakeholders/{stakeholderId}/ash-scattering-permits/{permitId})

Conceptually, it works like this:

```mermaid
sequenceDiagram
    participant System
    participant DGM as DGM API
    participant Storage

    Note over System,Storage: Upload Permits (Multiple uploads possible)
    
    System->>+DGM: POST /stakeholders/{id}/ash-scattering-permits
    Note right of System: Upload Permit #1<br/>(e.g., from Statsforvalter Oslo)
    DGM->>Storage: Store permit with unique permitId
    Storage-->>DGM: permitId: "abc123"
    DGM-->>-System: 201 Created {permitId: "abc123"}
    
    System->>+DGM: POST /stakeholders/{id}/ash-scattering-permits
    Note right of System: Upload Permit #2<br/>(e.g., from Statsforvalter Troms)
    DGM->>Storage: Store permit with unique permitId
    Storage-->>DGM: permitId: "def456"
    DGM-->>-System: 201 Created {permitId: "def456"}
    
    System->>+DGM: POST /stakeholders/{id}/ash-scattering-permits
    Note right of System: Upload Permit #3<br/>(e.g., additional permit)
    DGM->>Storage: Store permit with unique permitId
    Storage-->>DGM: permitId: "ghi789"
    DGM-->>-System: 201 Created {permitId: "ghi789"}

    Note over System,Storage: List All Permits

    System->>+DGM: GET /stakeholders/{id}/ash-scattering-permits
    DGM->>Storage: Retrieve all permits for stakeholder
    Storage-->>DGM: List of permits
    DGM-->>-System: 200 OK<br/>[{permitId: "abc123", ...},<br/>{permitId: "def456", ...},<br/>{permitId: "ghi789", ...}]

    Note over System,Storage: Download Specific Permit

    System->>+DGM: GET /stakeholders/{id}/ash-scattering-permits/def456
    Note right of System: Download specific permit<br/>from the list
    DGM->>Storage: Retrieve permit "def456"
    Storage-->>DGM: Permit document
    DGM-->>-System: 200 OK (PDF/Document)
```

## ⚠️ Remarks

- Files that are uploaded are virus scanned. If a file is found to be infected, it will not be made available for download.
- There are no events issued when a permit is uploaded. It is expected that the endpoint for listing permits is used until further notice.