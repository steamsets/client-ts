# AdminTrafficClusterResponseBody

## Example Usage

```typescript
import { AdminTrafficClusterResponseBody } from "@steamsets/client-ts/models/components";

let value: AdminTrafficClusterResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/AdminTrafficClusterResponseBody.json",
  beaconSeries: [
    268388,
    479236,
    980469,
  ],
  bucket: "5m",
  bucketStartsAt: [
    new Date("2026-02-26T00:09:17.595Z"),
    new Date("2025-06-21T10:59:19.833Z"),
  ],
  countries: [],
  device: "Desktop",
  endAt: new Date("2026-03-15T18:55:47.755Z"),
  facts: {
    beacons: 183844,
    countries: 630937,
    devTools: 822423,
    human: 194184,
    ipRatio: 5308.2,
    ips: 979109,
    medianIps: 9503.48,
    networks: 277733,
    noPlugins: 240442,
    pages: 822597,
    ranges: 700981,
    refused: 588498,
    signedIn: 597606,
    softwareGpu: 856413,
    webDriver: 281013,
  },
  networks: [
    {
      ips: 963810,
      name: "Cox Communications, LLC",
    },
  ],
  paths: [],
  range: "24h",
  requests: [],
  signals: [],
  startAt: new Date("2025-02-23T13:56:04.094Z"),
  userAgents: [
    {
      beacons: 536423,
      userAgent: "<value>",
    },
  ],
};
```

## Fields

| Field                                                                                                                | Type                                                                                                                 | Required                                                                                                             | Description                                                                                                          | Example                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                                       | *string*                                                                                                             | :heavy_minus_sign:                                                                                                   | A URL to the JSON Schema for this object.                                                                            | https://api.steamsets.com/schemas/AdminTrafficClusterResponseBody.json                                               |
| `beaconSeries`                                                                                                       | *number*[]                                                                                                           | :heavy_check_mark:                                                                                                   | Beacons per bucket                                                                                                   |                                                                                                                      |
| `bucket`                                                                                                             | [components.AdminTrafficClusterResponseBodyBucket](../../models/components/admintrafficclusterresponsebodybucket.md) | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |                                                                                                                      |
| `bucketStartsAt`                                                                                                     | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)[]                      | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |                                                                                                                      |
| `countries`                                                                                                          | [components.TrafficCountry](../../models/components/trafficcountry.md)[]                                             | :heavy_check_mark:                                                                                                   | The 6 countries with the most beacons                                                                                |                                                                                                                      |
| `device`                                                                                                             | *string*                                                                                                             | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |                                                                                                                      |
| `endAt`                                                                                                              | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                        | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |                                                                                                                      |
| `facts`                                                                                                              | [components.TrafficClusterFacts](../../models/components/trafficclusterfacts.md)                                     | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |                                                                                                                      |
| `networks`                                                                                                           | [components.TrafficNetwork](../../models/components/trafficnetwork.md)[]                                             | :heavy_check_mark:                                                                                                   | The 8 networks with the most of its IPs                                                                              |                                                                                                                      |
| `paths`                                                                                                              | [components.TrafficPath](../../models/components/trafficpath.md)[]                                                   | :heavy_check_mark:                                                                                                   | The 6 pages its IPs load most                                                                                        |                                                                                                                      |
| `range`                                                                                                              | [components.AdminTrafficClusterResponseBodyRange](../../models/components/admintrafficclusterresponsebodyrange.md)   | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |                                                                                                                      |
| `requests`                                                                                                           | [components.TrafficRequestRow](../../models/components/trafficrequestrow.md)[]                                       | :heavy_check_mark:                                                                                                   | Its IPs' 6 latest page loads                                                                                         |                                                                                                                      |
| `signals`                                                                                                            | [components.TrafficSignal](../../models/components/trafficsignal.md)[]                                               | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |                                                                                                                      |
| `startAt`                                                                                                            | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                        | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |                                                                                                                      |
| `userAgents`                                                                                                         | [components.TrafficUserAgentUse](../../models/components/trafficuseragentuse.md)[]                                   | :heavy_check_mark:                                                                                                   | The user agents its beacons sent, most first, at most 3                                                              |                                                                                                                      |