# AccountRemovalRequest

## Example Usage

```typescript
import { AccountRemovalRequest } from "@steamsets/client-ts/models/components";

let value: AccountRemovalRequest = {
  dollarSchema: "https://api.steamsets.com/schemas/AccountRemovalRequest.json",
  comment: "I don't want people looking up my profile",
  decidedAt: new Date("2026-12-03T09:00:00Z"),
  dueAt: new Date("2026-12-31T13:00:00Z"),
  id: "prq_3xq9fA2bC",
  receivedAt: new Date("2026-12-01T13:00:00Z"),
  status: "pending",
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   | Example                                                                                       |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                | *string*                                                                                      | :heavy_minus_sign:                                                                            | A URL to the JSON Schema for this object.                                                     | https://api.steamsets.com/schemas/AccountRemovalRequest.json                                  |
| `comment`                                                                                     | *string*                                                                                      | :heavy_check_mark:                                                                            | What the account wrote                                                                        | I don't want people looking up my profile                                                     |
| `decidedAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | When staff approved it. Null while pending                                                    | 2026-12-03T09:00:00Z                                                                          |
| `dueAt`                                                                                       | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | When staff decide at the latest, one month after it arrived                                   | 2026-12-31T13:00:00Z                                                                          |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | Public id of the request. Empty for an account staff restricted without one                   | prq_3xq9fA2bC                                                                                 |
| `receivedAt`                                                                                  | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | When the request arrived                                                                      | 2026-12-01T13:00:00Z                                                                          |
| `status`                                                                                      | [components.Status](../../models/components/status.md)                                        | :heavy_check_mark:                                                                            | pending until staff approve it, then approved (the account is removed)                        |                                                                                               |