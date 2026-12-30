# BadgeListIntFilter

## Example Usage

```typescript
import { BadgeListIntFilter } from "@steamsets/client-ts/models/components";

let value: BadgeListIntFilter = {};
```

## Fields

| Field                                                               | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `gt`                                                                | *number*                                                            | :heavy_minus_sign:                                                  | Keep badges where the field is greater than this value.             |
| `gte`                                                               | *number*                                                            | :heavy_minus_sign:                                                  | Keep badges where the field is greater than or equal to this value. |
| `is`                                                                | *number*[]                                                          | :heavy_minus_sign:                                                  | Keep badges where the field equals one of the values.               |
| `isNot`                                                             | *number*[]                                                          | :heavy_minus_sign:                                                  | Remove badges where the field equals one of the values.             |
| `lt`                                                                | *number*                                                            | :heavy_minus_sign:                                                  | Keep badges where the field is less than this value.                |
| `lte`                                                               | *number*                                                            | :heavy_minus_sign:                                                  | Keep badges where the field is less than or equal to this value.    |