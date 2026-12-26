# TrafficEdge

## Example Usage

```typescript
import { TrafficEdge } from "@steamsets/client-ts/models/components";

let value: TrafficEdge = {
  blocked: 544915,
  blockedLastHour: 198427,
  challenged: 544426,
  challengedLastHour: 870986,
};
```

## Fields

| Field                                                         | Type                                                          | Required                                                      | Description                                                   |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `blocked`                                                     | *number*                                                      | :heavy_check_mark:                                            | Requests Cloudflare blocked on steamsets.com in the window    |
| `blockedLastHour`                                             | *number*                                                      | :heavy_check_mark:                                            | N/A                                                           |
| `challenged`                                                  | *number*                                                      | :heavy_check_mark:                                            | Requests Cloudflare challenged on steamsets.com in the window |
| `challengedLastHour`                                          | *number*                                                      | :heavy_check_mark:                                            | N/A                                                           |