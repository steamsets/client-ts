# V1AdminGetAccountPrivacyRequest

## Example Usage

```typescript
import { V1AdminGetAccountPrivacyRequest } from "@steamsets/client-ts/models/components";

let value: V1AdminGetAccountPrivacyRequest = {
  comment: "I don't want people looking up my profile",
  dueAt: new Date("2026-10-31T12:00:00Z"),
  id: "prq_3xq9fA2bC",
  receivedAt: new Date("2026-10-01T12:00:00Z"),
  status: "pending",
};
```

## Fields

| Field                                                                                                                | Type                                                                                                                 | Required                                                                                                             | Description                                                                                                          | Example                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `comment`                                                                                                            | *string*                                                                                                             | :heavy_check_mark:                                                                                                   | What the account wrote                                                                                               | I don't want people looking up my profile                                                                            |
| `dueAt`                                                                                                              | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                        | :heavy_check_mark:                                                                                                   | When staff decide at the latest                                                                                      | 2026-10-31T12:00:00Z                                                                                                 |
| `id`                                                                                                                 | *string*                                                                                                             | :heavy_check_mark:                                                                                                   | Public id of the request                                                                                             | prq_3xq9fA2bC                                                                                                        |
| `receivedAt`                                                                                                         | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                        | :heavy_check_mark:                                                                                                   | When the request arrived                                                                                             | 2026-10-01T12:00:00Z                                                                                                 |
| `status`                                                                                                             | [components.V1AdminGetAccountPrivacyRequestStatus](../../models/components/v1admingetaccountprivacyrequeststatus.md) | :heavy_check_mark:                                                                                                   | Where the request stands                                                                                             |                                                                                                                      |