# API Gateway Postman collection

Import `ApiGateway.postman_collection.json` into Postman to exercise the implemented ScentStation API Gateway APIs.

## Covered groups

Gateway health, all public controller operations covered by configured API route groups, and configured OpenAPI forwarding. The collection uses the Gateway URL for every forwarded request. Private internal service paths are excluded.

## Service URL and variables

Default base URL: `http://localhost:8080`. Set reusable URLs, IDs, tokens, and keys as local Postman collection variables.

Variables: `gatewayUrl`, `accessToken`, `tenantId`, `apiDocsUsername`, `apiDocsPassword`, `username`, `password`, `currentPassword`, `newPassword`, `adminPassword`, `newUsername`, `newEmail`, `userId`, `productId`, `campaignId`, `machineId`, `orderId`, `paymentReference`, `sessionId`, `paymentCallbackToken`, `slotId`, `locationId`, `alertId`, `commandId`, `batchId`, `bottleId`, `ticketId`, `checklistItemId`, `reference`, `startDate`, `endDate`, `notificationId`, `deviceId`, `transactionId`, `reportPeriod`, `exportFormat`. Store credentials and tokens locally; do not export/share secrets.

## Authentication

Protected downstream requests need a suitable Identity token and matching grants/tenant. Health and Identity/Reporting health are public. Identity OpenAPI forwarding (`/api-docs/identity` and `/openapi/identity`) requires the HTTP Basic TV1 API_DOCS account; other `/api-docs/{service}` forwards are not protected by that Gateway/Identity docs filter. Set `apiDocsUsername` and `apiDocsPassword` locally for Identity docs. Only routes present in the Gateway application.yml are referenced.

## Import and safe execution

1. In Postman, choose **Import** and select `ApiGateway.postman_collection.json`.
2. Set the URL and any required local account/token, tenant, resource IDs, and service keys. For Identity, send **Login** using an account already issued to you; the script saves the token returned by the actual AuthResponse.
3. Start with read-only health or list requests. Replace sample IDs with existing records in your authorized test environment.
4. Review each request description before sending. Create/update/delete, approval/rejection, logout, payment callback/simulation, and reconciliation can mutate state. Do not run the collection automatically against production. Importing does not execute requests.
5. Scripts assert documented HTTP status codes; JSON responses are checked where applicable.

## Prerequisites and limitations

The target service and required dependencies (Identity, databases, and configured upstream integrations) must be reachable. Permissions and tenant scope come from the real Identity principal; Postman variables do not grant access. Public mock endpoints are only for the documented local/demo flow. Internal endpoints are direct-service calls and are not Gateway routes.
