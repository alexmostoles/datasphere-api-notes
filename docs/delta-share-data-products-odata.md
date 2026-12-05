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

## 2. Create a Draft product (HTTP 201): use `POST /DataProducts`, the way the UI does
> **Do not use `WritableDataProducts` for creation.** Drafts created there ended up with `technicalName` `X:v1:v1` and could not be deleted (500 `ProductPhysicalDeletionFailed`, also from the UI). Creating with `POST /marketplace/manage/DataProducts` and the body below gives a single `:v1` suffix and a draft that **can** be deleted.

`POST /marketplace/manage/DataProducts` (deep insert; shape captured from the UI's own request). No `ID` (the server generates it) and an empty `assignedContexts` (the server assigns the context):
```json
{"providerID":"<provider profile uuid>","images":[],"deliveryPattern":"Other","additionalDocuments":[],"sampleBlobs":[],"regionalCoverages":[],
 "dataCategories":[{"tagID":"<tag, e.g. C011>","type":"DataCategory","objectType":"DataProduct"}],"industries":[],"sapApplications":[],
 "contractType":"Free","isLocked":false,"legalDocuments":[],"dataShipment":"Direct","deliveryMode":"DeltaShare","lifecycleStatus":"Draft","dataReleases":[],"snapshot":false,
 "productArtifacts":[{"repositoryID":"<id from step 1>","schema":"<space>","name":"<table>","description":null,"elements":[{"name":"COL","label":"COL"}],"dataFilter":"","sampleFilter":""}],
 "assignedContexts":[],"dataDocumentation":[],"isBlocked":false,"isPartlyDeleted":false,"isCatenaXProduct":false,"template":false,"spaceVersion":2,
 "contractDefinition":{},"cxInstallationProperties":{},"space":"<space>","technicalName":"MY_PRODUCT","name":"MY_PRODUCT","description":"..."}
```
Notes:
- The stored `technicalName` comes back as `MY_PRODUCT:v1` (single suffix) and is **immutable** afterwards (PATCH returns 422 `technicalNameIsUnchangeableError`).
- 422 errors are detailed (`dataProductTechnicalNameIsMandatory`, `inconsistentPayload`, ...) and are good for iterating.
- Read back: `GET /DataProducts(<ID>)?$expand=productArtifacts,assignedContexts,dataCategories`.
- The UI then calls `POST /AddView {"objectID":"<ID>","type":"DataProduct"}` (a view counter).

## 3. Add a table to an existing product
`POST /marketplace/manage/DataProducts(<ID>)/productArtifacts`
```json
{"repositoryID":"<id from step 1>","schema":"<space>","name":"<table>","description":null,
 "elements":[{"name":"COL","label":"COL"}],"dataFilter":"","sampleFilter":""}
```
Remove one: `DELETE /ProductArtifacts(productID=<ID>,repositoryID='<repo>')` returns 204.

## 4. Delete a Draft
`POST /marketplace/manage/DeleteDataProduct {"objectID":"<ID>","lifecycleStatus":"Draft"}` returns **204** for drafts created with `POST /DataProducts`. Drafts created through `WritableDataProducts` returned 500 `ProductPhysicalDeletionFailed` and stayed undeletable.

## Not tested
Publishing (Listed), releases, licences and keys.
