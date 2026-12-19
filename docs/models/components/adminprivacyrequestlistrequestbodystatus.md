# AdminPrivacyRequestListRequestBodyStatus

Only requests with this status. all lists pending ones first, the one due soonest on top, then approved ones, the newest approval first

## Example Usage

```typescript
import { AdminPrivacyRequestListRequestBodyStatus } from "@steamsets/client-ts/models/components";

let value: AdminPrivacyRequestListRequestBodyStatus = "pending";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"all" | "pending" | "approved" | Unrecognized<string>
```