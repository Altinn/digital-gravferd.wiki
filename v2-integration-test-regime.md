DGM is a central national integration hub for funerals in Norway. It serves end users in a sensitive life situation, and it is imperative that measures are taken to ensure integrity and resilience. A part of ensuring this is to closely follow up the integrators to ensure their systems implement the integrations according to the design intent, and that they verify that the integrations are trustworthy. This document aims to produce a testing regime that these integrators can use to self-verify that their systems have implemented the integration in accordance with the DGM API design intent and that it works as expected.

This testing regime doesn't exhaustively handle all edge cases or caveats, but focuses on the happy path and some common caveats. Edge cases and bugs are inherent in all software, and we are eagerly addressing these as they appear. Therefore it is important that integrators report bugs or unintended design problems that they face, enabling the DGM team to address these problems and solve these issues. Please use the [public github repository](https://github.com/Altinn/digital-gravferd/issues) to report issues, or contact [Aleks](mailto:aleks.gisvold@digdir.no). 

## Test cases
### Test case 1 - Handle incoming event and fetch petition
A next of kin communicates their intent for the funeral through either of two ways:
- A petition submitted by a funeral home/crematorium/graveyard authority is signed by the next of kin in Altinn
- The funeral responsibility form is submitted by the next of kin themselves in Altinn

When an intent from the next of kin is applied to the funeral in DGM, DGM emits an event `no.dgm.v2.funeral.updated`.

It is expected that integrators subscribe to the `no.dgm.v2.funeral.updated` signal and react when relevant. If one of the following conditions are true, it is expected that the integrator react to the event:
- Your customer is a graveyard authority and the municipality they operate in is present in the `graveyardAuthorities` property of the event data payload.
- Your customer is a crematorium and their organization number is present in the `crematoriumId` property of the event data payload.
- Your customer is a funeral home and their dgm actor ID is present in the `funeralHomeId` property of the event data payload.

The intention with this design is that the various relevant actors on a funeral are kept in sync with the intent of the next of kin throughout the process of the funeral.
In this test case, the system under test is verifying that it has a working event subscription, and that a petition is successfully fetched as a response to the `no.dgm.v2.funeral.updated` event.
#### Prerequisites
- An event subscription has been set up for either `dgm-external-graveyard-authority-events` or `dgm-external-funeral-home-events`.
- You have a maskinporten client with access to either `dgm:graveyardauthority` or `dgm:funeralhome` scopes.
#### Test steps
- [Find a funeral to test with in TT02](#find-a-funeral-to-test-with-in-tt02)
- [Log into Altinn in the TT02 environment](#log-into-altinn-in-the-tt02-environment)
- Go to the [funeral responsibility form in TT02](https://sfvt.apps.tt02.altinn.no/sfvt/dgm-ansvarlig)
- Fill out the form in a way that makes your customer a relevant actor on the funeral
	- Funeral homes can be explicitly picked in the funeral home picker
	- Graveyard authorities can explicitly be picked by choosing coffin or urn burial and selecting a municipality.
	- Cremtorium is derived internally, and cannot be selected here. Pick a urn burial municipality in the same municipality as the crematorium for high likelihood of hitting the correct crematorium.
- Submit the form
- An event should be received on your webhook. This may take around 2 minutes.
- Verify that your customer is present in one of the fields indicating relevant actors for the event. If not, terminate.
- The `submissionId` property of the event data payload is used to fetch the petition at `GET /dgm/api/v2/petitions/:submissionId` successfully
- The `submissionId` is used to confirm that the petition was read by calling `POST /dgm/api/v2/petitions/:submissionId/confirm` successfully

### Test case 2 - Make a next of kin responsible for the funeral
An untouched funeral doesn't have anyone responsible for it yet in DGM. DGM currently operates at the basis of first-come-first-serve for funeral responsibility. This means that the first next of kin that communicates their intent for the funeral to DGM, will become funeral responsible. _DGM does currently not support the change of funeral responsibility, but it will be supported in the future._

An intent from the next of kin can be submitted to DGM either via the funeral responsibility form in Altinn, or via signing a petition created by a party such as a funeral home. 

In DGM, a petition communicates an intent for the funeral. In order to make a next of kin the funeral responsible, a petition must thus be processed by DGM.
#### Prerequisites
- You have a maskinporten client with access to either `dgm:graveyardauthority` or `dgm:funeralhome` scopes.
#### Test steps
- [Find a funeral to test with in TT02](#find-a-funeral-to-test-with-in-tt02)
- Select a stakeholder and their stakeholder ID
- Compose a petition (only the `responsibility statement` part is required to become funeral responsible). Use the stakeholder ID from the previous step.
- Call `POST /dgm/api/v2/petitions` with the petition as JSON-payload. Fix any validation errors until successful
- [Log into Altinn in the TT02 environment](#log-into-altinn-in-the-tt02-environment)
- In the inbox there should be an envelope with instructions to go to signing. The arrival of this envelope may take a couple of minutes from the POST is successful
- Go to signing
- Go to the summary page and review the details
- Submit the signature instance
- (Under the hood, DGM processes this instance and emits an event about a funeral update, that can be consumed as in [Test case 1 - Handle incoming event and fetch petition](#test-case-1---handle-incoming-event-and-fetch-petition)).

### Test case 3 - Explicitly setting a crematorium
DGM will by default derive a crematorium when there is cremation, and it will base this derivation off of the city of residence of the deceased. To override this, a crematorium can be explicitly set in the petition.
#### Prerequisites
- You have a maskinporten client with access to either `dgm:graveyardauthority` or `dgm:funeralhome` scopes.
#### Test steps
- [Find a funeral to test with in TT02](#find-a-funeral-to-test-with-in-tt02)
- Select a stakeholder and their stakeholder ID
- Compose a petition (only the `responsibility statement` part dictates crematorium). Use the stakeholder ID from the previous step.
- Call `POST /dgm/api/v2/petitions` with the petition as JSON-payload. Fix any validation errors until successful
- [Log into Altinn in the TT02 environment](#log-into-altinn-in-the-tt02-environment)
- In the inbox there should be an envelope with instructions to go to signing. The arrival of this envelope may take a couple of minutes from the POST is successful
- Go to signing
- Go to the summary page and review the recipients derived at the bottom of the page. The crematorium you specified should be present in that list.
  ![Recipients list on the signing summary page, with the specified crematorium present](v2-integration-test-regime-receivers.png)

### Test case 4 - Add a samboer(or other stakeholder) to the funeral
DGM creates funerals automatically when Folkeregisteret emits events about a deceased person. Parents, children and eventual spouse or partner are added as stakeholders on the funeral by default. These are all the relations that Folkeregisteret resolves directly.

It's not abnormal that it is the samboer of the deceased that wants to take responsibility for the funeral, but they are not stakeholders for the funeral in DGM by default. To resolve this, DGM uses external actors such as funeral homes as a authoritative source of verification that someone is actually samboer to the deceased, and they are allowed to add the samboer as a stakeholder on the funeral. 

DGM also supports adding "others" as stakeholders, in cases where for instance a neighbour takes responsibility for the funeral. 

The purpose of adding a stakeholder to the funeral is so that you can commence with [Test case 2 - Make a next of kin responsible for the funeral](#test-case-2---make-a-next-of-kin-responsible-for-the-funeral), which requires a stakeholder ID. The stakeholder ID uniquely identifies the relationship between a deceased and a next of kin.
#### Prerequisites
- You have a maskinporten client with access to either `dgm:graveyardauthority` or `dgm:funeralhome` scopes.
#### Test steps
- [Find a funeral to test with in TT02](#find-a-funeral-to-test-with-in-tt02)
- [Find a person in Tenor](#find-a-person-in-tenor) that is not a stakeholder on the funeral
- Compose a stakeholder request with the deceased SSN, the tenor test person SSN, and the desired relationship between them.
- Post the request to `POST /dgm/api/v2/stakeholders`. The expected result is a GUID in response. This is the stakeholder ID.

The resulting stakeholder ID is used in flows like [Test case 2 - Make a next of kin responsible for the funeral](#test-case-2---make-a-next-of-kin-responsible-for-the-funeral).

### Test case 5 - Add contact details and address of stakeholder
DGM uses Folkeregisteret as source for address, and KRR as source for contact information like phone and email. However, it's proven useful to be able to supply an additional set of contact info and address on a stakeholder. For instance, the Folkeregisteret address may be outdated, but the funeral home knows the real address. They can then supply the stakeholder with this address so that the graveyard authority is able to correctly publish correspondence via mail when necessary.

In DGM, each stakeholder has two types of address and contact details: Folkeregisteret/KRR and Other. It is not possible to alter the Folkeregisteret/KRR entry on a stakeholder, but you can alter the Other entry.

#### Prerequisites
- You have a maskinporten client with access to either `dgm:graveyardauthority` or `dgm:funeralhome` scopes.
#### Test steps
- [Find a funeral to test with in TT02](#find-a-funeral-to-test-with-in-tt02)
- Pick a stakeholder and their stakeholder ID
- Post to `POST /dgm/api/v2/stakeholder/:stakeholderId/contact-details` successfully
- Verify that you see the contact details as intended using `GET /dgm/api/v2/stakeholder/:stakeholderId/contact-details`
- Post to `POST /dgm/api/v2/stakeholder/:stakeholderId/addresses` successfully
- Verify that you see the addresses as intended using `GET /dgm/api/v2/stakeholder/:stakeholderId/addresses`

### Test case 6 - Create funeral
DGM creates funerals automatically when Folkeregisteret emits events about a deceased person. However, this event only gets published when a doctor completes part 1 of elektronisk dødsmelding. In some situations, this may take too much time. In these situations, DGM preemptively support creation of funerals from API to unblock funeral homes and other parties.

When a funeral is created without the person being announced dead via elektronisk dødsmelding yet, DGM doesn't trust the data. Because of this, DGM awaits emitting any events on the funeral, and also doesn't notify other next of kins if someone takes responsibility for the funeral. Once the funeral is confirmed via Folkeregisteret, these blocks are released, and events and notifications are emitted as normal.

However, next of kins will be notified that they can log in and sign in Altinn whenever a petition is pushed to DGM for the funeral, regardless of it being confirmed or not. This means that for instance funeral homes will be allowed to start working on the funeral immidiately, but the data won't be shared to other parties via events until the funeral is confirmed in Folkeregisteret.
#### Prerequisites
- You have a maskinporten client with access to either `dgm:graveyardauthority` or `dgm:funeralhome` scopes.
#### Test steps
- [Find a person in Tenor](#find-a-person-in-tenor)  that has a relative
- Use `GET /dgm/api/v2/test-utility/funerals` to ensure that the person doesnt already have a funeral in DGM
- Do `POST /dgm/api/v2/funerals` to create the funeral
- Try to lookup the funeral using `POST /dgm/api/v2/funeral-lookup` using the relative's SSN from step 1 as input. The response should be the funeral for the person you created a funeral for.

### Test case 7 - Upload a declaration of responsibility to a stakeholder
A declaration is a document that is given by the deceased to another person, and it gives that person the highest level of priority when it comes to claiming responsibility for the funeral. "Forhåndserklæring" is the Norwegian term for this.

Having a declaration gives you the rights to claim responsibility for the funeral, but the rights does not have to be used if not wished for by the person who was issued the declaration by the deceased.

DGM supports uploading and downloading this declaration on the stakeholder that it was issued to, allowing relevant parties to know about it. Funeral homes are encouraged to ask the next of kins if they know about any responsibility declaration for the funeral, as it may directly impact who will be responsible for the funeral.
#### Prerequisites
- You have a maskinporten client with access to either `dgm:graveyardauthority` or `dgm:funeralhome` scopes.
#### Test steps
- [Find a funeral to test with in TT02](#find-a-funeral-to-test-with-in-tt02)
- Pick a stakeholder and their stakeholder ID
- Post a PDF to `POST /dgm/api/v2/stakeholder/:stakeholderId/declaration` successfully
- Verify that you can download the declaration via `GET /dgm/api/v2/stakeholder/:stakeholderId/declaration`*

\*It's worth noting that the files are virus scanned, and even though this should happen almost instantly, it is an asynchronous process, and it may take a minute.
### Test case 8 - Upload ash scattering permits to a stakeholder
When the person is cremated, the funeral responsible may decide what to do with the ashes. In some cases, they decide to scatter the ashes in the nature. In these cases, the funeral responsible needs a permit to do so in order for the crematorium to hand out the urn from the crematorium.

DGM supports uploading, listing all, and downloading ash scattering permits. A permit is only valid for one county, so the endpoints are built around being able to upload zero-to-many permits. By uploading an ash scattering permit, the process may become simpler for the crematorium in order to hand out the urn of ashes.
#### Prerequisites
- You have a maskinporten client with access to either `dgm:graveyardauthority` or `dgm:funeralhome` scopes.
#### Test steps
- [Find a funeral to test with in TT02](#find-a-funeral-to-test-with-in-tt02)
- Pick a stakeholder and their stakeholder ID
- Post a PDF to `POST /dgm/api/v2/stakeholder/:stakeholderId/ash-scattering-permits` successfully
- Verify that the permit is present in the list of permits on the stakeholder at `POST /dgm/api/v2/stakeholder/:stakeholderId/ash-scattering-permits`*
- Verify that you can download the declaration via `GET /dgm/api/v2/stakeholder/:stakeholderId/ash-scattering-permits/:permitId`*

\*It's worth noting that the files are virus scanned, and even though this should happen almost instantly, it is an asynchronous process, and it may take a minute.

### Test case 9.1.1 - Submit a petition - The funeral responsible will be responsible for a new grave
When submitting a petition, you do so for the funeral responsible via the stakeholder ID. When it comes to the `petition.grave`, it can be either a `newGrave` or an `existingGrave`. When the petition specifies a new grave, you'll need to specify who will be responsible for that grave. That is done by setting the `graveResponsibleSsn`. This may be either the funeral responsible themselves, or someone else entirely. 

In this test case, the funeral responsible themselves will be responsible for the new grave.

The data object for a new grave has the following fields:
- graveResponsibleSsn
- graveyardId
- graveTypeCode
- graveTypeAttributes

[Read more about these in the Wiki.](https://github.com/Altinn/digital-gravferd/wiki/v2-integration-guides-petition#illustrative-example-non-authoritative)

You'll find the graveTypeCode via the `GET: dgm/api/v2/definitions/grave-types`. These are rotated based on domain changes. 
#### Prerequisites
- You have a maskinporten client with access to either `dgm:graveyardauthority` or `dgm:funeralhome` scopes.
#### Test steps
- [Find a funeral to test with in TT02](#find-a-funeral-to-test-with-in-tt02)
- Select a stakeholder and their stakeholder ID and SSN
- Compose a petition. Use the stakeholder ID from the previous step. Fill out both a `responsibilityStatement` and a `grave`. You may use the integration wiki as reference for composing the [petition](https://github.com/Altinn/digital-gravferd/wiki/v2-integration-guides-petition#how-to-build-the-petition), but here's an example:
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
	                "graveResponsibleSsn": "21833148955" // this is the ssn of the stakeholder specified in the top.
	            }
	        }
	        // rites omitted in this test case
	    }
	}
	```
- Call `POST /dgm/api/v2/petitions` with the petition as JSON-payload. Fix any validation errors until successful
- [Log into Altinn in the TT02 environment](#log-into-altinn-in-the-tt02-environment)
- In the inbox there should be an envelope with instructions to go to signing. The arrival of this envelope may take a couple of minutes from the POST is successful
- Go to signing
- Go to the summary page and review the details. Grave details are not present in this summary at the time of writing.
- Submit the signature instance
- (Under the hood, DGM processes this instance and emits an event about a funeral update, that can be consumed as in [Test case 1 - Handle incoming event and fetch petition](#test-case-1---handle-incoming-event-and-fetch-petition)).
- Consume the incoming event and fetch the petition
- Validate that the petition has a grave where the funeral responsible is also the grave responsible
### Test case 9.1.2 - Submit a petition - The funeral responsible will use a grave they are already responsible for
When submitting a petition, you do so for the funeral responsible via the stakeholder ID. When it comes to the `petition.grave`, it can be either a `newGrave` or an `existingGrave`. When the petition specifies an existing grave, you'll need to specify who is responsible for that grave today. That is done by setting the `graveResponsibleSsn`. This may be either the funeral responsible themselves, or someone else entirely. 

In this test case, the funeral responsible themselves will be responsible for the new grave.

The data object for an existing grave has the following fields:
- graveResponsibleSsn
- graveResponsibleEmail
- graveResponsiblePhone
- graveyardId
- graveReference
- lastBuriedPersonName
- lastBurialYear

[Read more about these in the Wiki.](https://github.com/Altinn/digital-gravferd/wiki/v2-integration-guides-petition#illustrative-example-non-authoritative)
#### Prerequisites
- You have a maskinporten client with access to either `dgm:graveyardauthority` or `dgm:funeralhome` scopes.
#### Test steps
- [Find a funeral to test with in TT02](#find-a-funeral-to-test-with-in-tt02)
- Select a stakeholder and their stakeholder ID and SSN
- Compose a petition. Use the stakeholder ID from the previous step. Fill out both a `responsibilityStatement` and a `grave`. You may use the integration wiki as reference for composing the [petition](https://github.com/Altinn/digital-gravferd/wiki/v2-integration-guides-petition#how-to-build-the-petition), but here's an example:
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
	            "existingGrave": {
			        "graveyardId": "cd58cdc2-2601-439d-b45f-8444db886bdd",
			        "graveReference": "A-1-23",
			        "graveResponsibleSsn": "21833148955",
			        "lastBuriedPersonName": "Ola Nordmann",
			        "lastBurialYear": "2015"
			    }
	        }
	        // rites omitted in this test case
	    }
	}
	```
- Call `POST /dgm/api/v2/petitions` with the petition as JSON-payload. Fix any validation errors until successful
- [Log into Altinn in the TT02 environment](#log-into-altinn-in-the-tt02-environment)
- In the inbox there should be an envelope with instructions to go to signing. The arrival of this envelope may take a couple of minutes from the POST is successful
- Go to signing
- Go to the summary page and review the details. Grave details are not present in this summary at the time of writing.
- Submit the signature instance
- (Under the hood, DGM processes this instance and emits an event about a funeral update, that can be consumed as in [Test case 1 - Handle incoming event and fetch petition](#test-case-1---handle-incoming-event-and-fetch-petition)).
- Consume the incoming event and fetch the petition
- Validate that the petition has a grave where the funeral responsible is also the grave responsible

### Test case 9.1.3 - Submit a petition - The funeral responsible will use a grave someone else is responsible for
When submitting a petition, you do so for the funeral responsible via the stakeholder ID. When it comes to the `petition.grave`, it can be either a `newGrave` or an `existingGrave`. When the petition specifies an existing grave, you'll need to specify who is responsible for that grave today. That is done by setting the `graveResponsibleSsn`. This may be either the funeral responsible themselves, or someone else entirely. 

In this test case, the someone other than the funeral responsible is already responsible for the existing grave.

The data object for an existing grave has the following fields:
- graveResponsibleSsn
- graveResponsibleEmail
- graveResponsiblePhone
- graveyardId
- graveReference
- lastBuriedPersonName
- lastBurialYear

[Read more about these in the Wiki.](https://github.com/Altinn/digital-gravferd/wiki/v2-integration-guides-petition#illustrative-example-non-authoritative)
#### Prerequisites
- You have a maskinporten client with access to either `dgm:graveyardauthority` or `dgm:funeralhome` scopes.
#### Test steps
- [Find a funeral to test with in TT02](#find-a-funeral-to-test-with-in-tt02)
- Select a stakeholder and their stakeholder ID
- [Find a person in Tenor](#find-a-person-in-tenor) that is not the stakeholder from the step above. Keep their SSN. We will use them as the grave responsible for the existing grave.
- Compose a petition. Use the stakeholder ID from the previous step. Fill out both a `responsibilityStatement` and a `grave`. You may use the integration wiki as reference for composing the [petition](https://github.com/Altinn/digital-gravferd/wiki/v2-integration-guides-petition#how-to-build-the-petition), but here's an example:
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
	            "existingGrave": {
			        "graveyardId": "cd58cdc2-2601-439d-b45f-8444db886bdd",
			        "graveReference": "A-1-23",
			        "graveResponsibleSsn": "09888298336", // The person from Tenor
			        "lastBuriedPersonName": "Ola Nordmann",
			        "lastBurialYear": "2015"
			    }
	        }
	        // rites omitted in this test case
	    }
	}
	```
- Call `POST /dgm/api/v2/petitions` with the petition as JSON-payload. Fix any validation errors until successful
- [Log into Altinn in the TT02 environment](#log-into-altinn-in-the-tt02-environment)
- In the inbox there should be an envelope with instructions to go to signing. The arrival of this envelope may take a couple of minutes from the POST is successful
- Go to signing
- Go to the summary page and review the details. Grave details are not present in this summary at the time of writing.
- Submit the signature instance
- (Under the hood, DGM processes this instance and emits an event about a funeral update, that can be consumed as in [Test case 1 - Handle incoming event and fetch petition](#test-case-1---handle-incoming-event-and-fetch-petition)).
- Consume the incoming event and fetch the petition
- Validate that the petition has a grave where the Tenor person is also the grave responsible
### Test case 9.1.4 - Submit a petition - Someone other than the funeral responsible will be responsible for a new grave
When submitting a petition, you do so for the funeral responsible via the stakeholder ID. When it comes to the `petition.grave`, it can be either a `newGrave` or an `existingGrave`. When the petition specifies a new grave, you'll need to specify who will be responsible for that grave. That is done by setting the `graveResponsibleSsn`. This may be either the funeral responsible themselves, or someone else entirely. 

In this test case, the someone other than the funeral responsible will be responsible for the new grave.

The data object for a new grave has the following fields:
- graveResponsibleSsn
- graveyardId
- graveTypeCode
- graveTypeAttributes

[Read more about these in the Wiki.](https://github.com/Altinn/digital-gravferd/wiki/v2-integration-guides-petition#illustrative-example-non-authoritative)

You'll find the graveTypeCode via the `GET: dgm/api/v2/definitions/grave-types`. These are rotated based on domain changes. 
#### Prerequisites
- You have a maskinporten client with access to either `dgm:graveyardauthority` or `dgm:funeralhome` scopes.
#### Test steps
- [Find a funeral to test with in TT02](#find-a-funeral-to-test-with-in-tt02)
- Select a stakeholder and their stakeholder ID
- [Find a person in Tenor](#find-a-person-in-tenor) that is not the stakeholder from the step above. Keep their SSN. They will be the grave responsible.
- Compose a petition. Use the stakeholder ID from the previous step. Fill out both a `responsibilityStatement` and a `grave`. You may use the integration wiki as reference for composing the [petition](https://github.com/Altinn/digital-gravferd/wiki/v2-integration-guides-petition#how-to-build-the-petition), but here's an example:
	```json
	  {
	    "stakeholderId": "6EB51D2F-D2B8-4C72-B6BD-FCB0CA56E609", // ID of the stakeholder that is funeral responsible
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
	                "graveResponsibleSsn": "09888298336" // this is the ssn from the person found in Tenor
	            }
	        }
	        // rites omitted in this test case
	    }
	}
	```
- Call `POST /dgm/api/v2/petitions` with the petition as JSON-payload. Fix any validation errors until successful
- [Log into Altinn in the TT02 environment](#log-into-altinn-in-the-tt02-environment) as the funeral responsible
- In the inbox there should be an envelope with instructions to go to signing. The arrival of this envelope may take a couple of minutes from the POST is successful
- Go to signing
- Go to the summary page and review the details. Grave details are not present in this summary at the time of writing.
- Submit the signature instance
- (Under the hood, DGM processes this instance and emits an event about a funeral update, that can be consumed as in [Test case 1 - Handle incoming event and fetch petition](#test-case-1---handle-incoming-event-and-fetch-petition)).
- Consume the incoming event and fetch the petition
- Validate that the petition has a grave where the person from Tenor is the grave responsible.

> [!NOTE]
> In v2.1+, graveyard authorities are likely to receive a new API operation that enables them to gather consent from the person who will be grave responsible.  

### Test case 9.2.1 - Submit a petition - Select rites for the funeral
When you are sending a petition, you are conveying the intention of the funeral responsible. That intention controls how the funeral will be conducted (i.e. cremation or not, burial or not, etc), grave details, and what rites the funeral responsible wants for the funerals.

What is a rite? A ceremony or event performed during the funeral. Each rite describes what will happen (type code), when (timestamp), and where (location name). A petition can contain multiple rites.

In this test case, we will submit what rites the funeral responsible wants for the funeral. 

You'll find the riteTypeCode via the `GET: dgm/api/v2/definitions/rite-types`. These are rotated based on domain changes. 
#### Prerequisites
- You have a maskinporten client with access to either `dgm:graveyardauthority` or `dgm:funeralhome` scopes.
#### Test steps
- [Find a funeral to test with in TT02](#find-a-funeral-to-test-with-in-tt02)
- Select a stakeholder and their stakeholder ID
- Compose a petition. Use the stakeholder ID from the previous step. Fill out both a `responsibilityStatement` and a `rite`. You may use the integration wiki as reference for composing the [petition](https://github.com/Altinn/digital-gravferd/wiki/v2-integration-guides-petition#how-to-build-the-petition), but here's an example:
	```json
	  {
	    "stakeholderId": "6EB51D2F-D2B8-4C72-B6BD-FCB0CA56E609", // ID of the stakeholder that is funeral responsible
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
	        "rites": [
	            {
	                "riteTypeCode": "COFFIN_BURIAL",
	                "location": {
	                    "name": "Vestby Kirke"
	                },
	                "timestamp": "2026-01-05T12:00:00+01:00"
	            }
	        ]
	        // grave is omitted in this test case
	    }
	}
	```
- Call `POST /dgm/api/v2/petitions` with the petition as JSON-payload. Fix any validation errors until successful
- [Log into Altinn in the TT02 environment](#log-into-altinn-in-the-tt02-environment) as the funeral responsible
- In the inbox there should be an envelope with instructions to go to signing. The arrival of this envelope may take a couple of minutes from the POST is successful
- Go to signing
- Go to the summary page and review the details. Grave details are not present in this summary at the time of writing.
- Submit the signature instance
- (Under the hood, DGM processes this instance and emits an event about a funeral update, that can be consumed as in [Test case 1 - Handle incoming event and fetch petition](#test-case-1---handle-incoming-event-and-fetch-petition)).
- Consume the incoming event and fetch the petition
- Validate that the petition has the specified rites you provided.

> [!IMPORTANT]
> A petition communicates the intent of the funeral responsible. The rites are part of this intent, and are to be treated as an intent, and not as bookings. Nothing is booked when rites are submitted. Booking locations for specific rites happens outside DGM. DGM only communicates between parties what the funeral responsible intends

## General steps

### Find a funeral to test with in TT02

#### Prerequisites
- You have a maskinporten client with access to either `dgm:graveyardauthority` or `dgm:funeralhome` scopes.
#### Steps
- Query `GET /dgm/api/v2-draft/test-utility/funerals?minimumParties=1&hasResponsible=false` to find funerals without a funeral responsible that has at least one next of kin.

### Log into Altinn in the TT02 environment

#### Step 1
Go to tt02.altinn.no and click on "TestID"
![ID-porten login page on tt02.altinn.no with the TestID option](v2-integration-test-regime-idporten.png)

#### Step 2
Paste in the SSN of the test person in `personidentifikator (syntetisk)`. This must be a person from [Tenor test data set](https://testdata.skatteetaten.no/web/testnorge/soek/freg). All stakeholders and deceased in DGM exists as persons in Tenor.
![TestID form for entering the synthetic personidentifikator](v2-integration-test-regime-testid.png)


### Find a person in Tenor
- [Visit Tenor](https://testdata.skatteetaten.no/web/testnorge/soek/freg)
- Log in
- Find a person that you want to use that matches your specific conditions
  ![Tenor test data search for finding a person](v2-integration-test-regime-tenor.png)