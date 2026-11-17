# Authentication

> **IMPORTANT**: This page is stable for DGM v2.0 and the future v2.1 release. Changes might be might in the future.

This page describes how to authenticate with the DGM API. For information about authorization, please refer to the [authorization](v2-integration-authorization) page.

A prerequisite for authenticating with DGM is that your organization is enrolled with Maskinporten. Please refer to the instructions written by Digdir [here](https://samarbeid.digdir.no/maskinporten/konsument/119).

## DGM API

The DGM API is protected by Maskinporten. Every request must include a valid JWT and the `dgm-actor-id` header. The JWT is issued by Maskinporten and contains the necessary claims for authentication and authorization. The `dgm-actor-id` header identifies the customer (crematorium, graveyard authority, or funeral home) that is making the request.

Read the following sections for more information.

### JWT token

A JSON Web Token (JWT) is a self-contained token that contains information about the client and the permissions it has. It is signed by a key that is trusted by the DGM API, ensuring that the token is valid and has not been tampered with. The token is included in the `Authorization` header as a Bearer token.

This section explains the prerequisites and how to generate a JWT token from Maskinporten to use with the DGM API.

#### Prerequisites

The following prerequisites must be met to successfully generate a JWT token to use with the DGM API:
- Your organization has access to Maskinporten.
- Access to the correct scope for your business case.

The valid JWT-token must include the relevant scope for your business case. Currently, there are two scopes: `dgm:funeralhome` and `dgm:graveyardauthority`.

| Scope | Description |
| -- | -- |
| `dgm:funeralhome` | Used for funeral homes |
| `dgm:graveyardauthority` | Used for graveyard authorities and crematoriums |

To get access to the scope you need, please reach out to dgm@statsforvalteren.no.

#### Generating a JWT token

Digdir has a guide for how you use Maskinporten as an API consumer. Please read this [here](https://docs.digdir.no/docs/Maskinporten/maskinporten_guide_apikonsument).

The token must be included in the `Authorization` header as a Bearer token.

| Header | Value |
| -- | -- |
| Authorization | `Bearer <token>` |

There exists client libraries for Maskinporten. For instance, Altinn has a .NET library available [here](https://github.com/Altinn/altinn-apiclient-maskinporten).

In general terms, it works like this:
1. Create a client in Samarbeidsportalen (portal for Maskinporten)
2. Configure the client with the correct scope
3. Upload a public key from an asymmetric key-pair to Maskinporten
4. Create a JWT token with the correct scope. Sign it with your private key from the key-pair.
5. Send it to Maskinporten. Maskinporten uses the public key to verify the signature and issues an access token.
6. You use the access token to authenticate with the DGM API.

### What is a DGM Actor ID?

A DGM Actor ID is a unique identifier that is used to identify an actor (crematorium, graveyard authority, or funeral home) in the DGM system. It is used for both authorization and auditing purposes. 

| Header | Description |
| -- | -- |
| `dgm-actor-id` | The DGM Actor ID of the actor you are acting on behalf of |

Graveyard authorities are identified by the municipality number for the municipality they operate in. A crematorium is identified by their organization number. Funeral homes are identified by a **listing ID** — see below.

| Customer Type | Rule |
| -- | -- |
| Graveyard Authority | Municipality number. I.e. Oslo = 0301. See [Kartverket](https://www.kartverket.no/til-lands/fakta-om-norge/norske-fylke-og-kommunar). |
| Crematorium | Organization number |
| Funeral Home | Listing ID (see [Funeral home listings](#funeral-home-listings)) |

#### Funeral home listings

A funeral home organization in DGM can be represented as one or more **listings**. A listing is an addressable unit within the funeral home — it could represent a department, office, brand, or any other subdivision that the funeral home wants to be individually addressable. Listings are what the bereaved see and choose from when filling out the Altinn form.

- A small funeral home with one office typically has **one listing**.
- A larger funeral home with multiple offices or departments will typically have **one listing per department/office**, so that each can be addressed individually.

The `dgm-actor-id` for a funeral home is the **listing ID**, not the organization number. This means that all operations — submitting petitions, confirming reads, filtering events — are done at the listing level. If your system manages multiple listings for a single funeral home organization, each listing acts independently in DGM.

The listing ID is assigned when the funeral home registers with DGM. You can retrieve listings via `GET /dgm/api/v2/funeral-homes`.
