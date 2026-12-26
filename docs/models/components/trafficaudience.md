# TrafficAudience

## Example Usage

```typescript
import { TrafficAudience } from "@steamsets/client-ts/models/components";

let value: TrafficAudience = {
  crawlers: 620941,
  noJs: 359085,
  people: 44743,
  ranJs: 66247,
  total: 499569,
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `crawlers`                                                                   | *number*                                                                     | :heavy_check_mark:                                                           | IPs of clients that declare a crawler, an HTTP library or a headless browser |
| `noJs`                                                                       | *number*                                                                     | :heavy_check_mark:                                                           | IPs that loaded pages and never ran the app                                  |
| `people`                                                                     | *number*                                                                     | :heavy_check_mark:                                                           | IPs of visitors who are signed in or hold the human cookie                   |
| `ranJs`                                                                      | *number*                                                                     | :heavy_check_mark:                                                           | IPs that ran the app and never proved a person                               |
| `total`                                                                      | *number*                                                                     | :heavy_check_mark:                                                           | Every IP that reached steamsets.com                                          |