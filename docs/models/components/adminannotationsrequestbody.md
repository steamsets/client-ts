# AdminAnnotationsRequestBody

## Example Usage

```typescript
import { AdminAnnotationsRequestBody } from "@steamsets/client-ts/models/components";

let value: AdminAnnotationsRequestBody = {
  areas: [],
  from: new Date("2025-08-14T19:54:54.831Z"),
  to: new Date("2024-05-11T05:14:00.324Z"),
};
```

## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `areas`                                                                                              | [components.Areas](../../models/components/areas.md)[]                                               | :heavy_check_mark:                                                                                   | The admin areas the charts show; only changes to them come back                                      |
| `from`                                                                                               | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)        | :heavy_check_mark:                                                                                   | The window's start                                                                                   |
| `to`                                                                                                 | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)        | :heavy_check_mark:                                                                                   | The window's end, at most 30 days after from. It rounds up to the minute: answers are kept a minute. |