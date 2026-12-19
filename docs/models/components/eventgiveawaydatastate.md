# EventGiveawayDataState

Where the giveaway is: open takes entries, closing checks the requirements, closed stored the lists, committed sealed them, drawn picked the winners, done delivered or voided every prize.

## Example Usage

```typescript
import { EventGiveawayDataState } from "@steamsets/client-ts/models/components";

let value: EventGiveawayDataState = "committed";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"open" | "closing" | "closed" | "committed" | "drawn" | "done" | "cancelled" | Unrecognized<string>
```