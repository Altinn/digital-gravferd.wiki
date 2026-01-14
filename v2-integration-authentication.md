# Authentication

> **IMPORTANT**: This page is still under development. Changes may be done.

This page describes how to authenticate with the DGM API. For information about authorization, please refer to the [authorization](v2-integration-authorization) page.

The DGM API is the hub that is used to read and write funeral data.

A prerequisite for authenticating with DGM is that your organization is enrolled with Maskinporten. Please refer to the instructions written by Digdir [here](https://samarbeid.digdir.no/maskinporten/konsument/119).

## DGM API
This section describes how to authenticate with the DGM API.

The DGM API is protected by Maskinporten. Every request must include a valid JWT and the `dgm-actor-id` header. 

Read the following sections for more information.

### JWT token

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

| Header | Description |
| -- | -- |
| Authorization | `Bearer <token>` |

There exists client libraries for Maskinporten. For instance, Altinn has a .NET library available [here](https://github.com/Altinn/altinn-apiclient-maskinporten).

In general terms, it works like this:
1. You create a JWT token with the correct scope in your client. Sign it with your private key.
2. You send the JWT token to Maskinporten to get an access token.
3. You use the access token to authenticate with the DGM API.

### What is a DGM Actor ID?

A DGM Actor ID is a unique identifier that is used to identify an actor (crematorium, graveyard authority, or funeral home) in the DGM system. It is used for both authorization and auditing purposes. 

| Header | Description |
| -- | -- |
| `dgm-actor-id` | The DGM Actor ID of the actor you are acting on behalf of |

Graveyard authorities are identified by the municipality number for the municipality they operate in. A crematorium is identified by their organization number. Lastly, funeral homes are identified by a special identifier they are assigned when they register with DGM.

| Customer Type | Rule |
| -- | -- |
| Graveyard Authority | Municipality number. I.e. Oslo = 0301. See [Kartverket](https://www.kartverket.no/til-lands/fakta-om-norge/norske-fylke-og-kommunar). |
| Crematorium | Organization number |
| Funeral Home | Special identifier assigned when registering with DGM |
