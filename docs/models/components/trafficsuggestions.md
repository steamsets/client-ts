# TrafficSuggestions

## Example Usage

```typescript
import { TrafficSuggestions } from "@steamsets/client-ts/models/components";

let value: TrafficSuggestions = {
  auto: false,
  autoAppliedToday: 541089,
  autoPerDay: 543791,
  idea: "<value>",
  note: "<value>",
  rows: [],
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `auto`                                                                                        | *boolean*                                                                                     | :heavy_check_mark:                                                                            | The bot_scorer_suggestions_auto kill switch                                                   |
| `autoAppliedToday`                                                                            | *number*                                                                                      | :heavy_check_mark:                                                                            | Applied on their own in the last 24 hours                                                     |
| `autoPerDay`                                                                                  | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `error`                                                                                       | *string*                                                                                      | :heavy_minus_sign:                                                                            | Why the suggestions could not be read; the rest is empty then                                 |
| `idea`                                                                                        | *string*                                                                                      | :heavy_check_mark:                                                                            | The analyst's detector idea                                                                   |
| `note`                                                                                        | *string*                                                                                      | :heavy_check_mark:                                                                            | The analyst's daily note                                                                      |
| `noteAt`                                                                                      | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `rows`                                                                                        | [components.TrafficSuggestionRow](../../models/components/trafficsuggestionrow.md)[]          | :heavy_check_mark:                                                                            | Every open suggestion and the last 7 days of closed ones, busiest first                       |
| `runAt`                                                                                       | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | The latest run                                                                                |