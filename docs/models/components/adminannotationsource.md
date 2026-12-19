# AdminAnnotationSource

## Example Usage

```typescript
import { AdminAnnotationSource } from "@steamsets/client-ts/models/components";

let value: AdminAnnotationSource = {
  name: "cloudflare",
  state: "ok",
  truncated: false,
};
```

## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    | Example                                                                                        |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `error`                                                                                        | *string*                                                                                       | :heavy_minus_sign:                                                                             | Why it failed                                                                                  |                                                                                                |
| `name`                                                                                         | *string*                                                                                       | :heavy_check_mark:                                                                             | N/A                                                                                            | cloudflare                                                                                     |
| `state`                                                                                        | [components.AdminAnnotationSourceState](../../models/components/adminannotationsourcestate.md) | :heavy_check_mark:                                                                             | off: what the source reads with is not set, such as a token                                    |                                                                                                |
| `truncated`                                                                                    | *boolean*                                                                                      | :heavy_check_mark:                                                                             | The window held more records than the source reads, so the oldest are missing                  |                                                                                                |