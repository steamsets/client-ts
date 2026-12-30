# LeaderboardGroupsListRequestBody

## Example Usage

```typescript
import { LeaderboardGroupsListRequestBody } from "@steamsets/client-ts/models/components";

let value: LeaderboardGroupsListRequestBody = {
  cursor: "bW9zdF9tZW1iZXJzfDEwMA",
  fromRank: 1,
};
```

## Fields

| Field                                                                                                              | Type                                                                                                               | Required                                                                                                           | Description                                                                                                        | Example                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `cursor`                                                                                                           | *string*                                                                                                           | :heavy_minus_sign:                                                                                                 | The nextCursor of the previous page. Leave it out for the first page.                                              | bW9zdF9tZW1iZXJzfDEwMA                                                                                             |
| `fromRank`                                                                                                         | *number*                                                                                                           | :heavy_minus_sign:                                                                                                 | Start the page at this rank instead of rank 1. Ranks past 1 need the jump-to-rank perk on the key owner's account. | 1                                                                                                                  |
| `limit`                                                                                                            | *number*                                                                                                           | :heavy_minus_sign:                                                                                                 | Rows on one page.                                                                                                  | 100                                                                                                                |