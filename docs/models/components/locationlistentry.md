# LocationListEntry

## Example Usage

```typescript
import { LocationListEntry } from "@steamsets/client-ts/models/components";

let value: LocationListEntry = {
  city: "Munich",
  country: "DE",
  inRegion: "Europe",
  kind: "country",
  name: "Bayern",
  region: "Europe",
  state: "02",
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          | Example                                                                              |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `city`                                                                               | *string*                                                                             | :heavy_minus_sign:                                                                   | The city name, unique in its state. Set on a city.                                   | Munich                                                                               |
| `country`                                                                            | *string*                                                                             | :heavy_minus_sign:                                                                   | The ISO 3166-1 alpha-2 country code. Set on a country, state and city.               | DE                                                                                   |
| `inRegion`                                                                           | *string*                                                                             | :heavy_minus_sign:                                                                   | The region of a country, for grouping. Send only country to the leaderboards.        | Europe                                                                               |
| `kind`                                                                               | [components.LocationListEntryKind](../../models/components/locationlistentrykind.md) | :heavy_check_mark:                                                                   | What the entry is.                                                                   |                                                                                      |
| `name`                                                                               | *string*                                                                             | :heavy_check_mark:                                                                   | N/A                                                                                  | Bayern                                                                               |
| `region`                                                                             | *string*                                                                             | :heavy_minus_sign:                                                                   | The region. Set on a region.                                                         | Europe                                                                               |
| `state`                                                                              | *string*                                                                             | :heavy_minus_sign:                                                                   | Steam's code of the state. Set on a state and city.                                  | 02                                                                                   |