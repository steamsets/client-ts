# TrafficClusterFacts

## Example Usage

```typescript
import { TrafficClusterFacts } from "@steamsets/client-ts/models/components";

let value: TrafficClusterFacts = {
  beacons: 523686,
  countries: 323529,
  devTools: 274995,
  human: 801015,
  ipRatio: 3529.87,
  ips: 527564,
  medianIps: 6678.79,
  networks: 769209,
  noPlugins: 107012,
  pages: 253900,
  ranges: 561805,
  refused: 690066,
  signedIn: 160174,
  softwareGpu: 276940,
  webDriver: 721636,
};
```

## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `beacons`                                                                                 | *number*                                                                                  | :heavy_check_mark:                                                                        | N/A                                                                                       |
| `countries`                                                                               | *number*                                                                                  | :heavy_check_mark:                                                                        | N/A                                                                                       |
| `devTools`                                                                                | *number*                                                                                  | :heavy_check_mark:                                                                        | Beacons that showed the DevTools tell                                                     |
| `human`                                                                                   | *number*                                                                                  | :heavy_check_mark:                                                                        | Beacons with the human cookie                                                             |
| `ipRatio`                                                                                 | *number*                                                                                  | :heavy_check_mark:                                                                        | This cluster's IPs as a multiple of that median                                           |
| `ips`                                                                                     | *number*                                                                                  | :heavy_check_mark:                                                                        | N/A                                                                                       |
| `medianIps`                                                                               | *number*                                                                                  | :heavy_check_mark:                                                                        | The site's median IPs per device, from the cluster scorer's latest verdict; 0 without one |
| `networks`                                                                                | *number*                                                                                  | :heavy_check_mark:                                                                        | Networks the cluster's IPs sit in                                                         |
| `noPlugins`                                                                               | *number*                                                                                  | :heavy_check_mark:                                                                        | N/A                                                                                       |
| `pages`                                                                                   | *number*                                                                                  | :heavy_check_mark:                                                                        | Page loads from the cluster's IPs                                                         |
| `ranges`                                                                                  | *number*                                                                                  | :heavy_check_mark:                                                                        | IPv4 /24 and IPv6 /64 ranges                                                              |
| `refused`                                                                                 | *number*                                                                                  | :heavy_check_mark:                                                                        | Of them, the ones answered 403                                                            |
| `signedIn`                                                                                | *number*                                                                                  | :heavy_check_mark:                                                                        | Beacons from signed-in visitors                                                           |
| `softwareGpu`                                                                             | *number*                                                                                  | :heavy_check_mark:                                                                        | Beacons that rendered on SwiftShader, a GPU in software                                   |
| `webDriver`                                                                               | *number*                                                                                  | :heavy_check_mark:                                                                        | N/A                                                                                       |