# Guide: Overview

> **IMPORTANT**: This page is still under development. Changes may be done.

This page aims to highlight how a typical funeral is moved through DGM from start to end, with pointers to specific guides for more details. It describes how a funeral process works in general, and how DGM supports it.

## When someone dies

A funeral process lasts from the moment a person dies, until the coffin/urn is buried, or the ashes scattered. When a person dies in Norway, an electronic death certificate is issued by doctors to declare the person as dead. The person is then updated in Folkeregisteret as deceased. Folkeregisteret exposes events that can be consumed by systems, and thus a system can be notified when a person dies.

This usually marks the start of the process in DGM;
- A person dies,
- a doctor issues the death certificate, 
- and Folkeregisteret is updated. 
- DGM is notified of the death, and creates a `funeral` internally. 

A `funeral` initially contains information about who the deceased was, and what relatives they have in Folkeregisteret*. A `funeral` remains idle in DGM until a party begins managing the funeral. 

> In some cases, the time it takes from a person dies until the electronic death certificate is issued, can be quite long. This means that DGM might not be notified of the death until a funeral home or bereaved wants to start the process. For this purpose, DGM has API support for creating funerals manually. This behaves slightly different than a funeral confirmed with the electronic death certificate. Read more about this in the guide about [creating a funeral](v2-integration-guides-createfuneral).

## Becoming responsible for the funeral

An important part of the funeral process is that someone becomes responsible for the funeral. This is normally a family member. Only one person can be responsible for the funeral. To be responsible for a funeral means you are economically responsible for the funeral, and that you make decisions about the funeral. This is a right that the bereaved have.

There are primarily two ways that gives a person rights to become responsible for a funeral. Either by being related to the deceasd, or by being appointed by a written declaration. If nobody takes responsibility for the funeral, the municipality where the deceased lived will take responsibility for the funeral.

> You can learn more about funeral responsibility by visiting the [DGM project site](https://prosjekt.statsforvalteren.no/nb/gravferd/ta-ansvar-for-gravferden/). This is general information about the topic, and not integation specific.

Depending on what relation a bereaved has to the deceased, they may have more or less right than others to claim responsibility for the funeral. It follows the following order:

1. Writtten declaration
2. Spouse/partner or cohabitant
3. Children
4. Parents
5. ...

[Here](https://lovdata.no/lov/1996-06-07-32/§9) is a link to the law that defines this order.

This order encompasses the relations that are available as relations on a person in Folkeregisteret, with an exception of cohabitants. Cohabitants are a special case because there is not official data about cohabitants, so DGM uses external actors(funeral homes/crematoriums/graveyard authorities) as an authorative source for this information. Read more about this in the [guide about adding a stakeholder](v2-integration-guides-addstakeholder).

> The bereaved that are initialized with the funeral are called "stakeholders" in the DGM integration. A stakeholder is a unique relationship between a person and a funeral. The same person would be a different stakeholder for each funeral they are associated with.

In DGM, a `stakeholder` can take responsibility for a funeral in two ways:
- Submit the funeral responsibility form in Altinn
- Engage a funeral home that has a system with DGM integration.**

The **funeral responsibility form in Altinn** is a form in Altinn that can be submitted by stakeholders to take responsibility for a funeral. The stakeholder will have to check that they agree on becoming responsible for the funeral, and then decide if the deceased should be cremated, what to do with the ashes, where to bury coffin or urn, etc. The form also includes a funeral home search where funeral home listings are searchable and can be selected. In the end, the stakeholder submits this form.

In practice, the Altinn form can be the first touchpoint for the bereaved. It can be presented to them at the hospital shortly after the death. This means a stakeholder may take responsibility for the funeral and select a funeral home before the funeral home is even aware of the case. When the Altinn form is submitted, it results in a responsibility statement — without grave or rites data. DGM processes this like any other submission: it is applied to the funeral, and an integration event is emitted. For funeral home systems, this event effectively serves as an incoming order — the stakeholder has chosen them and taken responsibility for the funeral.

When **engaging a funeral home**, the funeral home can prepare the data that otherwise the stakeholder would have to fill out in Altinn manually. We call this a `petition`. When the `petition` is ready, the funeral home can submit it to DGM, which will present the responsibility statement to the stakeholder for signature in Altinn. The stakeholder then has a chance to review the responsibility statement and sign it.

> Currently, only the responsibility statement is presented to the stakeholder for signing in Altinn. The grave and rites data that may also be part of the petition are applied to the funeral once the responsibility statement is signed. This follows the same pattern as the v-0916 form in v1, where signing the responsibility statement was sufficient for the rest of the form to be accepted.

> DGM uses the term `petition`. This is taken directly from the role of the v-0916 form that is used outside of DGM. V-0916 is a petition for burial and/or cremation. A petition contains information about responsibility, the "shape" of the funeral, graves, and rites. The outcome of the signed v-0916 form is funeral responsibility and decisions about the funeral. Likewise, a `petition` in DGM results in the same outcome internally in DGM.

When a responsibility form gets submitted, or a `petition` gets signed, both result in the same thing internally in DGM. A `submission`. A `submission` is something that enters the ingestion pipeline of DGM to be processed and eventually is applied to the funeral. When it is applied, DGM emits an integration event about the updated funeral. Systems integrating with DGM can then react to this event.

Read more about `petition` in the [guide about petitions](v2-integration-guides-petition).

## The Flow of Data

Up until now, we've went through what happens when a person dies up until the point that someone takes responsibility for the funeral. Now, we'll go into how the data flows between the actors that are involved in the funeral. Namely, funeral home, crematorium, graveyard authority, and the stakeholder themselves.

When the funeral is created, it is idle in DGM. At this point, no stakeholder or relevant party has received anything from DGM. This is the initial state of the funeral, and it lives in DGM.

```mermaid
flowchart LR
    A[Person dies]
    B[Electronic death certificate issued]
    C[Folkeregisteret updates]
    D[DGM receives update from Folkeregisteret]
    E[Funeral is created in DGM]

    A --> B
    B --> C
    C --> D
    D --> E
```

What typically happens next is that the stakeholder engages a funeral home**. And in order for the funeral home to be able to post data to DGM on behalf of the stakeholder, their system must know how to identify the stakeholder in DGM. For this purpose, the funeral home can do a lookup in DGM to find the funerals that a person is stakeholder on. The funeral entries returned from the lookup will contain the ID of the stakeholder among with other properties that aim to help the funeral home identify the correct funeral. With the stakeholder ID, the funeral home system has what it needs from DGM, and the funeral home agent can use their system to setup the petition that will be submitted to DGM.

When the petition is submitted, the stakeholder will receive a notification on SMS that they have a responsibility statement to sign in Altinn, and are encouraged to sign into Altinn to find this in their Altinn Inbox. From the inbox, they can open the responsibility statement, review it, and sign it if they agree that it conveys their intent.

After the stakeholder signs the responsibility statement, DGM will ingest the full petition data (including grave and rites) and apply it to the funeral internally. In regards to flow of data, this will result in two things:
- An integration event is emitted, indicating that a funeral has been updated.
- An SMS is sent to the other stakeholders that they have an important Altinn message about a funeral. When they log into Altinn, their inbox will have a message with more details about who has taken responsibility for the funeral, and what decisions have been made. They are also informed that if they disagree with this, they can contact the graveyard authority.

```mermaid
sequenceDiagram
    participant Stakeholder
    participant FuneralHome as Funeral Home System
    participant DGM
    participant AltinnEvents as Altinn Events
    participant Altinn
    participant OtherStakeholders as Other Stakeholders
    
    Note over DGM: Funeral exists in DGM (idle state)
    
    Stakeholder->>FuneralHome: Engages funeral home
    FuneralHome->>DGM: Lookup funeral by stakeholder SSN
    DGM-->>FuneralHome: Returns funeral with stakeholder ID
    
    Note over FuneralHome: Funeral home agent prepares petition
    
    FuneralHome->>DGM: Submit petition
    DGM->>Altinn: Create responsibility statement signing instance
    DGM->>Stakeholder: Send SMS notification
    
    Stakeholder->>Altinn: Login to Altinn Inbox
    Stakeholder->>Altinn: Review and sign responsibility statement
    
    Altinn->>DGM: Responsibility statement signed
    
    Note over DGM: Ingest and apply data to funeral
    
    DGM->>AltinnEvents: Publish integration event: Funeral updated
    AltinnEvents->>FuneralHome: Deliver event to subscriber
    
    DGM->>OtherStakeholders: Send SMS notification
    
    OtherStakeholders->>Altinn: Login to view message
    Note over OtherStakeholders: Informed about responsibility<br/>and decisions made
```

In the sequence diagram above, conceptually, the funeral home could be a crematorium or graveyard authority as well. The flow would be the same.

The way DGM is intended to be used, the systems that integrate with DGM should have a subscription to events and receive the integration event. DGM intends for the systems to determine, based on the data property of the event if the event is relevant for any of their customers. When relevant for their customers, DGM intends for the systems to fetch the submission that triggered the event, and make it available for their customers. Relevant parties for such an integration event is typically the funeral home themselves, a graveyard authority, and potentially a crematorium. 

It is expected that the system providers are able to listen to events, fetch data, but also write data back to DGM. What may happen is that a funeral home submits a petition indicating a cremation. And at a later time, it may become appearant that the stakeholder does not wish for a cremation after all. This change may come from the funeral home, or the graveyard authority/crematorium. All parties should be able to update the funeral so that all parties stay in sync with what is the current state.

All petitions submitted to DGM must go through a signing process before being applied to the funeral. Everytime a petition is posted, the stakeholder receives another notification via SMS, and a new responsibility statement signing instance in their Altinn Inbox. We encourge a usage pattern that doesn't allow the funeral home to accidentally post a petition multiple times, as this will create unnecessary noise for the stakeholder.

Because the flow of data is bi-directional and multi-party, DGM is designed to receive read confirmations from the systems integrating with DGM. These confirmations are explicit, and must be implemented explicitly. Read confirmations are imperative to achieve integrity that no bereaved are left in a situation where no party follows up the process.

```mermaid
sequenceDiagram
    participant DGM
    participant FH as Funeral Home System
    participant Crem as Crematorium System
    participant GA as Graveyard Authority System
    participant Stakeholder
    participant Altinn
    
    Note over DGM: Funeral updated (e.g., responsibility statement signed)
    
    DGM->>FH: Integration event: Funeral updated
    DGM->>Crem: Integration event: Funeral updated
    DGM->>GA: Integration event: Funeral updated
    
    par Systems fetch submission data
        FH->>DGM: GET submission
        DGM-->>FH: Submission data
        FH->>DGM: POST read confirmation
    and
        Crem->>DGM: GET submission
        DGM-->>Crem: Submission data
        Crem->>DGM: POST read confirmation
    and
        GA->>DGM: GET submission
        DGM-->>GA: Submission data
        GA->>DGM: POST read confirmation
    end
    
    Note over FH,GA: Systems make data available to their customers
    
    Note over GA: Later: Change needed<br/>(e.g., no cremation after all)
    
    GA->>DGM: Submit updated petition
    DGM->>Altinn: Create petition signing instance
    DGM->>Stakeholder: Send SMS notification
    
    Stakeholder->>Altinn: Review and sign updated responsibility statement
    Altinn->>DGM: Responsibility statement signed
    
    Note over DGM: Apply changes to funeral
    
    DGM->>FH: Integration event: Funeral updated
    DGM->>Crem: Integration event: Funeral updated
    DGM->>GA: Integration event: Funeral updated
    
    Note over FH,GA: Cycle repeats - all parties stay in sync
```

It may be useful to look at DGM as a hub of information that the parties are connected to, ensuring everyone is on the same version. Without this synchronization, there is a risk that parties are working with outdated information or not receiving important informations they should know about.

```mermaid
graph TB
    DGM[("DGM")]
    
    FH["Funeral Home"]
    Crem["Crematorium"]
    GA["Graveyard Authority"]
    Stakeholders["Stakeholders"]
    
    FH <--> DGM
    Crem <--> DGM
    GA <--> DGM
    Stakeholders <--> DGM
```

## Grave Consent

When a petition includes grave data, DGM may initiate a **separate consent flow** for the grave responsible. This happens when the person designated as grave responsible is someone different from both the funeral responsible and the deceased. In such cases, DGM collects the grave responsible's explicit consent before proceeding.

There are two scenarios:
- **New grave**: The grave responsible must consent to becoming responsible for a new grave.
- **Existing grave**: The grave responsible must consent to the funeral responsible using their existing grave for the burial.

This consent flow is entirely separate from the petition signing. It targets a different person (the grave responsible, not the funeral responsible) and uses a different Altinn app. The grave responsible can find and approve the consent in their Altinn inbox.

```mermaid
sequenceDiagram
    participant FH as Funeral Home System
    participant DGM
    participant Altinn
    participant Stakeholder as Funeral Responsible
    participant GR as Grave Responsible

    FH->>DGM: Submit petition (with grave data)
    DGM->>Altinn: Create responsibility statement signing instance
    DGM->>Stakeholder: SMS notification

    Stakeholder->>Altinn: Sign responsibility statement

    Note over DGM: Petition applied to funeral

    alt Grave responsible ≠ Funeral responsible
        DGM->>Altinn: Create grave consent instance
        GR->>Altinn: Review and approve consent
        Altinn->>DGM: Consent approved
    end
```

DGM automatically deduplicates consent requests — if the grave data has not changed since the last consent, no new consent instance will be created. This means that resubmitting a petition with the same grave data will not create unnecessary noise for the grave responsible.

> Grave consent status is currently not exposed via the API, but may be added to the funeral state endpoint (`GET /dgm/api/v2/funerals/{funeralId}`) in the future.

Read more about grave data in the [petition guide](v2-integration-guides-petition#grave).

## Stakeholder Contact Information

DGM is inherently limited by the data available via Folkeregisteret and Kontakt- og reservasjonsregisteret (KRR). This means that the contact information(including address) of a stakeholder may not be up-to-date or complete. This can be an issue for communication and logistics.

Based on feedback from funeral homes and graveyard authorities, we've added a feature that allows system providers to update an additional contact details and address on stakeholders. The purpose of this is to enrich the information available to the parties, so that invoices, logistics and communications is based on the most up-to-date information.

> When DGM sends SMS' to stakeholders, it uses the contact information that was collected from KRR as the stakeholder submitted the form or signed the petition, regardless of the additionally added information from your systems.

Read more about updating contact details and address on a stakeholder in this [guide](v2-integration-guides-contactdetails).

## Other

There are two worthy mentions that have not been addressed in the other sections. Please read these too for more details. They are also available via the sidebar.

- [Uploading ash scattering permits](v2-integration-guides-ashscatteringpermit): A guide for how to upload ash scattering permits, and how to consume them.
- [Uploading declarations](v2-integration-guides-declaration): A guide for how to upload declarations, and how to consume them.

## Remarks

- DGM currently does not support changing who is responsible for a funeral after the initial responsibility has been claimed. [Issue 120](https://github.com/Altinn/digital-gravferd/issues/120) tracks this functionality.

--- 

_\*Folkeregisteret only has data about relations including: spouse/partner, children and parents._  

_\*\*Funeral homes, crematoriums or graveyard authorities can all help the bereaved with becoming responsible for the funeral when they have a system with a DGM integration. Funeral home is used as example because it is the most common external actor to help the bereaved with this process._. 