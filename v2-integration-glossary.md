# Glossary

> **IMPORTANT**: This page is still under development. Changes may be done.

## General terms

- **DGM (Digital Gravferdsmelding)**: A project to digitalize the funeral processes in Norway.
- **V-0916**: The paper form used to submit a funeral application/petition in Norway.
- **Elektronisk Dødsmelding (EDM)**: The electronic death certificate used to submit a funeral application/petition in Norway.
- **Folkeregisteret**: The National Population Register. It contains information of everyone that resides or have resided in Norway. [Link](https://www.skatteetaten.no/person/folkeregister/).
- **KRR (Kontakt- og reservasjonsregisteret)**: The Common Contact Register. The common contact register is a register that enables public agencies, and businesses undertaking tasks on behalf of public agencies, to communicate digitally with citizens. [Link](https://eid.difi.no/nb/kontakt-og-reservasjonsregisteret)
- **Funeral**: The internal DGM representation of a funeral process, from the moment a person dies until the coffin or urn is buried or the ashes are scattered. Created automatically when DGM receives an update from Folkeregisteret, or manually via the API.
- **Funeral Responsibility**: The legal and economic responsibility for a funeral. Only one person can be funeral responsible. The right to claim responsibility follows a priority order based on relation to the deceased (declaration > spouse/partner/cohabiting partner > children > parents).
- **Grave Responsibility**: The responsibility for a specific grave. The grave responsible consents to either becoming responsible for a new grave, or allowing the use of an existing grave they are responsible for.
- **Declaration (Forhåndserklæring)**: A document given by a person before death, appointing someone as the person with the highest priority to claim funeral responsibility. Uploaded to DGM as a file.
- **Ash Scattering Permit**: A permit issued by Statsforvalteren authorizing scattering of ashes. Required by crematoriums before handing over ashes. Multiple permits may exist per stakeholder, issued by different Statsforvalters.

## Actors

- **Stakeholder**: A bereaved person or next of kin associated with a funeral. A person is a different stakeholder for each funeral they are associated with. The `stakeholderId` uniquely identifies a person on a given funeral.
- **Deceased**: The person who has died. Their information is sourced from Folkeregisteret.
- **Funeral Home**: An organization that assists the bereaved with funeral arrangements. A funeral home in DGM can have one or more **listings** (see below).
- **Listing (Funeral Home)**: An addressable unit within a funeral home — such as a department, office, or brand. Listings are what the bereaved see and choose from in the Altinn form. A small funeral home typically has one listing, while larger ones have one per department or office. The `funeralHomeId` and `dgm-actor-id` for funeral homes refer to a listing, not the organization itself. See [Authentication](v2-integration-authentication#funeral-home-listings) for more details.
- **Graveyard Authority**: The municipal authority responsible for graveyards in their municipality. Identified in DGM by their municipality number (kommunenummer).
- **Crematorium**: An organization that performs cremations. Identified in DGM by their organization number (9 digits).

## Petition terms

- **Petition**: A structured version of the V-0916 form submitted via the API. Contains decisions about funeral responsibility, how the funeral should be conducted, the grave, and rites. Must be signed by the stakeholder before it takes effect.
- **Responsibility Statement**: The part of a petition that contains the core decisions: who is responsible for the funeral, which funeral home is involved, where the death occurred, and whether the funeral involves cremation or coffin burial.
- **Cremation**: A funeral type where the deceased is cremated. The petition specifies how the ashes should be handled (urn burial, ship abroad, scatter, or decide later).
- **Coffin Burial**: A funeral type where the deceased is buried in a coffin. The petition specifies the burial municipality or whether the coffin is shipped abroad.
- **Grave (New Grave / Existing Grave)**: The grave part of a petition. A new grave means a grave must be prepared at a graveyard. An existing grave means the deceased will be buried in a grave that already exists. Mutually exclusive.
- **Rite**: A ceremony or event performed during the funeral. Each rite describes what will happen (type code), when (timestamp), and where (location name). A petition can contain multiple rites.
- **Ash Handling**: How cremation ashes are handled. One of: `UrnBurial` (buried in an urn), `ShipAbroad`, `AshScattering` (requires a permit), or `DecideLater`.

## Integration-specific terms

- **Submission (`submissionId`)**: A tracked instance of a petition that has been posted to DGM. Each POST to the petitions endpoint returns a `submissionId` (UUID) that can be used to fetch, confirm, and check the status of that specific submission.
- **Ingestion Pipeline**: The internal DGM process that handles a submitted petition: persist, enrich, promote for signing, and apply to the funeral once signed.
- **Merge Strategy**: When a petition is submitted for a funeral that already has an applied petition, DGM merges omitted parts from the last applied petition into the new submission. Only changed parts need to be included.
- **Signing / Signing Instance**: The process where a stakeholder reviews and approves a petition in Altinn. Each petition submission creates a signing instance in the stakeholder's Altinn inbox. The petition has no effect on the funeral until signed.
- **Read Confirmation**: An explicit acknowledgement from an integrating system that it has fetched and processed a submission. Called via `POST /dgm/api/v2/petitions/{submissionId}/confirm`. Essential for DGM to monitor that data reaches all relevant parties.
- **Integration Event**: An event published by DGM via Altinn Events when a funeral is updated. Contains identifiers for the submission and the relevant actors (funeral home, graveyard authorities, crematorium).
- **Event Feed**: An Altinn Events resource that systems subscribe to for receiving integration events. DGM has two feeds: `dgm-external-funeral-home-events` and `dgm-external-graveyard-authority-events`.
- **Unconfirmed Funeral**: A funeral created manually before the electronic death certificate has been issued. Notifications and integration events are queued until Folkeregisteret confirms the death.
- **Funeral Lookup**: An API operation (`POST /dgm/api/v2/funeral-lookup`) to find funerals a person is a stakeholder on, using their SSN. Returns the `stakeholderId` and `funeralId` needed for further operations.
- **DGM Actor ID (`dgm-actor-id`)**: A required HTTP header identifying which customer a request is made on behalf of. For graveyard authorities this is the municipality number, for crematoriums the organization number, and for funeral homes the listing ID. Used for authorization and auditing.

## Identifiers

- **`stakeholderId`**: UUID identifying a specific person's relationship to a specific funeral. Obtained via funeral lookup.
- **`funeralId`**: UUID identifying a funeral in DGM.
- **`submissionId`**: UUID identifying a specific petition submission. Returned when posting a petition, and included in integration events.
- **`funeralHomeId`**: The ID of a funeral home listing in DGM. Assigned during registration. Not the organization number. A single funeral home organization can have multiple listing IDs.
- **`crematoriumId`**: The organization number (9 digits) of a crematorium.
- **`graveyardId`**: A UUID (SOSI standard identifier) for a graveyard. Provided by KA.
- **`graveTypeCode`**: A code identifying the type of grave (e.g., `COFFIN_ORDINARY`). Managed by DGM, available via the definitions endpoint.
- **`riteTypeCode`**: A code identifying the type of rite (e.g., `COFFIN_BURIAL`). Managed by DGM, available via the definitions endpoint.
- **`burialLocationId` / `placeOfDeathLocationId`**: Norwegian municipality numbers (kommunenummer, 4 digits) identifying where the burial takes place or where the death occurred.

## External systems and standards

- **Maskinporten**: A Norwegian national authentication service for machine-to-machine communication, operated by Digdir. DGM requires a valid Maskinporten JWT for all API requests. [Link](https://docs.digdir.no/docs/Maskinporten/)
- **Altinn**: Norway's digital platform for public services. DGM uses Altinn for petition signing forms and stakeholder communication. [Link](https://www.altinn.no/)
- **Altinn Events**: A publish/subscribe event system provided by Altinn. DGM publishes integration events to Altinn Events, and integrating systems subscribe to receive them via webhooks. [Link](https://docs.altinn.studio/events/)
- **CloudEvents**: An open specification for describing event data. All events from Altinn Events follow the CloudEvents format. [Link](https://cloudevents.io/)
- **Kartverket**: The Norwegian Mapping Authority. Provides the official list of municipality numbers (kommunenummer) used for location identifiers in DGM. [Link](https://www.kartverket.no/)
- **KA (Hovedorganisasjonen KA)**: The organization that owns the dataset of graveyards in Norway. Provides graveyard identifiers (SOSI standard) used in the DGM API. [Link](https://gravplass.net/)
- **SOSI**: A Norwegian standard for geographic information. Used for graveyard identifiers provided by KA.