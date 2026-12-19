# TrafficSuggestionLanding

## Example Usage

```typescript
import { TrafficSuggestionLanding } from "@steamsets/client-ts/models/components";

let value: TrafficSuggestionLanding = {
  action: "block",
  cap: 284384,
  expressionAfter: "<value>",
  expressionBefore: "<value>",
  op: "network_list",
  ruleId: "<id>",
  ruleName: "<value>",
};
```

## Fields

| Field                                                          | Type                                                           | Required                                                       | Description                                                    | Example                                                        |
| -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| `action`                                                       | *string*                                                       | :heavy_check_mark:                                             | N/A                                                            | block                                                          |
| `cap`                                                          | *number*                                                       | :heavy_check_mark:                                             | Cloudflare's expression length limit                           |                                                                |
| `expressionAfter`                                              | *string*                                                       | :heavy_check_mark:                                             | Empty for a list, a deleted rule, or a rule that changed shape |                                                                |
| `expressionBefore`                                             | *string*                                                       | :heavy_check_mark:                                             | N/A                                                            |                                                                |
| `op`                                                           | [components.Op](../../models/components/op.md)                 | :heavy_check_mark:                                             | N/A                                                            |                                                                |
| `ruleId`                                                       | *string*                                                       | :heavy_check_mark:                                             | N/A                                                            |                                                                |
| `ruleName`                                                     | *string*                                                       | :heavy_check_mark:                                             | N/A                                                            |                                                                |