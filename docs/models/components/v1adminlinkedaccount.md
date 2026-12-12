# V1AdminLinkedAccount

## Example Usage

```typescript
import { V1AdminLinkedAccount } from "@steamsets/client-ts/models/components";

let value: V1AdminLinkedAccount = {
  account: null,
  matches: [
    {
      holders: 2,
      kind: "hw",
      lastSeen: new Date("2026-12-01T12:00:00Z"),
      sessions: 4,
    },
  ],
};
```

## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `account`                                                                                      | [components.LeaderboardAccount](../../models/components/leaderboardaccount.md)                 | :heavy_check_mark:                                                                             | N/A                                                                                            |
| `matches`                                                                                      | [components.V1AdminLinkedAccountMatch](../../models/components/v1adminlinkedaccountmatch.md)[] | :heavy_check_mark:                                                                             | Every key the two accounts share, strongest first                                              |