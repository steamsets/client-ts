# TrafficSuggestionEvidence

## Example Usage

```typescript
import { TrafficSuggestionEvidence } from "@steamsets/client-ts/models/components";

let value: TrafficSuggestionEvidence = {
  facts: {},
  ips: 161780,
  labels: {
    "key": "<value>",
  },
  pages: 877380,
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `facts`                                                                                       | Record<string, *number*>                                                                      | :heavy_check_mark:                                                                            | The detector's other figures by key, such as countries, ran_app_ips or share_bp               |
| `from`                                                                                        | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `ips`                                                                                         | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `labels`                                                                                      | Record<string, *string*>                                                                      | :heavy_check_mark:                                                                            | Its names by key: name (a network), token, user_agent, accept_language, rule                  |
| `pages`                                                                                       | *number*                                                                                      | :heavy_check_mark:                                                                            | Page loads in the 24 hours before the run that Apply would stop                               |
| `to`                                                                                          | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |