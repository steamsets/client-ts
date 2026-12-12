# TrafficSuggestionCollateral

## Example Usage

```typescript
import { TrafficSuggestionCollateral } from "@steamsets/client-ts/models/components";

let value: TrafficSuggestionCollateral = {
  humanIps: 385528,
  signedInIps: 590638,
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `from`                                                                                        | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `humanIps`                                                                                    | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `humanSince`                                                                                  | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | The first request with the human cookie, when the window reaches back before it               |
| `signedInIps`                                                                                 | *number*                                                                                      | :heavy_check_mark:                                                                            | For a crawler, the visitors its operator's product sent who were people                       |