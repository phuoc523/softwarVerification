# Notification Postman collection

Import `Notification.postman_collection.json` into Postman to test the implemented Notification Service endpoints.

## Covered API groups

Notification inbox/list/detail/read-count, device-token registration/revocation, and internal machine-alert/Alertmanager event ingestion.

## Service URL and environment variables

Default direct service URL: `http://localhost:8087`. The collection uses variables for the base URL, IDs, credentials, and service keys: `notificationUrl`, `accessToken`, `tenantId`, `notificationId`, `recipientId`, `deviceId`, `firebaseToken`, `internalServiceKey`. Credential/token/key values are blank by default. Store them only in a local Postman environment and never export/share populated secrets.

## Authentication and permissions

User inbox and token endpoints require Identity-verified Bearer auth with NOTIFICATION_READ; creation requires NOTIFICATION_CONFIGURE or an authenticated service principal. Internal event receiver uses X-Internal-Service-Key; Alertmanager endpoint uses Authorization Bearer containing the configured service key. Real Firebase tokens and service keys must remain private.

## Import and safe execution

1. Use **Import** in Postman and select `Notification.postman_collection.json`.
2. Set the URL, an authorized `accessToken`, correct tenant/resource IDs, and any required internal key.
3. Start with read-only GETs and run one request at a time. Replace example IDs and bodies with valid records from an isolated test environment.
4. Review the request description: many POST/PATCH/PUT/DELETE calls persist changes, trigger workflows, dispatch events, update inventory/alerts, or revoke tokens. Do not run the full collection or use production data. Importing does not execute requests.
5. Scripts assert expected status and JSON response shape where the endpoint returns JSON.

## Prerequisites and limitations

Services, database, Identity introspection, and required integrations must be available. Authorization and tenant access come from the real Identity principal; environment variables do not grant permissions. Internal endpoints are included for service integration testing, not for public Gateway use. Notification Firebase delivery and Machine MQTT behavior depend on the existing local configuration.
