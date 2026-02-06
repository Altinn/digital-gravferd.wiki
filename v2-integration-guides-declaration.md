# Guide: Declarations

> **IMPORTANT**: This page is still under development. Changes may be done.

This guide explains how to handle declarations in DGM.

A declaration is a document that is given by the deceased to another person, and it gives that person the highest level of priority when it comes to claiming responsibility for the funeral. "Forhåndserklæring" is the Norwegian term for this.

Having a declaration gives you the rights to claim responsibility for the funeral, but the rights does not have to be used if not wished for by the person who was issued the declaration by the deceased.

## When To Use

### Uploading a declaration

When a stakeholder has a declaration that they want to use, your system should upload the declaration to DGM.

### Fetching a declaration

There are currently no event issued on declaration upload. It is expected that the declaration is attempted fetched from DGM until further notice. 

## How It Works

DGM allows only one declaration per stakeholder. You can upload the declaration with the [upload declaration](https://sfvt.apps.tt02.altinn.no/dgm/openapi/scalar-ui/#tag/stakeholder/POST/dgm/api/v2-draft/stakeholders/{stakeholderId}/declaration) endpoint. And, you can download the declaration with the [download declaration](https://sfvt.apps.tt02.altinn.no/dgm/openapi/scalar-ui/#tag/stakeholder/GET/dgm/api/v2-draft/stakeholders/{stakeholderId}/declaration) endpoint.

## ⚠️ Remarks

- Files that are uploaded are virus scanned. If a file is found to be infected, it will not be made available for download.
- There are no events issued when a declaration is uploaded. It is expected that the endpoint for downloading the declaration is used until further notice.