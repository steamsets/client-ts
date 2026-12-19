# LeaderboardGetLevelWindowsLevel

## Example Usage

```typescript
import { LeaderboardGetLevelWindowsLevel } from "@steamsets/client-ts/models/components";

let value: LeaderboardGetLevelWindowsLevel = {
  level: 300,
  rank: 41250,
};
```

## Fields

| Field                                                                                               | Type                                                                                                | Required                                                                                            | Description                                                                                         | Example                                                                                             |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `level`                                                                                             | *number*                                                                                            | :heavy_check_mark:                                                                                  | The Steam level.                                                                                    | 300                                                                                                 |
| `rank`                                                                                              | *number*                                                                                            | :heavy_check_mark:                                                                                  | The XP leaderboard rank a climb to this level would take, as leaderboard.getLowestRanks answers it. | 41250                                                                                               |