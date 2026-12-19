# AccountRequestRemovalRequestBody

## Example Usage

```typescript
import { AccountRequestRemovalRequestBody } from "@steamsets/client-ts/models/components";

let value: AccountRequestRemovalRequestBody = {
  comment: "I don't want people looking up my profile",
  ticket: "tkt_3xq9fA2bC",
};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             | Example                                                                                 |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `comment`                                                                               | *string*                                                                                | :heavy_check_mark:                                                                      | Why the account wants off SteamSets, in its own words. At least 10 characters, in words | I don't want people looking up my profile                                               |
| `ticket`                                                                                | *string*                                                                                | :heavy_minus_sign:                                                                      | The support ticket whose auto-reply linked the removal form                             | tkt_3xq9fA2bC                                                                           |