# AdminEventsListRequestBodyEnv

Only the Steam Levels events of this environment. dev includes the events from before Levels named one. Absent lists every environment.

## Example Usage

```typescript
import { AdminEventsListRequestBodyEnv } from "@steamsets/client-ts/models/components";

let value: AdminEventsListRequestBodyEnv = "prod";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"prod" | "dev" | Unrecognized<string>
```