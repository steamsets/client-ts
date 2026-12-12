# AdminTrafficResponseBody

## Example Usage

```typescript
import { AdminTrafficResponseBody } from "@steamsets/client-ts/models/components";

let value: AdminTrafficResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/AdminTrafficResponseBody.json",
  bucket: "hour",
  bucketStartsAt: [
    new Date("2025-04-02T05:32:59.072Z"),
    new Date("2024-05-28T05:04:21.812Z"),
    new Date("2026-04-24T07:43:02.344Z"),
  ],
  crawlerPages: 205489,
  crawlers: [
    {
      ips: 112399,
      operator: "Anthropic",
      pages: 105933,
      token: "ClaudeBot",
    },
  ],
  edge: {
    blocked: 783213,
    blockedLastHour: 473975,
    challenged: 658057,
    challengedLastHour: 895944,
  },
  endAt: new Date("2026-02-03T06:55:01.646Z"),
  lastHour: {
    crawlers: 253883,
    noJs: 709036,
    people: 989503,
    ranJs: 322278,
    total: 466010,
  },
  range: "1h",
  series: {
    blocked: [
      580296,
      285592,
      56644,
    ],
    challenged: [],
    crawlerPages: [
      824625,
      202555,
      5156,
    ],
    noJsIps: [],
    noJsPages: [],
    people: [
      128564,
      769184,
    ],
  },
  startAt: new Date("2025-04-23T00:01:11.803Z"),
  waves: [
    {
      at: new Date("2024-04-19T15:28:38.011Z"),
      ips: 612389,
      pages: 320573,
    },
  ],
  window: {
    crawlers: 392500,
    noJs: 935546,
    people: 675636,
    ranJs: 33863,
    total: 255371,
  },
};
```

## Fields

| Field                                                                                                  | Type                                                                                                   | Required                                                                                               | Description                                                                                            | Example                                                                                                |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `dollarSchema`                                                                                         | *string*                                                                                               | :heavy_minus_sign:                                                                                     | A URL to the JSON Schema for this object.                                                              | https://api.steamsets.com/schemas/AdminTrafficResponseBody.json                                        |
| `bucket`                                                                                               | [components.AdminTrafficResponseBodyBucket](../../models/components/admintrafficresponsebodybucket.md) | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `bucketStartsAt`                                                                                       | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)[]        | :heavy_check_mark:                                                                                     | The start of each bucket of the series; the first and the last can be partial                          |                                                                                                        |
| `crawlerPages`                                                                                         | *number*                                                                                               | :heavy_check_mark:                                                                                     | Page loads from declared crawlers in the window                                                        |                                                                                                        |
| `crawlers`                                                                                             | [components.TrafficCrawler](../../models/components/trafficcrawler.md)[]                               | :heavy_check_mark:                                                                                     | The declared crawlers with the most page loads, at most 10                                             |                                                                                                        |
| `edge`                                                                                                 | [components.TrafficEdge](../../models/components/trafficedge.md)                                       | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `endAt`                                                                                                | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)          | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `humanCookieAt`                                                                                        | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)          | :heavy_minus_sign:                                                                                     | The first request with the human cookie, when it falls in the window                                   |                                                                                                        |
| `lastHour`                                                                                             | [components.TrafficAudience](../../models/components/trafficaudience.md)                               | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `range`                                                                                                | [components.AdminTrafficResponseBodyRange](../../models/components/admintrafficresponsebodyrange.md)   | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `series`                                                                                               | [components.TrafficSeries](../../models/components/trafficseries.md)                                   | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `startAt`                                                                                              | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)          | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `waves`                                                                                                | [components.TrafficWave](../../models/components/trafficwave.md)[]                                     | :heavy_check_mark:                                                                                     | Buckets with more than 3 times the window's median IPs without the app, at most 3, in time order       |                                                                                                        |
| `window`                                                                                               | [components.TrafficAudience](../../models/components/trafficaudience.md)                               | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |