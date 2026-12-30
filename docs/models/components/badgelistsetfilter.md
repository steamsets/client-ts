# BadgeListSetFilter

## Example Usage

```typescript
import { BadgeListSetFilter } from "@steamsets/client-ts/models/components";

let value: BadgeListSetFilter = {};
```

## Fields

| Field                                               | Type                                                | Required                                            | Description                                         |
| --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- |
| `hasAll`                                            | *string*[]                                          | :heavy_minus_sign:                                  | Keep badges that have every one of these values.    |
| `hasAny`                                            | *string*[]                                          | :heavy_minus_sign:                                  | Keep badges that have at least one of these values. |
| `hasNone`                                           | *string*[]                                          | :heavy_minus_sign:                                  | Remove badges that have any of these values.        |