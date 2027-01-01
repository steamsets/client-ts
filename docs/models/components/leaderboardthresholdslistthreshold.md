# LeaderboardThresholdsListThreshold

## Example Usage

```typescript
import { LeaderboardThresholdsListThreshold } from "@steamsets/client-ts/models/components";

let value: LeaderboardThresholdsListThreshold = {
  level: 1000,
  rank: 15000,
};
```

## Fields

| Field                                                   | Type                                                    | Required                                                | Description                                             | Example                                                 |
| ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| `level`                                                 | *number*                                                | :heavy_check_mark:                                      | The Steam level on xp, the game count on apps.          | 1000                                                    |
| `rank`                                                  | *number*                                                | :heavy_check_mark:                                      | The rank an account reaches when it gets to this level. | 15000                                                   |