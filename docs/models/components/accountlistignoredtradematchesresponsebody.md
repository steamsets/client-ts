# AccountListIgnoredTradeMatchesResponseBody

## Example Usage

```typescript
import { AccountListIgnoredTradeMatchesResponseBody } from "@steamsets/client-ts/models/components";

let value: AccountListIgnoredTradeMatchesResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/AccountListIgnoredTradeMatchesResponseBody.json",
  accounts: [],
};
```

## Fields

| Field                                                                                                                           | Type                                                                                                                            | Required                                                                                                                        | Description                                                                                                                     | Example                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                                                  | *string*                                                                                                                        | :heavy_minus_sign:                                                                                                              | A URL to the JSON Schema for this object.                                                                                       | https://api.steamsets.com/schemas/AccountListIgnoredTradeMatchesResponseBody.json                                               |
| `accounts`                                                                                                                      | [components.LeaderboardAccount](../../models/components/leaderboardaccount.md)[]                                                | :heavy_check_mark:                                                                                                              | The ignored accounts, the last one first. An account that hides its profile is not in the list until it shows the profile again |                                                                                                                                 |