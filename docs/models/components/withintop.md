# WithinTop

Only accounts that were in the top N at the start or the end of the window. Leave it out for every account.

## Example Usage

```typescript
import { WithinTop } from "@steamsets/client-ts/models/components";

let value: WithinTop = 100;

// Open enum: unrecognized values are captured as Unrecognized<number>
```

## Values

```typescript
10 | 50 | 100 | 500 | 1000 | Unrecognized<number>
```