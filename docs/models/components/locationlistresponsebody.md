# LocationListResponseBody

## Example Usage

```typescript
import { LocationListResponseBody } from "@steamsets/client-ts/models/components";

let value: LocationListResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/LocationListResponseBody.json",
  locations: [],
  nextCursor: "<value>",
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    | Example                                                                        |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `dollarSchema`                                                                 | *string*                                                                       | :heavy_minus_sign:                                                             | A URL to the JSON Schema for this object.                                      | https://api.steamsets.com/schemas/LocationListResponseBody.json                |
| `locations`                                                                    | [components.LocationListEntry](../../models/components/locationlistentry.md)[] | :heavy_check_mark:                                                             | Regions and countries, the states of a country, or the cities of a state.      |                                                                                |
| `nextCursor`                                                                   | *string*                                                                       | :heavy_check_mark:                                                             | Send it as cursor for the next page. Null on the last page.                    |                                                                                |