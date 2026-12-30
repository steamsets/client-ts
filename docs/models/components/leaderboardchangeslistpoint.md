# LeaderboardChangesListPoint

## Example Usage

```typescript
import { LeaderboardChangesListPoint } from "@steamsets/client-ts/models/components";

let value: LeaderboardChangesListPoint = {
  rank: 947760,
  recordedAt: new Date("2026-09-18T08:13:57.107Z"),
  score: 61937,
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `rank`                                                                                        | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `recordedAt`                                                                                  | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | The day of the snapshot, at UTC midnight.                                                     |
| `score`                                                                                       | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |