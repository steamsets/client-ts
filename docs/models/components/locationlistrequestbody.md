# LocationListRequestBody

## Example Usage

```typescript
import { LocationListRequestBody } from "@steamsets/client-ts/models/components";

let value: LocationListRequestBody = {
  country: "DE",
  cursor: "city:Munich",
  state: "02",
};
```

## Fields

| Field                                                                                                                | Type                                                                                                                 | Required                                                                                                             | Description                                                                                                          | Example                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `country`                                                                                                            | *string*                                                                                                             | :heavy_minus_sign:                                                                                                   | An ISO 3166-1 alpha-2 country code: list the states of that country. Leave it out to list the regions and countries. | DE                                                                                                                   |
| `cursor`                                                                                                             | *string*                                                                                                             | :heavy_minus_sign:                                                                                                   | The nextCursor of the previous page, sent with the same country and state. Leave it out for the first page.          | city:Munich                                                                                                          |
| `limit`                                                                                                              | *number*                                                                                                             | :heavy_minus_sign:                                                                                                   | Places per page.                                                                                                     | 1000                                                                                                                 |
| `state`                                                                                                              | *string*                                                                                                             | :heavy_minus_sign:                                                                                                   | Steam's code of a state of the country: list the cities of that state. It needs country.                             | 02                                                                                                                   |