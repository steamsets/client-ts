# PublicAccountStats

## Example Usage

```typescript
import { PublicAccountStats } from "@steamsets/client-ts/models/components";

let value: PublicAccountStats = {
  apps: 159761,
  awardsGiven: 953758,
  awardsReceived: 556662,
  donatedCents: 873227,
  friends: 502466,
  playtime: 203213,
  pointsGiven: 270233,
  pointsReceived: 680770,
  steamSetsScore: 55317,
};
```

## Fields

| Field                                                        | Type                                                         | Required                                                     | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `apps`                                                       | *number*                                                     | :heavy_check_mark:                                           | Owned apps.                                                  |
| `awardsGiven`                                                | *number*                                                     | :heavy_check_mark:                                           | N/A                                                          |
| `awardsReceived`                                             | *number*                                                     | :heavy_check_mark:                                           | N/A                                                          |
| `donatedCents`                                               | *number*                                                     | :heavy_check_mark:                                           | What the account donated to SteamSets in total, in US cents. |
| `friends`                                                    | *number*                                                     | :heavy_check_mark:                                           | N/A                                                          |
| `playtime`                                                   | *number*                                                     | :heavy_check_mark:                                           | Minutes played.                                              |
| `pointsGiven`                                                | *number*                                                     | :heavy_check_mark:                                           | N/A                                                          |
| `pointsReceived`                                             | *number*                                                     | :heavy_check_mark:                                           | N/A                                                          |
| `steamSetsScore`                                             | *number*                                                     | :heavy_check_mark:                                           | The SteamSets score.                                         |