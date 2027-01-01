# Order Postman collection

Import `Order.postman_collection.json` into Postman to exercise the implemented ScentStation Order APIs.

## Covered groups

Orders, payments, trial confirmation, provider callbacks, and transaction review/reconciliation.

## Service URL and variables

Default base URL: `http://localhost:8083`. Set reusable URLs, IDs, tokens, and keys as local Postman collection variables.

Variables: `orderUrl`, `accessToken`, `orderId`, `paymentReference`, `sessionId`, `paymentCallbackToken`, `tenantId`. Store credentials and tokens locally; do not export/share secrets.

## Authentication

Protected endpoints use Bearer auth plus endpoint-specific grants (KIOSK_ORDER, ORDER_READ, ORDER_REVIEW). Public payment and trial confirmation routes deliberately have no Bearer auth; callbacks require X-Payment-Callback-Token. Payment simulation is demo-only. Writes mutate persistent state.

## Import and safe execution

1. In Postman, choose **Import** and select `Order.postman_collection.json`.
2. Set the URL and any required local account/token, tenant, resource IDs, and service keys. For Identity, send **Login** using an account already issued to you; the script saves the token returned by the actual AuthResponse.
3. Start with read-only health or list requests. Replace sample IDs with existing records in your authorized test environment.
4. Review each request description before sending. Create/update/delete, approval/rejection, logout, payment callback/simulation, and reconciliation can mutate state. Do not run the collection automatically against production. Importing does not execute requests.
5. Scripts assert documented HTTP status codes; JSON responses are checked where applicable.

## Prerequisites and limitations

The target service and required dependencies (Identity, databases, and configured upstream integrations) must be reachable. Permissions and tenant scope come from the real Identity principal; Postman variables do not grant access. Public mock endpoints are only for the documented local/demo flow. Internal endpoints are direct-service calls and are not Gateway routes.
