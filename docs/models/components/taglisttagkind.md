# TagListTagKind

color: a color in the badge image. design: what the image shows. metadata: a fact about the badge, not its image.

## Example Usage

```typescript
import { TagListTagKind } from "@steamsets/client-ts/models/components";

let value: TagListTagKind = "color";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"color" | "design" | "metadata" | Unrecognized<string>
```