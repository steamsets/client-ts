# AdminAnnotationsResponseBody

## Example Usage

```typescript
import { AdminAnnotationsResponseBody } from "@steamsets/client-ts/models/components";

let value: AdminAnnotationsResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/AdminAnnotationsResponseBody.json",
  annotations: [],
  sources: [
    {
      name: "cloudflare",
      state: "off",
      truncated: true,
    },
  ],
};
```

## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            | Example                                                                                |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                         | *string*                                                                               | :heavy_minus_sign:                                                                     | A URL to the JSON Schema for this object.                                              | https://api.steamsets.com/schemas/AdminAnnotationsResponseBody.json                    |
| `annotations`                                                                          | [components.AdminAnnotation](../../models/components/adminannotation.md)[]             | :heavy_check_mark:                                                                     | Oldest first                                                                           |                                                                                        |
| `sources`                                                                              | [components.AdminAnnotationSource](../../models/components/adminannotationsource.md)[] | :heavy_check_mark:                                                                     | Each source the areas asked, and how it did                                            |                                                                                        |