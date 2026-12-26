# CardType

Only people with a card of this type to give or to get. The other side can have any type. Their other cards stay, after the cards that match. Leave it out for both types

## Example Usage

```typescript
import { CardType } from "@steamsets/client-ts/models/components";

let value: CardType = "normal";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"normal" | "foil" | Unrecognized<string>
```