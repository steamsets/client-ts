# LeaderboardChangesListResponseBody

## Example Usage

```typescript
import { LeaderboardChangesListResponseBody } from "@steamsets/client-ts/models/components";

let value: LeaderboardChangesListResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/LeaderboardChangesListResponseBody.json",
  changes: [],
  nextCursor: "<value>",
  total: 949216,
};
```

## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          | Example                                                                                              |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                       | *string*                                                                                             | :heavy_minus_sign:                                                                                   | A URL to the JSON Schema for this object.                                                            | https://api.steamsets.com/schemas/LeaderboardChangesListResponseBody.json                            |
| `changes`                                                                                            | [components.LeaderboardChangesListChange](../../models/components/leaderboardchangeslistchange.md)[] | :heavy_check_mark:                                                                                   | N/A                                                                                                  |                                                                                                      |
| `nextCursor`                                                                                         | *string*                                                                                             | :heavy_check_mark:                                                                                   | Send it as cursor for the next page. Null on the last page.                                          |                                                                                                      |
| `total`                                                                                              | *number*                                                                                             | :heavy_check_mark:                                                                                   | Accounts in the whole list.                                                                          |                                                                                                      |