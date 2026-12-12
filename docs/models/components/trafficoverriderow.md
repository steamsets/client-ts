# TrafficOverrideRow

## Example Usage

```typescript
import { TrafficOverrideRow } from "@steamsets/client-ts/models/components";

let value: TrafficOverrideRow = {
  action: "pardon",
  by: "<value>",
  until: new Date("2024-05-02T16:27:51.536Z"),
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `action`                                                                                      | [components.TrafficOverrideRowAction](../../models/components/trafficoverriderowaction.md)    | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `by`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `until`                                                                                       | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |