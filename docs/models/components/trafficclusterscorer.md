# TrafficClusterScorer

## Example Usage

```typescript
import { TrafficClusterScorer } from "@steamsets/client-ts/models/components";

let value: TrafficClusterScorer = {
  action: "managed_challenge",
  enforce: true,
  holdHours: 652132,
};
```

## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `action`                                                                                       | [components.TrafficClusterScorerAction](../../models/components/trafficclusterscoreraction.md) | :heavy_check_mark:                                                                             | N/A                                                                                            |
| `enforce`                                                                                      | *boolean*                                                                                      | :heavy_check_mark:                                                                             | The bot_scorer_cluster_enforce kill switch                                                     |
| `holdHours`                                                                                    | *number*                                                                                       | :heavy_check_mark:                                                                             | N/A                                                                                            |