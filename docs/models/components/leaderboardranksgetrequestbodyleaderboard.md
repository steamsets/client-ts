# LeaderboardRanksGetRequestBodyLeaderboard

The leaderboard. appPlaytime, badgeHighestLevel and badgeCompletionTime need appId.

## Example Usage

```typescript
import { LeaderboardRanksGetRequestBodyLeaderboard } from "@steamsets/client-ts/models/components";

let value: LeaderboardRanksGetRequestBodyLeaderboard = "xp";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"xp" | "apps" | "badges" | "normalBadges" | "foilBadges" | "playtime" | "awardsGiven" | "awardsReceived" | "pointsGiven" | "pointsReceived" | "bans" | "vacBans" | "gameBans" | "steamSets" | "donations" | "appPlaytime" | "badgeHighestLevel" | "badgeCompletionTime" | Unrecognized<string>
```