# TrafficReports

## Example Usage

```typescript
import { TrafficReports } from "@steamsets/client-ts/models/components";

let value: TrafficReports = {
  spam: 33523,
  total: 414898,
};
```

## Fields

| Field                                         | Type                                          | Required                                      | Description                                   |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| `spam`                                        | *number*                                      | :heavy_check_mark:                            | Of them, contact-form spam and scanner probes |
| `total`                                       | *number*                                      | :heavy_check_mark:                            | I'm a person reports in the last 7 days       |