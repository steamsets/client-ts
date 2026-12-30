# BadgeListAppFilter

## Example Usage

```typescript
import { BadgeListAppFilter } from "@steamsets/client-ts/models/components";

let value: BadgeListAppFilter = {};
```

## Fields

| Field                             | Type                              | Required                          | Description                       |
| --------------------------------- | --------------------------------- | --------------------------------- | --------------------------------- |
| `is`                              | *number*[]                        | :heavy_minus_sign:                | Keep badges of one of these apps. |
| `isNot`                           | *number*[]                        | :heavy_minus_sign:                | Remove badges of these apps.      |