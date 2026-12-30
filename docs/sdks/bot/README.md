# Bot

## Overview

### Available Operations

* [push](#push) - Push a bot's status, prices, stock and features

## push

Reports a bot's status, profile, rules, prices, stock and features, and answers what is now stored, what in the push was ignored or looks wrong, and when the bot goes stale.

Pushing is free: it uses no daily units. Authenticate with a bot key, or with your account key and `steamId64`. Push at least every 30 minutes: a bot silent for 45 minutes shows as stale, and after a day it is hidden.

## Patch rules

Every field is optional.

- A field you leave out keeps its stored value, down to each price side, count and rule. This changes the TF2 sell price of normal sets and nothing else:

  ```json
  {
    "sets": {
      "normal": {
        "prices": {
          "setsPerKey": {"tf2": {"sell": 12}}
        }
      }
    }
  }
  ```

- 0 removes a price side or a count. This stops buying normal sets for TF2 keys:

  ```json
  {
    "sets": {
      "normal": {
        "prices": {
          "setsPerKey": {"tf2": {"buy": 0}}
        }
      }
    }
  }
  ```

- A stock you send replaces the stored stock of that side. This leaves the bot with 3 normal sets of app 440 and keeps its foil stock:

  ```json
  {
    "sets": {
      "normal": {"stock": {"440": 3}}
    }
  }
  ```

- `{}` clears a stock or a map, and `[]` clears a list. This empties the game stock, drops every per-game price and clears the chat commands:

  ```json
  {
    "games": {"stock": {}, "priceByApp": {}},
    "commands": []
  }
  ```

- `null` clears an object. This clears the languages, the level range and every rule:

  ```json
  {
    "profile": {"languages": null, "levelRange": null},
    "rules": null
  }
  ```

## Prices

Every price is named after its unit, and `sell` and `buy` are from the bot's side.

- `sets.normal.prices.setsPerKey.tf2.sell` is the normal sets the bot gives you for one TF2 key.
- `sets.foil.prices.setsPerKey.tf2.sell` is the same for foil sets, which have their own prices.
- `sets.normal.prices.gemsPerSet.sell` is the gems it asks for one set.
- `sets.normal.prices.coinsPerSet` prices a set in cryptocurrencies, as decimal strings.
- `games.prices.keysPerGame.tf2.sell` is the keys it asks for one game, and `games.priceByApp` overrides it for single games.
- `gems.prices.gemsPerKey.tf2.sell` is the gems the bot gives you for one TF2 key.
- `keys.prices.usd.sell` is the US dollars the bot sells one TF2 key for, and `buy` what it pays for one.

A bot buys what it quotes a buy price for. There is no separate field that says a bot takes supply, and no bot type to send: the directory reads what a bot does from its stock and prices.

```json
{
  "sets": {
    "normal": {
      "stock": {"440": 3},
      "prices": {
        "setsPerKey": {"tf2": {"sell": 12, "buy": 14}}
      }
    },
    "foil": {
      "stock": {"730": 1},
      "prices": {
        "setsPerKey": {"tf2": {"sell": 0.5}}
      }
    },
    "limits": {"maxPerUserPerApp": 5, "maxStockPerApp": 10}
  },
  "games": {
    "stock": {"730": 2},
    "priceByApp": {
      "730": {
        "keysPerGame": {"tf2": {"sell": 4}}
      }
    }
  }
}
```

Sale and event sets need nothing special: send them as app IDs in the normal stock.

## Profile and rules

`profile` says how users reach the bot: its website, the ISO 639-1 languages it answers in (`default` must be in `supported`), and the account levels its stock is meant for. `rules` says which users and trades it accepts. The calculator leaves out a bot whose rules turn the signed-in user away for a VAC or trade ban.

```json
{
  "profile": {
    "website": "https://example.com/order",
    "languages": {"supported": ["en", "pt"], "default": "en"},
    "levelRange": {"min": 1, "max": 200}
  },
  "rules": {"acceptsTradeHolds": false, "acceptsVacBannedUsers": true}
}
```

## Testing unlisted

`profile.isListed` sets whether everyone sees the bot once it is approved. Send `false` while you test your script. The bot keeps taking pushes, but only you and staff see it in the directory, on its page and in the calculator, marked `isPreview`. Everyone else gets 404 for it, as for a missing bot. Send `true`, or use the switch on your bot page, when it is ready. Leave the field out to keep the stored value. New bots start listed. If staff have hidden your bot, it stays hidden whatever you send: your choice is saved, and the push answers a `hiddenByStaff` issue.

```json
{
  "profile": {
    "isListed": false
  }
}
```

## Payment, commands and features

`payment` lists the Steam items, by market hash name, that count as each currency. Items for a currency the bot quotes no price in are kept and reported as `paymentWithoutPrice`. `commands` is every chat command the bot answers, at most 50 of up to 32 characters. `features` declares what the bot does, from the 15 names the `feature` field lists, and each feature can name up to 20 commands of its own, also up to 32 characters each. Neither list is checked against the other. `badgeAware` judges by the customer's badges and `inventoryAware` by the copies in their inventory, so a bot can declare both.

A feature that each customer turns on for themselves names the command that does it in `activationCommand`, free text of up to 32 characters. Leave it out when the feature is always on. The directory shows the command next to the feature, and `bot.plan`'s `requires` still matches the bot, since any customer can turn the feature on.

```json
{
  "payment": {
    "tf2": {"items": ["Mann Co. Supply Crate Key"]},
    "gems": {"items": ["Sack of Gems", "Gems"]}
  },
  "commands": ["!help", "!prices", "!buytf", "!buyonetf", "!check", "!useinv"],
  "features": [
    {"feature": "badgeAware", "commands": ["!check", "!buytf"]},
    {
      "feature": "inventoryAware",
      "commands": ["!check", "!buytf", "!buyonetf"],
      "activationCommand": "!useinv"
    }
  ]
}
```

## Client

A push without `client` is named by its User-Agent (`name/version`). Send `client` so staff can tell your plugin's versions apart.


### Example Usage

<!-- UsageSnippet language="typescript" operationID="bot.push" method="post" path="/v1/bot.push" -->
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await steamSets.bot.push({
    client: {
      name: "Steam-levelup-BOT",
      version: "2.4.1",
    },
    commands: [
      "!help",
      "!prices",
      "!buytf",
      "!check",
    ],
    features: [
      {
        commands: [
          "!check",
          "!buytf",
        ],
        feature: "badgeAware",
      },
    ],
    games: {
      prices: {
        keysPerGame: {
          tf2: {
            sell: 1.5,
          },
        },
      },
      stock: {
        "730": 2,
      },
    },
    gems: {
      prices: {
        gemsPerKey: {
          tf2: {
            buy: 3600,
            sell: 3400,
          },
        },
      },
      stock: 100000,
    },
    isOnline: true,
    keys: {
      prices: {
        usd: {
          buy: 1.9,
          sell: 2.1,
        },
      },
      stock: {
        tf2: 10,
        tod: 0,
      },
    },
    payment: {
      tf2: {
        items: [
          "Mann Co. Supply Crate Key",
        ],
      },
    },
    profile: {
      languages: {
        default: "en",
        supported: [
          "en",
          "pt",
        ],
      },
      levelRange: {
        max: 200,
        min: 1,
      },
      website: "https://example.com/order",
    },
    rules: {
      acceptsTradeHolds: false,
      acceptsVacBannedUsers: true,
    },
    sets: {
      limits: {
        maxPerUserPerApp: 5,
      },
      normal: {
        prices: {
          setsPerKey: {
            tf2: {
              buy: 14,
              sell: 12,
            },
          },
        },
        stock: {
          "440": 3,
        },
      },
    },
    steamId64: "76561199756787903",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { SteamSetsCore } from "@steamsets/client-ts/core.js";
import { botPush } from "@steamsets/client-ts/funcs/botPush.js";

// Use `SteamSetsCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const steamSets = new SteamSetsCore({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await botPush(steamSets, {
    client: {
      name: "Steam-levelup-BOT",
      version: "2.4.1",
    },
    commands: [
      "!help",
      "!prices",
      "!buytf",
      "!check",
    ],
    features: [
      {
        commands: [
          "!check",
          "!buytf",
        ],
        feature: "badgeAware",
      },
    ],
    games: {
      prices: {
        keysPerGame: {
          tf2: {
            sell: 1.5,
          },
        },
      },
      stock: {
        "730": 2,
      },
    },
    gems: {
      prices: {
        gemsPerKey: {
          tf2: {
            buy: 3600,
            sell: 3400,
          },
        },
      },
      stock: 100000,
    },
    isOnline: true,
    keys: {
      prices: {
        usd: {
          buy: 1.9,
          sell: 2.1,
        },
      },
      stock: {
        tf2: 10,
        tod: 0,
      },
    },
    payment: {
      tf2: {
        items: [
          "Mann Co. Supply Crate Key",
        ],
      },
    },
    profile: {
      languages: {
        default: "en",
        supported: [
          "en",
          "pt",
        ],
      },
      levelRange: {
        max: 200,
        min: 1,
      },
      website: "https://example.com/order",
    },
    rules: {
      acceptsTradeHolds: false,
      acceptsVacBannedUsers: true,
    },
    sets: {
      limits: {
        maxPerUserPerApp: 5,
      },
      normal: {
        prices: {
          setsPerKey: {
            tf2: {
              buy: 14,
              sell: 12,
            },
          },
        },
        stock: {
          "440": 3,
        },
      },
    },
    steamId64: "76561199756787903",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("botPush failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [components.BotPushRequestBody](../../models/components/botpushrequestbody.md)                                                                                                 | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.BotPushResponse](../../models/operations/botpushresponse.md)\>**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| errors.ErrorModel        | 400, 401, 403, 422, 429  | application/problem+json |
| errors.ErrorModel        | 500                      | application/problem+json |
| errors.SDKError          | 4XX, 5XX                 | \*/\*                    |