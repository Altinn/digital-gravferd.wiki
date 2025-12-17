# DGM API v2 Integration Preview

This page aims to provide a clear overview of the current state and future direction of the DGM API. It is a direct consequence of the response to the meeting with system providers on 11th December 2025, where it became clear that a clearer communication and documentation strategy is needed going forward. This page serves as an overview of the current API landscape and upcoming changes.

The intended audience for this page is system providers for funeral homes, crematoriums, and graveyard authorities.

A summary of the following read:
- We're promoting a v2 to preview version in January 2026. It will become available in the swagger docs then.
- Funeral petitions will have some changes to it. 
- New documentation will be produced when v2-preview becomes stable as v2.

Please read the full documentation for details.

For convenience, here is the link to the [Swagger documentation](https://sfvt.apps.tt02.altinn.no/dgm/openapi/index.html) for the test environment. 

# Important context for integrations

The DGM system is currently in a transitional phase. The following sections will provide valuable information on the evolution of the DGM API and the future strategy for API development.

14th of May 2024 the initial system was deployed. It was built to handle only a subset of properties of the v0916 form. More specifically, the properties that were determined most important to get across to crematoriums and graveyard authorities were prioritized. These properties became the _responsibility statement_. 

The responsibility statement could be submitted via an Altinn form by a Norwegian citizen, or it could be submitted programmatically through an API. The remaining properties of v0916 had to be shipped to a separate endpoint and was transmitted as a PDF payload. The idea behind this approach was to take ownership of the prioritized properties of v0916, while gradually migrating the rest of the form properties to the API.

The piloting phase was very controlled, and developers attended test scenarios to monitor the system behavior and gather feedback for improvements.

While the PDF approach worked as intended for the piloting phase, it gave us time to plan and execute the transition to a fully API-based solution.

On the 16th of May 2025, the system was updated to support a structured data format for all v0916 properties, eliminating the need for PDF submissions. We often refer to this as "petition" or using the "petition endpoints". However, transitioning to these new endpoints would have no value if the systems that are critical in receiving and understanding this data were not ready to handle this new data flow and format. The parties that are critical in receiving the data are crematoriums and graveyard authorities. 

While waiting for the downstream consumer systems to get ready to consume the new structured data, the developers of DGM have worked on several improvements under the hood to prepare for future needs. These improvements intend to enhance auditability, integration integrity, and overall system resilience to support the new data flow.

# API Design and Evolution

When the first version of the API was designed, it was built assuming that the needs of crematoriums/graveyard authorities systems would drift apart from the needs of funeral home systems. This assumption provided the flexibility to evolve the API independently for each stakeholder group. However, as the system has matured, it has become clear that a more unified approach is needed to ensure consistency and reduce complexity for all parties involved.

In comes the new API versioning strategy.

With the release of the new petition endpoints, we saw an opportunity to restructure the API design and build in a versioning strategy, which was completely missing before.

All "duplicate" endpoints from the legacy API was consolidated into the new versioned structure. Most of the changes to the API design were merely renaming and reorganization to create a consistent and versioned interface. The only changes that were not just renaming and reorganization were the addition of the petition endpoints.

Unfortunately, we failed to mark the old endpoints as deprecated, which has caused confusion for some integrators who are still using the legacy API endpoints. We've now marked them deprecated for clarity, and we will keep marking endpoints as deprecated as they are phased out. 

The new API design is structured as `/dgm/api/{version}/{topic}`, where `{topic}` represents a specific area of the API, like `party` or `documents`. The legacy API endpoints were lifted into unified topics, and given version 1 (v1). 

It's become clear that we've failed to communicate this change effectively to our API users, and we apologize for any confusion this may have caused. Moving forward, we will ensure that all API changes are communicated clearly and in a timely manner to avoid similar issues. 

When we are working on changes to the API, we will deploy _preview_ versions of the next API version. All endpoints that are continued from the previous version will be lifted to the preview, and any changes will happen in the preview, while other versions will remain stable. 

Our intention is to build the API in a transparent manner, welcoming feedback and collaboration from the integrators to make it as robust and user-friendly as possible. 

Once the preview versions are stable and well-tested, we will promote them as a new version of the API. This will for instance look like `GET /dgm/api/v2-preview/{topic}` and be transformed into `GET /dgm/api/v2/{topic}` when promoted. Again, all endpoints from the previous version that will be continued will be available in the new version without any breaking changes. 

As we build new versions, we will include migration guides and change logs to highlight any breaking changes or significant updates.

# Version 2

Going forward, we're going to promote a version 2. First, it will be introduced in preview version until it is stable and ready for production use.

**Keep in mind**: Preview versions are unstable and subject to change without notice. For V2 preview, there likely will only be changes to the petition area of endpoints, and no breaking changes to other endpoints. With that said, the exact semantics of the URL for funeral petitions may be changed from what is documented in this preview. We will produce an updated documentation about the changes from v1 to v2 as v2 is becoming stable. 

The preview will be available at `/dgm/api/v2-preview/` and will include mostly all the endpoints from the current v1 API, and some changes.

## From version 1 to version 2

### Breaking changes from version 1 include

- Repurposing of the endpoint `GET /dgm/api/v1/funeral-petitions/:partyId`. This functionality will be moved to `GET /dgm/api/v2-preview/funeral-petitions/current/:partyId`. In place of the old endpoint, it'll be continued as a new endpoint with new functionality and a different response format. The endpoint will be repurposed as `GET /dgm/api/v2-preview/funeral-petitions/:submissionId`.
- `POST /dgm/api/v1/funeral-petitions` gets slightly changed behavior. You'll now be able to submit the full petition in one request, instead of first submitting the responsibility statement, then the rest of the petition in separate requests. An ID for the submission will also be returned on success. 

### New functionality

Petitions have been available under `/dgm/api/v1/funeral-petitions`, but we are making some changes. In v1, a funeral petition was POST-ed without any means of tracking, and the GET only allowed retrieving the current state of the funeral given a party ID.

In V2, we are introducing a layer of auditability to this process. Each POST-ed petition will return a submission ID, which can be used in subsequent requests.

The submission ID can be used to retrieve the petition that was created. This is why we want to repurpose `GET /dgm/api/v1/funeral-petitions/:partyId` as `GET /dgm/api/v2/funeral-petitions/:submissionId`. As mentioned in the section above, the current functionality of `GET /dgm/api/v1/funeral-petitions/:partyId` will be available at the new endpoint for backward compatibility.

We will also add endpoints for status and for confirming having read the petition.

The purpose of this is to enhance the integrity of data flow and give a foundation to know if data ended up where it was supposed to.

The preview of the funeral petition endpoints will become available in the swagger docs in January 2026 and will be included in the stable v2 release.


### Endpoints with no changes
- All endpoints under `/dgm/api/v1/party`
- All endpoints under `/dgm/api/v1/documents`
- All endpoints under `/dgm/api/v1/definitions`
- All endpoints under `/dgm/api/v1-preview/police-feed`
- All endpoints under `/dgm/api/v1/funeral-homes`
- All endpoints under `/dgm/api/v1/funeral-lookup`
- All endpoints under `/dgm/api/v1/test-utility`

These endpoints will simply become available as:
- `/dgm/api/v2-preview/party`
- `/dgm/api/v2-preview/documents`
- `/dgm/api/v2-preview/definitions`
- `/dgm/api/v2-preview/police-feed`
- `/dgm/api/v2-preview/funeral-homes`
- `/dgm/api/v2-preview/funeral-lookup`
- `/dgm/api/v2-preview/test-utility`

and later `v2-preview` will become `v2`.

### Deprecation notice

Deprecation of endpoints will be on an as-needed basis, and won't necessarily include a full version. We will issue a newsletter message about deprecation and address the deprecation in this wiki in time for migrations to be done.

That being said, we will try to deprecate and remove endpoints older than one version below the current latest stable version. Meaning v1 will be removed when v3 eventually is released. 

We'll come back with a log of deprecations for the API going forward.

### Timeline for migration

This is not finalized yet, and will be discussed in the meeting with the system providers early 2026. The endpoints for preview will be made available in January 2026, and the full v2 release will follow shortly after. 