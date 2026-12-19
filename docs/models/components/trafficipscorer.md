# TrafficIPScorer

## Example Usage

```typescript
import { TrafficIPScorer } from "@steamsets/client-ts/models/components";

let value: TrafficIPScorer = {
  enforce: true,
  holdHours: 998172,
  paused: false,
};
```

## Fields

| Field                                     | Type                                      | Required                                  | Description                               |
| ----------------------------------------- | ----------------------------------------- | ----------------------------------------- | ----------------------------------------- |
| `enforce`                                 | *boolean*                                 | :heavy_check_mark:                        | N/A                                       |
| `holdHours`                               | *number*                                  | :heavy_check_mark:                        | N/A                                       |
| `paused`                                  | *boolean*                                 | :heavy_check_mark:                        | Paused from Discord: both lists are empty |