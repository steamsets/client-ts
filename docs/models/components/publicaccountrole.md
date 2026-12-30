# PublicAccountRole

## Example Usage

```typescript
import { PublicAccountRole } from "@steamsets/client-ts/models/components";

let value: PublicAccountRole = {
  extras: {
    "key": "<value>",
  },
  rating: 531972,
  role: "donator",
};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                | Example                                                                    |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `extras`                                                                   | Record<string, *any*>                                                      | :heavy_check_mark:                                                         | What the role adds, such as a label or a color. Null when it adds nothing. |                                                                            |
| `rating`                                                                   | *number*                                                                   | :heavy_check_mark:                                                         | Higher ratings show first.                                                 |                                                                            |
| `role`                                                                     | *string*                                                                   | :heavy_check_mark:                                                         | The role slug.                                                             | donator                                                                    |