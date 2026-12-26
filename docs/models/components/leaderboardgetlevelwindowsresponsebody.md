# LeaderboardGetLevelWindowsResponseBody

## Example Usage

```typescript
import { LeaderboardGetLevelWindowsResponseBody } from "@steamsets/client-ts/models/components";

let value: LeaderboardGetLevelWindowsResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/LeaderboardGetLevelWindowsResponseBody.json",
  accounts: [],
  levels: [
    {
      level: 300,
      rank: 41250,
    },
  ],
};
```

## Fields

| Field                                                                                                          | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    | Example                                                                                                        |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                                 | *string*                                                                                                       | :heavy_minus_sign:                                                                                             | A URL to the JSON Schema for this object.                                                                      | https://api.steamsets.com/schemas/LeaderboardGetLevelWindowsResponseBody.json                                  |
| `accounts`                                                                                                     | [components.LeaderboardGetLevelWindowsAccount](../../models/components/leaderboardgetlevelwindowsaccount.md)[] | :heavy_check_mark:                                                                                             | The accounts around every level's rank, each once, in rank order.                                              |                                                                                                                |
| `levels`                                                                                                       | [components.LeaderboardGetLevelWindowsLevel](../../models/components/leaderboardgetlevelwindowslevel.md)[]     | :heavy_check_mark:                                                                                             | Each level in the range that has a rank, in level order.                                                       |                                                                                                                |