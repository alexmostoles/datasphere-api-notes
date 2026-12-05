# Delta Share data products through the `marketplace/manage` OData service

Verified on a tenant in Dec 2026. Placeholders: `<tenant>` = your tenant host, `<token>` = OAuth **user** token (Authorization Code flow; the technical client-credentials client is not accepted for these services).

## Finding
The Data Sharing Cockpit UI does not call the public REST API. It calls an **OData V4** service at `https://<tenant>/marketplace/manage/` (requests such as `$batch`, `WritableProviders(...)`). That service accepts a user Bearer token. Entities seen in its `$metadata`: `DataProducts`, `WritableDataProducts`, `ProductArtifacts`, `ProductArtifactColumns`, `ContextManagementProductMap`, `AllocatedSAPTags`; actions such as `DeleteDataProduct`, `IsProductDeletable`, `AddView`, `CheckInstallableToSpace`.

## Auth and CSRF
- `Authorization: Bearer <token>`.
- For writes, first do a GET with header `X-CSRF-Token: Fetch`, keep the cookies, and send the returned token as `X-CSRF-Token`.
- Content type for writes: `application/json;charset=UTF-8;IEEE754Compatible=true`.

## 1. List candidate file tables (read-only)
`POST https://<tenant>/marketplace/dwc/search-space-artifacts` (note `/marketplace/dwc/`, not `/manage/`)
```json
{"spaceName":"<space>","spaceType":"HDLF","deliveryMode":"DeltaShare","searchTerm":null,"skip":0,"top":100}
```
200 response: `value[]` with `name`, `id` (32 hex characters = the artifact `repositoryID`) and `csn` (columns).

## 2. Create a Draft product (HTTP 201)
`POST /marketplace/manage/WritableDataProducts` (deep insert):
```json
{
 "ID": "<new uuid>", "name": "MY_PRODUCT", "description": "...",
 "providerID": "<provider profile uuid>", "space": "<space>",
 "deliveryMode": "DeltaShare", "dataShipment": "Direct", "contractType": "Free",
 "deliveryPattern": "Other", "version": "1.0.0",
 "isContextUclFormation": true, "isDeltaSharedProduct": true, "lifecycleStatus": "Draft",
 "technicalName": "MY_PRODUCT",
 "assignedContexts": [{"contextManagementID": "<context uuid>", "productID": "<ID>"}],
 "dataCategories": [{"objectID": "<ID>", "tagID": "C021", "objectType": "DataProduct"}],
 "productArtifacts": [{"productID": "<ID>", "repositoryID": "<id from step 1>", "name": "<table>", "schema": "<space>",
   "deliveryMode": "Incremental", "dataFilter": "",
   "elements": [{"name": "COL", "label": "COL", "repositoryID": "<id from step 1>", "productID": "<ID>"}]}]
}
```
Notes:
- **Unverified / open question:** a Draft created through a deep insert (children inside the same POST) ended up with `technicalName` = `X:v1:v1` (immutable afterwards: PATCH returns 422 `technicalNameIsUnchangeableError`), while the UI shows no suffix for products created there. What exactly the server does with `technicalName` (and what the UI sends) is not established; compare with the UI's own create request before relying on it.
- 422 errors are detailed (`dataProductTechnicalNameIsMandatory`, `inconsistentPayload`, ...) and are good for iterating.
- Read back: `GET /WritableDataProducts(<ID>)?$expand=productArtifacts,assignedContexts,dataCategories`.

## 3. Add a table to an existing product
`POST /marketplace/manage/DataProducts(<ID>)/productArtifacts`
```json
{"repositoryID":"<id from step 1>","schema":"<space>","name":"<table>","description":null,
 "elements":[{"name":"COL","label":"COL"}],"dataFilter":"","sampleFilter":""}
```
Remove one: `DELETE /ProductArtifacts(productID=<ID>,repositoryID='<repo>')` returns 204.

## Known problem: deleting a Draft
`DELETE /WritableDataProducts(<ID>)` and the action `DeleteDataProduct {objectID, lifecycleStatus:"Draft"}` returned **500 `ProductPhysicalDeletionFailed`** on our tenant, even though `IsProductDeletable` returned `true`. The same error appeared when deleting from the UI, so it is not a token or API limitation. If you automate creation, create products deliberately, never in loops or test suites, and never retry a creation that ended in doubt.

## Not tested
Publishing (Listed), releases, licences and keys.
