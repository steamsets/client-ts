# V1AdminLinkedAccountsHiddenKey

## Example Usage

```typescript
import { V1AdminLinkedAccountsHiddenKey } from "@steamsets/client-ts/models/components";

let value: V1AdminLinkedAccountsHiddenKey = {
  holders: 140,
  kind: "network",
};
```

## Fields

| Field                                                                                                          | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    | Example                                                                                                        |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `holders`                                                                                                      | *number*                                                                                                       | :heavy_check_mark:                                                                                             | How many accounts hold it                                                                                      | 140                                                                                                            |
| `kind`                                                                                                         | [components.V1AdminLinkedAccountsHiddenKeyKind](../../models/components/v1adminlinkedaccountshiddenkeykind.md) | :heavy_check_mark:                                                                                             | The kind of key                                                                                                | network                                                                                                        |