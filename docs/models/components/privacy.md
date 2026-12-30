# Privacy

Who can join, as Steam reports it.

## Example Usage

```typescript
import { Privacy } from "@steamsets/client-ts/models/components";

let value: Privacy = "inviteOnly";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"public" | "requestOnly" | "inviteOnly" | "hidden" | Unrecognized<string>
```