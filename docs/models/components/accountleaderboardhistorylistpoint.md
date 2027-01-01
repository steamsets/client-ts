# AccountLeaderboardHistoryListPoint

## Example Usage

```typescript
import { AccountLeaderboardHistoryListPoint } from "@steamsets/client-ts/models/components";

let value: AccountLeaderboardHistoryListPoint = {
  rank: 1532,
  recordedAt: new Date("2025-07-22T20:39:11.449Z"),
  score: 812345,
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   | Example                                                                                       |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `rank`                                                                                        | *number*                                                                                      | :heavy_check_mark:                                                                            | 1 is first.                                                                                   | 1532                                                                                          |
| `recordedAt`                                                                                  | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | The day of the snapshot, at UTC midnight.                                                     |                                                                                               |
| `score`                                                                                       | *number*                                                                                      | :heavy_check_mark:                                                                            | The value the leaderboard sorts by.                                                           | 812345                                                                                        |