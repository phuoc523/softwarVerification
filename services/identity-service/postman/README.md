# Identity Postman collection

Import `Identity.postman_collection.json` into Postman to exercise the implemented ScentStation Identity APIs.

## Covered groups

Auth/profile, tenant, account administration, audit, TV1 console, and internal notification authorization/introspection endpoints. Internal endpoints are direct-service only and are not Gateway-routed. Public registration and management writes change persisted account data; do not run the full collection blindly.

## Service URL and variables

Default base URL: `http://localhost:8081`. Set reusable URLs, IDs, tokens, and keys as local Postman collection variables.

Variables: `identityUrl`, `accessToken`, `username`, `password`, `currentPassword`, `newPassword`, `adminPassword`, `newUsername`, `newEmail`, `tenantId`, `userId`, `internalServiceKey`, `servicePrincipalId`, `servicePrincipalCredential`. Store credentials and tokens locally; do not export/share secrets.

## Authentication

Login saves AuthResponse.token into accessToken. Protected requests inherit Bearer auth. Public auth/health/tenant endpoints have no auth. Admin paths require PLATFORM_SUPER_ADMIN or BRAND_USER_MANAGE; tenant/profile/audit/console permissions are stated per request. Internal calls require service key/credentials and are not public Gateway APIs.

## Import and safe execution

1. In Postman, choose **Import** and select `Identity.postman_collection.json`.
2. Set the URL and any required local account/token, tenant, resource IDs, and service keys. For Identity, send **Login** using an account already issued to you; the script saves the token returned by the actual AuthResponse.
3. Start with read-only health or list requests. Replace sample IDs with existing records in your authorized test environment.
4. Review each request description before sending. Create/update/delete, approval/rejection, logout, payment callback/simulation, and reconciliation can mutate state. Do not run the collection automatically against production. Importing does not execute requests.
5. Scripts assert documented HTTP status codes; JSON responses are checked where applicable.

## Prerequisites and limitations

The target service and required dependencies (Identity, databases, and configured upstream integrations) must be reachable. Permissions and tenant scope come from the real Identity principal; Postman variables do not grant access. Public mock endpoints are only for the documented local/demo flow. Internal endpoints are direct-service calls and are not Gateway routes.
