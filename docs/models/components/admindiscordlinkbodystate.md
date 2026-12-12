# AdminDiscordLinkBodyState

not_linked: no Discord account is connected to your SteamSets account. not_confirmed: one is, and you have not confirmed it. confirmed: you confirmed the one connected now. link_changed: you confirmed another Discord account than the one connected now, so your confirmation does not count until you confirm again

## Example Usage

```typescript
import { AdminDiscordLinkBodyState } from "@steamsets/client-ts/models/components";

let value: AdminDiscordLinkBodyState = "confirmed";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"not_linked" | "not_confirmed" | "confirmed" | "link_changed" | Unrecognized<string>
```