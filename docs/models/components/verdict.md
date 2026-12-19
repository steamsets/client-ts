# Verdict

The latest verdict; absent for an override with no verdict

## Example Usage

```typescript
import { Verdict } from "@steamsets/client-ts/models/components";

let value: Verdict = "collateral";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"eligible" | "collateral" | "current" | "minor" | "forced" | "pardoned" | Unrecognized<string>
```