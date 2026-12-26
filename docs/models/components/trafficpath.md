# TrafficPath

## Example Usage

```typescript
import { TrafficPath } from "@steamsets/client-ts/models/components";

let value: TrafficPath = {
  pages: 308508,
  path: "/apps/<id>/owners",
};
```

## Fields

| Field                                      | Type                                       | Required                                   | Description                                | Example                                    |
| ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ |
| `pages`                                    | *number*                                   | :heavy_check_mark:                         | N/A                                        |                                            |
| `path`                                     | *string*                                   | :heavy_check_mark:                         | Numbers of 3 or more digits folded to <id> | /apps/<id>/owners                          |