# Catalog Postman collection

Import `Catalog.postman_collection.json` into Postman to exercise the implemented ScentStation Catalog APIs.

## Covered groups

Products, product search/updates, campaigns, effective pricing, machine/product availability, and private Order product snapshot integration.

## Service URL and variables

Default base URL: `http://localhost:8082`. Set reusable URLs, IDs, tokens, and keys as local Postman collection variables.

Variables: `catalogUrl`, `accessToken`, `tenantId`, `productId`, `campaignId`, `machineId`, `internalServiceKey`. Store credentials and tokens locally; do not export/share secrets.

## Authentication

Requests use a Bearer token verified by Identity; tenant claims are not authoritative. Internal Order snapshot requires X-Internal-Service-Key and is not Gateway-routed. Create/update/delete requests persist changes.

## Import and safe execution

1. In Postman, choose **Import** and select `Catalog.postman_collection.json`.
2. Set the URL and any required local account/token, tenant, resource IDs, and service keys. For Identity, send **Login** using an account already issued to you; the script saves the token returned by the actual AuthResponse.
3. Start with read-only health or list requests. Replace sample IDs with existing records in your authorized test environment.
4. Review each request description before sending. Create/update/delete, approval/rejection, logout, payment callback/simulation, and reconciliation can mutate state. Do not run the collection automatically against production. Importing does not execute requests.
5. Scripts assert documented HTTP status codes; JSON responses are checked where applicable.

## Prerequisites and limitations

The target service and required dependencies (Identity, databases, and configured upstream integrations) must be reachable. Permissions and tenant scope come from the real Identity principal; Postman variables do not grant access. Public mock endpoints are only for the documented local/demo flow. Internal endpoints are direct-service calls and are not Gateway routes.
