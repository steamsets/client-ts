# AdminLiveEventEnv

The Levels environment a Steam Levels event happened in: prod is steamleveling.com, dev is dev.steamleveling.com. Absent for SteamSets, and for a Steam Levels event from before Levels named it, which happened in dev.

## Example Usage

```typescript
import { AdminLiveEventEnv } from "@steamsets/client-ts/models/components";

let value: AdminLiveEventEnv = "prod";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"prod" | "dev" | Unrecognized<string>
```