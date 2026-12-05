# Env

Only the Steam Levels events of this environment. dev includes the events from before Levels named one. Absent counts every environment.

## Example Usage

```typescript
import { Env } from "@steamsets/client-ts/models/components";

let value: Env = "prod";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"prod" | "dev" | Unrecognized<string>
```