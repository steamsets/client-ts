# AccountBookRefreshResponseBody

## Example Usage

```typescript
import { AccountBookRefreshResponseBody } from "@steamsets/client-ts/models/components";

let value: AccountBookRefreshResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/AccountBookRefreshResponseBody.json",
  bookedFor: new Date("2026-11-29T14:10:00Z"),
};
```

## Fields

| Field                                                                                                     | Type                                                                                                      | Required                                                                                                  | Description                                                                                               | Example                                                                                                   |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                            | *string*                                                                                                  | :heavy_minus_sign:                                                                                        | A URL to the JSON Schema for this object.                                                                 | https://api.steamsets.com/schemas/AccountBookRefreshResponseBody.json                                     |
| `bookedFor`                                                                                               | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)             | :heavy_check_mark:                                                                                        | When the refresh is queued: the end of your refresh cooldown on the account, or now when it already ended | 2026-11-29T14:10:00Z                                                                                      |