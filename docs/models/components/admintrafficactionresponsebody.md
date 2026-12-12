# AdminTrafficActionResponseBody

## Example Usage

```typescript
import { AdminTrafficActionResponseBody } from "@steamsets/client-ts/models/components";

let value: AdminTrafficActionResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/AdminTrafficActionResponseBody.json",
  changed: true,
};
```

## Fields

| Field                                                                                                    | Type                                                                                                     | Required                                                                                                 | Description                                                                                              | Example                                                                                                  |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                           | *string*                                                                                                 | :heavy_minus_sign:                                                                                       | A URL to the JSON Schema for this object.                                                                | https://api.steamsets.com/schemas/AdminTrafficActionResponseBody.json                                    |
| `changed`                                                                                                | *boolean*                                                                                                | :heavy_check_mark:                                                                                       | False when there was nothing to change, like a crawler the rule already blocks or a rule already deleted |                                                                                                          |
| `ruleOp`                                                                                                 | [components.RuleOp](../../models/components/ruleop.md)                                                   | :heavy_minus_sign:                                                                                       | What the sync did to the cluster rule                                                                    |                                                                                                          |
| `until`                                                                                                  | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)            | :heavy_minus_sign:                                                                                       | When the override ends                                                                                   |                                                                                                          |