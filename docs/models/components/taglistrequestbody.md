# TagListRequestBody

## Example Usage

```typescript
import { TagListRequestBody } from "@steamsets/client-ts/models/components";

let value: TagListRequestBody = {
  cursor: "bcl_red",
};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           | Example                                                               |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `cursor`                                                              | *string*                                                              | :heavy_minus_sign:                                                    | The nextCursor of the previous page. Leave it out for the first page. | bcl_red                                                               |
| `limit`                                                               | *number*                                                              | :heavy_minus_sign:                                                    | Tags per page.                                                        | 5000                                                                  |