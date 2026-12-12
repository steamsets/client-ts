# TrafficSuggestionState

## Example Usage

```typescript
import { TrafficSuggestionState } from "@steamsets/client-ts/models/components";

let value: TrafficSuggestionState = {
  by: "<value>",
  note: "<value>",
  phase: "snoozed",
  reason: "<value>",
  reopenAtPages: 416018,
};
```

## Fields

| Field                                                                                                                  | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `applyAt`                                                                                                              | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                          | :heavy_minus_sign:                                                                                                     | scheduled: when it applies on its own                                                                                  |
| `at`                                                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                          | :heavy_minus_sign:                                                                                                     | N/A                                                                                                                    |
| `by`                                                                                                                   | *string*                                                                                                               | :heavy_check_mark:                                                                                                     | auto for the run, or the staff member                                                                                  |
| `note`                                                                                                                 | *string*                                                                                                               | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |
| `phase`                                                                                                                | [components.Phase](../../models/components/phase.md)                                                                   | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |
| `reason`                                                                                                               | *string*                                                                                                               | :heavy_check_mark:                                                                                                     | dismissed: real_people, handled_elsewhere, wrong_data, other or undone; expired: quiet, covered or collateral_appeared |
| `reopenAtPages`                                                                                                        | *number*                                                                                                               | :heavy_check_mark:                                                                                                     | dismissed: the page loads in 24 hours that reopen it                                                                   |
| `until`                                                                                                                | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                          | :heavy_minus_sign:                                                                                                     | snoozed: when it returns; applied: when its hold ends, absent for good                                                 |