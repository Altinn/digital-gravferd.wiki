# Events

> **IMPORTANT**: This page is still under development. Changes may be done.

## ALtinn Events

Altinn Events is the medium DGM uses to publish events you can subscribe and react to. This is useful for keeping your systems in sync with DGM's data.

> INFO: Altinn Events is not owned or maintained by the DGM team. For refer to their public [documentation](https://docs.altinn.studio/nb/events/) and contact Altinn support for any issues.

Digdir has produced documentation to get up and running with Altinn Events. You can find it [here](https://docs.altinn.studio/nb/events/).

Altinn Events allows us to publish events for different resources, effectively creating different event feeds. DGM has configured two external resources that can be subscribed to.

| Resource | Audience |
|----------|----------|
| dgm-external-funeral-home-events | Funeral homes |
| dgm-external-graveyard-authority-events | Graveyard authorities/crematoriums |

These resources are goverened by access policies. To be able to create a subscription for a resource, your organization must be added to the policy for that resource. In the table beneeth, you can find links to the policies of our resources.

| Environment | Resource | Policy |
|-------------|----------|--------|
| TT02 | dgm-external-funeral-home-events | [Link](https://platform.tt02.altinn.no/resourceregistry/api/v1/resource/dgm-external-funeral-home-events/policy) |
| TT02 | dgm-external-graveyard-authority-events | [Link](https://platform.tt02.altinn.no/resourceregistry/api/v1/resource/dgm-external-graveyard-authority-events/policy) |
| Prod | dgm-external-funeral-home-events | [Link](https://platform.altinn.no/resourceregistry/api/v1/resource/dgm-external-funeral-home-events/policy) |
| Prod | dgm-external-graveyard-authority-events | [Link](https://platform.altinn.no/resourceregistry/api/v1/resource/dgm-external-graveyard-authority-events/policy) |

You will only have access to events from a resource that your organization is allowed to subscribe to. When we are onboarding new system providers, we also need to add your organization to the appropriate policy. The organization we add is identified by an organization number, and it must be the same that you are registered with for Maskinporten.

## Event overview

| Event | Resource | Description |
|-------|----------|-------------|
| `no.dgm.v2.funeral.updated` | dgm-external-funeral-home-events | Issued whenever a funeral is updated |
| `no.dgm.v2.funeral.updated` | dgm-external-graveyard-authority-events | Issued whenever a funeral is updated |

In the future, more granular events may be introduced for more specific events. Until then, the `no.dgm.v2.funeral.updated` indicates changes to a funeral, and is a trigger to synchronize with DGM for that funeral if it is relevant for any of your customers.

The `no.dgm.v2.funeral.updated` event contains data that allows you to know which actors(funeral home/crematorium/graveyard authority) are the appropriate recipients for the data of the funeral. 

More info soon.