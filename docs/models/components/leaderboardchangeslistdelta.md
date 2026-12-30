# LeaderboardChangesListDelta

## Example Usage

```typescript
import { LeaderboardChangesListDelta } from "@steamsets/client-ts/models/components";

let value: LeaderboardChangesListDelta = {
  delta: 100,
  new: 1100,
  old: 1200,
};
```

## Fields

| Field                                                | Type                                                 | Required                                             | Description                                          | Example                                              |
| ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `delta`                                              | *number*                                             | :heavy_check_mark:                                   | Positive is better. For rank, that is old minus new. | 100                                                  |
| `new`                                                | *number*                                             | :heavy_check_mark:                                   | At the end of the window.                            | 1100                                                 |
| `old`                                                | *number*                                             | :heavy_check_mark:                                   | At the start of the window.                          | 1200                                                 |