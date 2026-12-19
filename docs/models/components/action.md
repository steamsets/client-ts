# Action

What happened to the title

## Example Usage

```typescript
import { Action } from "@steamsets/client-ts/models/components";

let value: Action = "requeued";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"changed" | "reset" | "created" | "deleted" | "enabled" | "disabled" | "enforced" | "released" | "pardoned" | "blocked" | "requeued" | "started" | Unrecognized<string>
```