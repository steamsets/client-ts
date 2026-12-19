# TrafficSeries

## Example Usage

```typescript
import { TrafficSeries } from "@steamsets/client-ts/models/components";

let value: TrafficSeries = {
  blocked: [
    374876,
    835641,
  ],
  challenged: [
    236617,
    253859,
  ],
  crawlerPages: [],
  noJsIps: [
    229568,
  ],
  noJsPages: [
    412286,
    248857,
    690189,
  ],
  people: [
    335248,
    130263,
    266934,
  ],
};
```

## Fields

| Field                                        | Type                                         | Required                                     | Description                                  |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| `blocked`                                    | *number*[]                                   | :heavy_check_mark:                           | Requests Cloudflare blocked per bucket       |
| `challenged`                                 | *number*[]                                   | :heavy_check_mark:                           | Requests Cloudflare challenged per bucket    |
| `crawlerPages`                               | *number*[]                                   | :heavy_check_mark:                           | Page loads from declared crawlers per bucket |
| `noJsIps`                                    | *number*[]                                   | :heavy_check_mark:                           | N/A                                          |
| `noJsPages`                                  | *number*[]                                   | :heavy_check_mark:                           | Page loads that never ran the app per bucket |
| `people`                                     | *number*[]                                   | :heavy_check_mark:                           | Distinct people per bucket                   |