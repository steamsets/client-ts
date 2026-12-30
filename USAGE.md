<!-- Start SDK Example Usage [usage] -->
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await steamSets.account.get({
    accounts: [
      "76561198842603734",
      "882338006",
      "steamsets",
      "https://steamcommunity.com/id/gabelogannewell",
    ],
  });

  console.log(result);
}

run();

```
<!-- End SDK Example Usage [usage] -->