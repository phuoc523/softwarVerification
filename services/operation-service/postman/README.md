# Operation Postman collection

Import `Operation.postman_collection.json` into Postman to test the implemented Operation Service endpoints.

## Covered API groups

Inventory batches/bottles, installations, movements, refills, calibrations, adjustments, consumption, maintenance ticket/checklist/repair/test, and critical alert APIs.

## Service URL and environment variables

Default direct service URL: `http://localhost:8085`. The collection uses variables for the base URL, IDs, credentials, and service keys: `operationUrl`, `accessToken`, `tenantId`, `productId`, `batchId`, `bottleId`, `machineId`, `slotId`, `commandId`, `ticketId`, `checklistItemId`, `internalServiceKey`. Credential/token/key values are blank by default. Store them only in a local Postman environment and never export/share populated secrets.

## Authentication and permissions

Most routes require Bearer token and INVENTORY_READ/MANAGE/ADJUST or MAINTENANCE_READ/MANAGE as enforced by OperationSecurityFilter. Its internal POST integrations require X-Internal-Service-Key; the test-result route also supports the source-defined Bearer alternative. Internal APIs are not Gateway paths. Inventory and maintenance writes persist business records.

## Import and safe execution

1. Use **Import** in Postman and select `Operation.postman_collection.json`.
2. Set the URL, an authorized `accessToken`, correct tenant/resource IDs, and any required internal key.
3. Start with read-only GETs and run one request at a time. Replace example IDs and bodies with valid records from an isolated test environment.
4. Review the request description: many POST/PATCH/PUT/DELETE calls persist changes, trigger workflows, dispatch events, update inventory/alerts, or revoke tokens. Do not run the full collection or use production data. Importing does not execute requests.
5. Scripts assert expected status and JSON response shape where the endpoint returns JSON.

## Prerequisites and limitations

Services, database, Identity introspection, and required integrations must be available. Authorization and tenant access come from the real Identity principal; environment variables do not grant permissions. Internal endpoints are included for service integration testing, not for public Gateway use. Notification Firebase delivery and Machine MQTT behavior depend on the existing local configuration.
