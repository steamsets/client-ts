# LeaderboardRowBadge

## Example Usage

```typescript
import { LeaderboardRowBadge } from "@steamsets/client-ts/models/components";

let value: LeaderboardRowBadge = {
  completedAt: new Date("2025-08-25T13:39:39.842Z"),
  level: 5,
  xp: 500,
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   | Example                                                                                       |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `completedAt`                                                                                 | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | When the badge was crafted.                                                                   |                                                                                               |
| `level`                                                                                       | *number*                                                                                      | :heavy_check_mark:                                                                            | The highest level crafted.                                                                    | 5                                                                                             |
| `xp`                                                                                          | *number*                                                                                      | :heavy_check_mark:                                                                            | The XP the badge gave.                                                                        | 500                                                                                           |