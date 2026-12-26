# LeaderboardGetLevelWindowsRequestBody

## Example Usage

```typescript
import { LeaderboardGetLevelWindowsRequestBody } from "@steamsets/client-ts/models/components";

let value: LeaderboardGetLevelWindowsRequestBody = {
  from: 265,
  to: 500,
};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        | Example                                                                            |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `above`                                                                            | *number*                                                                           | :heavy_minus_sign:                                                                 | Accounts above each level's rank. 0 shows none; absent means 1.                    | 1                                                                                  |
| `below`                                                                            | *number*                                                                           | :heavy_minus_sign:                                                                 | Accounts from each level's rank down, the rank itself not counted. Absent means 2. | 2                                                                                  |
| `from`                                                                             | *number*                                                                           | :heavy_check_mark:                                                                 | The first Steam level, inclusive.                                                  | 265                                                                                |
| `to`                                                                               | *number*                                                                           | :heavy_check_mark:                                                                 | The last Steam level, inclusive. At most 1,000 above from.                         | 500                                                                                |