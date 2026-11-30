# BilkaToGoAPI

Unofficial technical reference for direct integration with the BilkaToGo web backend. This repository contains documentation only; it does not ship an MCP server. A client can call the backend directly or expose a subset of the operations through MCP.

The interface is not an officially supported developer API. Use it only with an account you are authorized to operate. Endpoints and response shapes can change without notice.

## Authentication and session setup

1. Sign in on BilkaToGo. In the browser's Network panel, locate the request to `accounts.getJWT` and copy only the value of `login_token`, not the request URL, cookies or password.
2. Send `POST https://accounts.eu1.gigya.com/accounts.getJWT` with URL-encoded query parameters `apiKey=<Gigya application key>`, `httpStatusCodes=true`, `login_token=<account login token>` and `expiration=86400`. The application key identifies the web application; the login token authenticates the user. Read `id_token` from the response (some responses wrap it in `response`).
3. For explicit first-time connection, use a fresh cookie jar and send `POST https://api.bilkatogo.dk/api/auth/LoginJWT?u=w` with the `jwt_token: <id_token>` header. Check the response's application status (`eid=200` in the observed flow). Preserve the resulting cookies for that account.

The header is `jwt_token` with an underscore, not `Authorization: Bearer`. For account calls, use an HTTP client that preserves this header and maintains a cookie jar. The ID token is renewed by requesting another JWT with the saved Gigya login token; this is not an OAuth refresh-token exchange. If Gigya rejects the saved token, require explicit reconnection.

Do not automatically run `LoginJWT` before cart reads or transfers. Reusing a stale cookie jar during login can merge unwanted cart state. Do not initiate any cart session for an empty transfer.

## Account operations

Base URL: `https://api.bilkatogo.dk`. Use the JWT header and the account's cookie jar.

| Operation | Request | Effect |
| --- | --- | --- |
| Read cart | `GET /api/shop/v6/Cart?u=w&extra=deliveryAddress%2CdeliveryDate` | Reads the current cart, including quantities. |
| Set line quantity | `GET /api/shop/v6/ChangeLineCount?u=w&productId=<objectID>&count=<quantity>&fullCart=0` | **Writes** an absolute quantity. It does not add a delta. |
| Read order history | `GET /api/shop/v7/OrderHistory?u=w&limit=<limit>&offset=<offset>&muah=1&ordertype=dibs%2Cpgw` | Reads a page of previous orders. |
| Read order details | `GET /api/shop/v7/OrderDetails?u=w&orderId=<orderId>` | Reads one order. |

`ChangeLineCount` is a write despite using GET. Never expose it as a clickable URL, cache it, prefetch it or retry it blindly. Read the current cart before changing selected lines, confirm the exact changes with the user, then read it back and verify quantities. On timeout, read back before deciding whether to retry. Leave unrelated cart lines untouched. Use Bilka's `objectID`, not a barcode, article number or an external catalogue ID.

## Product search

Product search is separate from account access. It uses the storefront's Algolia configuration:

```http
POST https://<appId>-dsn.algolia.net/1/indexes/*/queries
X-Algolia-Application-Id: <appId>
X-Algolia-API-Key: <storefront search key>
Content-Type: application/json
```

```json
{
  "requests": [
    {
      "indexName": "<product index>",
      "params": "query=m%C3%A6lk&hitsPerPage=30&clickAnalytics=false"
    }
  ]
}
```

Do not send account credentials to Algolia. Treat search hits as product candidates, not proof of availability at the selected store.

## MCP scope and credential handling

- A minimal MCP adapter can expose product search and cart reading separately from cart writes. Cart writes require explicit confirmation. Keep order history optional and read-only.
- Do not expose checkout, payment, order placement or a generic arbitrary-request tool. The user completes any purchase directly with BilkaToGo.
- Keep each account's tokens and cookies isolated and stored with restrictive permissions. Do not log credentials, authenticated request headers or personal response data. In particular, redact the entire JWT-exchange query string from logs.
- All credential and configuration values in this reference are placeholders. This is an implementation reference, not a live availability guarantee.
