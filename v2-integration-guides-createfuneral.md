# Guide: Creating a Funeral

> **IMPORTANT**: This page is still under development. Changes may be done.

This guide explains when and how to manually create a funeral in DGM before an electronic death certificate has been issued.
 
## When To Use
 
As described in the [overview guide](v2-integration-guides-overview), the typical funeral process starts when:
1. A person dies
2. A doctor issues an electronic death certificate
3. Folkeregisteret is updated
4. DGM receives the update and automatically creates a funeral
 
However, the time between death and an electronic death certificate can be quite long. In some cases, the funeral process needs to start before this happens. For these situations, DGM offers the ability to manually create a funeral.
 
**This endpoint should only be used when:**
- The deceased has not yet been confirmed in Folkeregisteret
- The funeral process needs to begin immediately
- You understand the implications of creating an unconfirmed funeral (see below)

## How It Works
 
Use the [create funeral](http://sfvt.apps.tt02.altinn.no/dgm/openapi/scalar-ui/#dgm-api-v2-draft/tag/funerals/POST/dgm/api/v2-draft/funerals) endpoint to manually create a funeral.
 
When you create a funeral for a deceased person who has not yet been confirmed dead in Folkeregisteret, the `funeral` in DGM will be created **without a death date** and in an **unconfirmed state**.

## Errors

- `400 Bad Request` — the request was rejected. Common reasons:
  - The provided `deceasedSsn` is not a valid Norwegian fødselsnummer (Folkeregisteret rejected the lookup).
  - The person was not found in Folkeregisteret.

## Unconfirmed Funeral State

A funeral in an unconfirmed state has the following characteristics:
 
- **No notifications sent to other stakeholders**: When a stakeholder signs a petition and becomes funeral responsible, other stakeholders will NOT receive the usual SMS notifications about the responsibility decision
- **No integration events issued**: Systems will not receive events about funeral updates
- **Limited functionality**: The funeral exists but remains in a limited state

> IMPORTANT: This means that creamtoriums, graveyard authorities and funeral homes won't receive anything until the funeral is confirmed by Folkeregisteret. 
 
### What Happens When a Stakeholder Takes Responsibility

Even in an unconfirmed state, a stakeholder can:
- Receive a notification that they have a petition to sign in Altinn
- Sign the petition in Altinn
- Become funeral responsible

However, the critical difference is that **other stakeholders are not notified** when this happens. The notifications and events are effectively **queued** until the funeral becomes confirmed.

### Transition to Confirmed State
 
When DGM eventually receives an event from Folkeregisteret confirming the death, the funeral transitions from unconfirmed to confirmed. At this point:
- **Any queued notifications are sent to other stakeholders** - including information about who became responsible and what decisions were made
- Integration events are issued to subscribed systems
- The funeral becomes fully functional

> IMPORTANT: This means that creamtoriums, graveyard authorities and funeral homes will receive an event when the funeral is finally confirmed, when there is updates available.
 
## Important Considerations
 
⚠️ **Use this endpoint with caution.** 
 
The queued notification behavior creates risks:

**If you create a funeral for someone who is not actually deceased:**
- A stakeholder could sign a petition and become funeral responsible
- No one else would be notified at that time
- When the person actually dies later, all stakeholders would suddenly receive notifications about old, incorrect decisions
- This creates confusion, distress, and potential conflicts among bereaved parties

**Best practices:**
- Only create funerals manually when you have reliable confirmation of death, even if the electronic death certificate has not yet been issued
- Implement safeguards in your system to prevent accidental creation with incorrect SSN (e.g., confirmation steps, warning messages, double-entry validation)
