# Window

How far back to compare. all compares each account's first daily snapshot with its latest.

## Example Usage

```typescript
import { Window } from "@steamsets/client-ts/models/components";

let value: Window = "week";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"day" | "week" | "month" | "quarter" | "year" | "all" | Unrecognized<string>
```