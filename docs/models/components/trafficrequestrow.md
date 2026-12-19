# TrafficRequestRow

## Example Usage

```typescript
import { TrafficRequestRow } from "@steamsets/client-ts/models/components";

let value: TrafficRequestRow = {
  at: new Date("2024-11-03T13:19:33.374Z"),
  country: "Mauritania",
  ip: "3d11:e7df:043a:4f18:04cc:5024:96be:b7a1",
  network: "<value>",
  path: "/proc",
  status: 706110,
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `at`                                                                                          | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `country`                                                                                     | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `ip`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `network`                                                                                     | *string*                                                                                      | :heavy_check_mark:                                                                            | Empty when the edge saw the IP in no minute of the window                                     |
| `path`                                                                                        | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `status`                                                                                      | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |