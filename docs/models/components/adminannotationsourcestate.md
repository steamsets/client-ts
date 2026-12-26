# AdminAnnotationSourceState

off: what the source reads with is not set, such as a token

## Example Usage

```typescript
import { AdminAnnotationSourceState } from "@steamsets/client-ts/models/components";

let value: AdminAnnotationSourceState = "ok";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"ok" | "failed" | "off" | Unrecognized<string>
```