# Events

> **IMPORTANT**: This page is still under development. Changes may be done.

## Altinn Events

Altinn Events is the medium DGM uses to publish events you can subscribe and react to. This is imperative for keeping your system in sync with DGM.

> INFO: Altinn Events is not owned or maintained by the DGM team. For refer to their public [documentation](https://docs.altinn.studio/nb/events/) and contact Altinn support for any issues.

Digdir has produced documentation to get up and running with Altinn Events. You can find it [here](https://docs.altinn.studio/nb/events/). 

Altinn Events allows DGM to publish events for different resources, effectively creating different event feeds. DGM has configured two external resources that can be subscribed to.

| Resource | Audience |
|----------|----------|
| dgm-external-funeral-home-events | Funeral homes |
| dgm-external-graveyard-authority-events | Graveyard authorities/crematoriums |

### Access to set up subscriptions

These resources are goverened by access policies in Altinn Resource Registry. To be able to create a subscription for a resource, your organization must be added to the policy for that resource. In the table beneeth, you can find links to the current policies of our resources.

| Environment | Resource | Policy |
|-------------|----------|--------|
| TT02 | dgm-external-funeral-home-events | [Link](https://platform.tt02.altinn.no/resourceregistry/api/v1/resource/dgm-external-funeral-home-events/policy) |
| TT02 | dgm-external-graveyard-authority-events | [Link](https://platform.tt02.altinn.no/resourceregistry/api/v1/resource/dgm-external-graveyard-authority-events/policy) |
| Prod | dgm-external-funeral-home-events | [Link](https://platform.altinn.no/resourceregistry/api/v1/resource/dgm-external-funeral-home-events/policy) |
| Prod | dgm-external-graveyard-authority-events | [Link](https://platform.altinn.no/resourceregistry/api/v1/resource/dgm-external-graveyard-authority-events/policy) |

You will only have access to events from a resource that your organization is allowed to subscribe to. When we are onboarding new system providers, we also need to add your organization to the appropriate policy. The organization we add is identified by an organization number, and it must be the same that you are registered with for Maskinporten. Please reach out to dgm@statsforvalteren.no to request access to a resource.

### Subscription filters

Altinn Events allows you to setup subscriptions for an event feed. In this setup, you provide the webhook you want to receive the events at, and you can optionally add filters to only receive specific events. 

These events DGM publishes to Altinn Events are not built to be used with the subscription filters, so be wary of using them. Currently, all events are sent to all subscribers, and the data you need to filter on are present in the event payloads themselves. 

## Event overview

All events from Altinn Events are [CloudEvents](https://github.com/cloudevents/spec). They have multiple properties, but the most important will be `type`, `resource`, and `data`.

`type` will tell you what happened, `resource` indicates what resource this event belongs too(mostly relevant when setting up the subscription), and `data` is the payload.

| Event Type | Resource | Description |
|-------|----------|-------------|
| `no.dgm.v2.funeral.updated` | `dgm-external-funeral-home-events` | Issued whenever a funeral is updated |
| `no.dgm.v2.funeral.updated` | `dgm-external-graveyard-authority-events` | Issued whenever a funeral is updated |

In the future, more granular events may be introduced for more specific events. Until then, the `no.dgm.v2.funeral.updated` indicates changes to a funeral, and is a trigger to synchronize with DGM for that funeral if it is relevant for any of your customers.

The `no.dgm.v2.funeral.updated` event contains data that allows you to know which actors(funeral home/crematorium/graveyard authority) are the appropriate recipients for the data of the funeral. 

### Funeral Updated (no.dgm.v2.funeral.updated)

`no.dgm.v2.funeral.updated` is triggered whenever a funeral in DGM has been updated.

Example:

```
{
        "specversion": "1.0",
        "id": "a8359878-940a-4860-a880-3ae82d9ab902",
        "time": "2026-02-02T09:00:00Z",
        "type": "no.dgm.v2.funeral.updated",
        "source": "urn:dgm:funeral:1002f94b-895d-4e79-84a3-6f2c1b759b6b",
        "subject": "b13b9cbd-5abe-4ff5-bd2c-227d12f924f2",
        "resource": "urn:altinn:resource:dgm-external-funeral-home-events",
        "datacontenttype": "application/json",
        "data": {
            "stakeholderId": "2b36fdf8-0d5d-4921-848c-7ade0a542899",
            "funeralId": "1002f94b-895d-4e79-84a3-6f2c1b759b6b",
            "graveyardAuthorities": [
                "0301"
            ],
            "crematoriumId": null,
            "funeralHomeId": "1234567891",
            "submissionId": "b13b9cbd-5abe-4ff5-bd2c-227d12f924f2"
        }
    }
```

The essential parts about this event is in the `data` payload:
- `stakeholderId`: The ID of the stakeholder the update is associated with. Indicates which stakeholder is responsible for the funeral.
- `funeralId`: The identity of the funeral that was updated. Useful to detect changes to a funeral you have already consumed previously.
- `graveyardAuthorities`, `crematoriumId` and `funeralHomeId`: These fields identify which actors the update is relevant for. For each actor type, the ID should be filtered on so that you only consume events for funerals that are relevant for your customers. Note that `funeralHomeId` refers to a funeral home listing ID (see [Authentication](v2-integration-authentication#funeral-home-listings)).
- `submissionId`: Identifies the submission that was applied to the funeral to trigger the event. The ID can be used to retrieve the petition and confirm that you have read it.

