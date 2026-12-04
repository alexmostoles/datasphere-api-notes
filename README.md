# datasphere-api-notes

Field notes on **SAP Datasphere** APIs that are thin or missing in the public documentation, verified against a real tenant.

> Unofficial. Everything here is observed behaviour of a specific tenant at a specific date (Dec 2026). SAP can change it without notice. No warranty; test in a sandbox first.

## Contents
- [`docs/delta-share-data-products-odata.md`](docs/delta-share-data-products-odata.md): create and fill a *Delta Share* data product (Draft) through the OData V4 service the Data Sharing Cockpit itself uses, instead of the public REST API (which fails for Delta Share).
- [`examples/data-product-draft.json`](examples/data-product-draft.json): anonymised read of a Draft data product.

## Why
The public `…/api/v1/datasphere/marketplace/dsc/…` REST API answers 400/500 for Delta Share products, and the endpoint that lists candidate file tables is not documented anywhere. These notes were found by watching the browser's network traffic and replaying the calls with a user OAuth token.

## Contributing
Corrections and confirmations from other tenants are very welcome (issues or PRs).

## License
MIT, see `LICENSE`.
