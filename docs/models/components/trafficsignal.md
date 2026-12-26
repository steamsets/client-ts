# TrafficSignal

## Example Usage

```typescript
import { TrafficSignal } from "@steamsets/client-ts/models/components";

let value: TrafficSignal = {
  beacons: 804994,
  signal: "hardware",
  value: "1920x1080",
};
```

## Fields

| Field                                                  | Type                                                   | Required                                               | Description                                            | Example                                                |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| `beacons`                                              | *number*                                               | :heavy_check_mark:                                     | Beacons with that value                                |                                                        |
| `signal`                                               | [components.Signal](../../models/components/signal.md) | :heavy_check_mark:                                     | N/A                                                    |                                                        |
| `value`                                                | *string*                                               | :heavy_check_mark:                                     | The most common value                                  | 1920x1080                                              |