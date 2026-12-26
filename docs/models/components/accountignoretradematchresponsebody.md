# AccountIgnoreTradeMatchResponseBody

## Example Usage

```typescript
import { AccountIgnoreTradeMatchResponseBody } from "@steamsets/client-ts/models/components";

let value: AccountIgnoreTradeMatchResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/AccountIgnoreTradeMatchResponseBody.json",
  ignored: true,
};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                | Example                                                                    |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `dollarSchema`                                                             | *string*                                                                   | :heavy_minus_sign:                                                         | A URL to the JSON Schema for this object.                                  | https://api.steamsets.com/schemas/AccountIgnoreTradeMatchResponseBody.json |
| `ignored`                                                                  | *boolean*                                                                  | :heavy_check_mark:                                                         | Whether the account is now left out of the caller's trade matches          |                                                                            |