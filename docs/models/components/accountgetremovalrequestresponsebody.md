# AccountGetRemovalRequestResponseBody

## Example Usage

```typescript
import { AccountGetRemovalRequestResponseBody } from "@steamsets/client-ts/models/components";

let value: AccountGetRemovalRequestResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/AccountGetRemovalRequestResponseBody.json",
  canSend: false,
  request: {
    dollarSchema:
      "https://api.steamsets.com/schemas/AccountRemovalRequest.json",
    comment: "I don't want people looking up my profile",
    decidedAt: new Date("2026-12-03T09:00:00Z"),
    dueAt: new Date("2026-12-31T13:00:00Z"),
    id: "prq_3xq9fA2bC",
    receivedAt: new Date("2026-12-01T13:00:00Z"),
    status: "pending",
  },
};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 | Example                                                                                     |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                              | *string*                                                                                    | :heavy_minus_sign:                                                                          | A URL to the JSON Schema for this object.                                                   | https://api.steamsets.com/schemas/AccountGetRemovalRequestResponseBody.json                 |
| `canSend`                                                                                   | *boolean*                                                                                   | :heavy_check_mark:                                                                          | Whether account.requestRemoval would store a new request: no request is pending or approved |                                                                                             |
| `request`                                                                                   | [components.AccountRemovalRequest](../../models/components/accountremovalrequest.md)        | :heavy_check_mark:                                                                          | N/A                                                                                         |                                                                                             |