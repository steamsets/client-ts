# AdminOAuthInspectResponseBody

## Example Usage

```typescript
import { AdminOAuthInspectResponseBody } from "@steamsets/client-ts/models/components";

let value: AdminOAuthInspectResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/AdminOAuthInspectResponseBody.json",
  clientName: "claude-code",
  denyTo: "<value>",
  digest: "<value>",
  expiresAt: new Date("2026-10-04T06:37:26.730Z"),
  redirectUri: "http://localhost:53682/callback",
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   | Example                                                                                       |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                | *string*                                                                                      | :heavy_minus_sign:                                                                            | A URL to the JSON Schema for this object.                                                     | https://api.steamsets.com/schemas/AdminOAuthInspectResponseBody.json                          |
| `clientName`                                                                                  | *string*                                                                                      | :heavy_check_mark:                                                                            | The name the MCP client registered with. The client chose it, so it proves nothing            | claude-code                                                                                   |
| `denyTo`                                                                                      | *string*                                                                                      | :heavy_check_mark:                                                                            | Where to send the browser to refuse the sign-in. The client then reports access_denied        |                                                                                               |
| `digest`                                                                                      | *string*                                                                                      | :heavy_check_mark:                                                                            | Send it as digest to admin.securityKeys.beginCheck with action authorizeClient                |                                                                                               |
| `expiresAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | When the request stops working, ten minutes after the client started the sign-in              |                                                                                               |
| `redirectUri`                                                                                 | *string*                                                                                      | :heavy_check_mark:                                                                            | Where approving sends the code, a loopback URL for a client on the staff member's own machine | http://localhost:53682/callback                                                               |