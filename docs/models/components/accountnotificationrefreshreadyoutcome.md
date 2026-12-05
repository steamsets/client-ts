# AccountNotificationRefreshReadyOutcome

done: every part was refreshed. partial: Steam did not answer for some parts, which kept their old data. failed: the refresh stopped with an error

## Example Usage

```typescript
import { AccountNotificationRefreshReadyOutcome } from "@steamsets/client-ts/models/components";

let value: AccountNotificationRefreshReadyOutcome = "partial";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"done" | "partial" | "failed" | Unrecognized<string>
```