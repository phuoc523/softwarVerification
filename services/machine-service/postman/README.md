# Machine Postman collection

Import `Machine.postman_collection.json` into Postman to test the implemented Machine Service endpoints.

## Covered API groups

Machine configuration and read APIs, slots, locations, alerts, telemetry/device events, dispense commands, and private Order/Machine integration.

## Service URL and environment variables

Default direct service URL: `http://localhost:8084`. The collection uses variables for the base URL, IDs, credentials, and service keys: `machineUrl`, `accessToken`, `tenantId`, `machineId`, `slotId`, `locationId`, `userId`, `alertId`, `orderId`, `paymentReference`, `commandId`, `internalServiceKey`. Credential/token/key values are blank by default. Store them only in a local Postman environment and never export/share populated secrets.

## Authentication and permissions

Protected user APIs use a verified Identity Bearer principal plus request-specific grants (including MACHINE_READ, MACHINE_CONFIGURE, MACHINE_CONTROL, ALERT_READ, ALERT_MANAGE, MAINTENANCE_READ, MAINTENANCE_MANAGE). Internal dispense/integration routes require X-Internal-Service-Key. Do not use guessed IDs; changes and delete affect persistent machine state.

## Import and safe execution

1. Use **Import** in Postman and select `Machine.postman_collection.json`.
2. Set the URL, an authorized `accessToken`, correct tenant/resource IDs, and any required internal key.
3. Start with read-only GETs and run one request at a time. Replace example IDs and bodies with valid records from an isolated test environment.
4. Review the request description: many POST/PATCH/PUT/DELETE calls persist changes, trigger workflows, dispatch events, update inventory/alerts, or revoke tokens. Do not run the full collection or use production data. Importing does not execute requests.
5. Scripts assert expected status and JSON response shape where the endpoint returns JSON.

## Prerequisites and limitations

Services, database, Identity introspection, and required integrations must be available. Authorization and tenant access come from the real Identity principal; environment variables do not grant permissions. Internal endpoints are included for service integration testing, not for public Gateway use. Notification Firebase delivery and Machine MQTT behavior depend on the existing local configuration.
