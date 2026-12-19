# TrafficWave

## Example Usage

```typescript
import { TrafficWave } from "@steamsets/client-ts/models/components";

let value: TrafficWave = {
  at: new Date("2026-08-26T16:30:27.615Z"),
  ips: 427520,
  pages: 543256,
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `at`                                                                                          | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | The bucket's start                                                                            |
| `ips`                                                                                         | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `pages`                                                                                       | *number*                                                                                      | :heavy_check_mark:                                                                            | Page loads without the app in the bucket                                                      |