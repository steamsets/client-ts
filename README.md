# openapi

<div align="left">
    <a href="https://www.speakeasy.com/?utm_source=<no value>&utm_campaign=go"><img src="https://custom-icon-badges.demolab.com/badge/-Built%20By%20Speakeasy-212015?style=for-the-badge&logoColor=FBE331&logo=speakeasy&labelColor=545454" /></a>
    <a href="https://opensource.org/licenses/MIT">
        <img src="https://img.shields.io/badge/License-MIT-blue.svg" style="width: 100px; height: 28px;" />
    </a>
</div>

## SDK Installation

The SDK can be installed with either [npm](https://www.npmjs.com/), [pnpm](https://pnpm.io/), [bun](https://bun.sh/) or [yarn](https://classic.yarnpkg.com/en/) package managers.

### NPM

```bash
npm add @steamsets/client-ts
```

### PNPM

```bash
pnpm add @steamsets/client-ts
```

### Bun

```bash
bun add @steamsets/client-ts
```

### Yarn

```bash
yarn add @steamsets/client-ts zod

# Note that Yarn does not install peer dependencies automatically. You will need
# to install zod as shown above.
```

<!-- End SDK Installation [installation] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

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

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [Account](docs/sdks/account/README.md)

* [get](docs/sdks/account/README.md#get) - Get Steam accounts

#### [Account.LeaderboardHistory](docs/sdks/leaderboardhistory/README.md)

* [list](docs/sdks/leaderboardhistory/README.md#list) - List an account's daily leaderboard history

#### [Account.Me](docs/sdks/me/README.md)

* [listAppIds](docs/sdks/me/README.md#listappids) - List the apps you own
* [listBadges](docs/sdks/me/README.md#listbadges) - List your crafted badges
* [listInventorySets](docs/sdks/me/README.md#listinventorysets) - List the card sets in your inventory
* [refreshInventory](docs/sdks/me/README.md#refreshinventory) - Refresh your inventory

### [App](docs/sdks/app/README.md)

* [get](docs/sdks/app/README.md#get) - Get the trading card badges of apps
* [list](docs/sdks/app/README.md#list) - List every app with trading cards

#### [App.BadgesFile](docs/sdks/badgesfile/README.md)

* [get](docs/sdks/badgesfile/README.md#get) - Download every app's card count and name

#### [App.BadgesSlimFile](docs/sdks/badgesslimfile/README.md)

* [get](docs/sdks/badgesslimfile/README.md#get) - Download every app's card count

### [Badge](docs/sdks/badge/README.md)

* [list](docs/sdks/badge/README.md#list) - List and search badges

### [Bot](docs/sdks/bot/README.md)

* [push](docs/sdks/bot/README.md#push) - Push a bot's status, prices, stock and features

### [Group](docs/sdks/group/README.md)

* [get](docs/sdks/group/README.md#get) - Get Steam groups by id

### [Inventory](docs/sdks/inventory/README.md)

* [list](docs/sdks/inventory/README.md#list) - List the items in an account's inventory

### [Item](docs/sdks/item/README.md)

* [get](docs/sdks/item/README.md#get) - Get trading items by class id or app

### [Leaderboard.Accounts](docs/sdks/accounts/README.md)

* [list](docs/sdks/accounts/README.md#list) - List the accounts of a leaderboard

### [Leaderboard.Changes](docs/sdks/changes/README.md)

* [list](docs/sdks/changes/README.md#list) - List the biggest changes on a leaderboard

### [Leaderboard.Groups](docs/sdks/groups/README.md)

* [list](docs/sdks/groups/README.md#list) - List Steam groups by members

### [Leaderboard.Ranks](docs/sdks/ranks/README.md)

* [get](docs/sdks/ranks/README.md#get) - Get the ranks of accounts on a leaderboard

### [Leaderboard.Scores](docs/sdks/scores/README.md)

* [rank](docs/sdks/scores/README.md#rank) - Rank scores on a leaderboard

### [Leaderboard.Thresholds](docs/sdks/thresholds/README.md)

* [list](docs/sdks/thresholds/README.md#list) - List the rank each level reaches

### [Location](docs/sdks/location/README.md)

* [list](docs/sdks/location/README.md#list) - List the regions, countries, states and cities of the leaderboards

### [Tag](docs/sdks/tag/README.md)

* [list](docs/sdks/tag/README.md#list) - List every badge tag

### [Website](docs/sdks/website/README.md)

* [push](docs/sdks/website/README.md#push) - Push a website's status, market and coins

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries.  If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API.  However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a retryConfig object to the call:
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
  }, {
    retries: {
      strategy: "backoff",
      backoff: {
        initialInterval: 1,
        maxInterval: 50,
        exponent: 1.1,
        maxElapsedTime: 100,
      },
      retryConnectionErrors: false,
    },
  });

  console.log(result);
}

run();

```

If you'd like to override the default retry strategy for all operations that support retries, you can provide a retryConfig at SDK initialization:
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  retryConfig: {
    strategy: "backoff",
    backoff: {
      initialInterval: 1,
      maxInterval: 50,
      exponent: 1.1,
      maxElapsedTime: 100,
    },
    retryConnectionErrors: false,
  },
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
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`SteamSetsError`](./src/models/errors/steamsetserror.ts) is the base class for all HTTP error responses. It has the following properties:

| Property                  | Type       | Description                                                                             |
| ------------------------- | ---------- | --------------------------------------------------------------------------------------- |
| `error.message`           | `string`   | Error message                                                                           |
| `error.httpMeta.response` | `Response` | HTTP response. Access to headers and more.                                              |
| `error.httpMeta.request`  | `Request`  | HTTP request. Access to headers and more.                                               |
| `error.data$`             |            | Optional. Some errors may contain structured data. [See Error Classes](#error-classes). |

### Example
```typescript
import { SteamSets } from "@steamsets/client-ts";
import * as errors from "@steamsets/client-ts/models/errors";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  try {
    const result = await steamSets.account.get({
      accounts: [
        "76561198842603734",
        "882338006",
        "steamsets",
        "https://steamcommunity.com/id/gabelogannewell",
      ],
    });

    console.log(result);
  } catch (error) {
    // The base class for HTTP error responses
    if (error instanceof errors.SteamSetsError) {
      console.log(error.message);
      console.log(error.httpMeta.response.status);
      console.log(error.httpMeta.response.headers);
      console.log(error.httpMeta.request);

      // Depending on the method different errors may be thrown
      if (error instanceof errors.ErrorModel) {
        console.log(error.data$.dollarSchema); // string
        console.log(error.data$.detail); // string
        console.log(error.data$.errors); // ErrorDetail[]
        console.log(error.data$.instance); // string
        console.log(error.data$.status); // number
      }
    }
  }
}

run();

```

### Error Classes
**Primary errors:**
* [`SteamSetsError`](./src/models/errors/steamsetserror.ts): The base class for HTTP error responses.
  * [`ErrorModel`](./src/models/errors/errormodel.ts): Generic error.

<details><summary>Less common errors (6)</summary>

<br />

**Network errors:**
* [`ConnectionError`](./src/models/errors/httpclienterrors.ts): HTTP client was unable to make a request to a server.
* [`RequestTimeoutError`](./src/models/errors/httpclienterrors.ts): HTTP request timed out due to an AbortSignal signal.
* [`RequestAbortedError`](./src/models/errors/httpclienterrors.ts): HTTP request was aborted by the client.
* [`InvalidRequestError`](./src/models/errors/httpclienterrors.ts): Any input used to create a request is invalid.
* [`UnexpectedClientError`](./src/models/errors/httpclienterrors.ts): Unrecognised or unexpected error.


**Inherit from [`SteamSetsError`](./src/models/errors/steamsetserror.ts)**:
* [`ResponseValidationError`](./src/models/errors/responsevalidationerror.ts): Type mismatch between the data returned from the server and the structure expected by the SDK. See `error.rawValue` for the raw value and `error.pretty()` for a nicely formatted multi-line string.

</details>
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Select Server by Index

You can override the default server globally by passing a server index to the `serverIdx: number` optional parameter when initializing the SDK client instance. The selected server will then be used as the default on the operations that use it. This table lists the indexes associated with the available servers:

| #   | Server                      | Description |
| --- | --------------------------- | ----------- |
| 0   | `https://api.steamsets.com` |             |
| 1   | `http://localhost:7388`     |             |

#### Example

```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  serverIdx: 0,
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

### Override Server URL Per-Client

The default server can also be overridden globally by passing a URL to the `serverURL: string` optional parameter when initializing the SDK client instance. For example:
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  serverURL: "http://localhost:7388",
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
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The TypeScript SDK makes API calls using an `HTTPClient` that wraps the native
[Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API). This
client is a thin wrapper around `fetch` and provides the ability to attach hooks
around the request lifecycle that can be used to modify the request or handle
errors and response.

The `HTTPClient` constructor takes an optional `fetcher` argument that can be
used to integrate a third-party HTTP client or when writing tests to mock out
the HTTP client and feed in fixtures.

The following example shows how to:
- route requests through a proxy server using [undici](https://www.npmjs.com/package/undici)'s ProxyAgent
- use the `"beforeRequest"` hook to add a custom header and a timeout to requests
- use the `"requestError"` hook to log errors

```typescript
import { SteamSets } from "@steamsets/client-ts";
import { ProxyAgent } from "undici";
import { HTTPClient } from "@steamsets/client-ts/lib/http";

const dispatcher = new ProxyAgent("http://proxy.example.com:8080");

const httpClient = new HTTPClient({
  // 'fetcher' takes a function that has the same signature as native 'fetch'.
  fetcher: (input, init) =>
    // 'dispatcher' is specific to undici and not part of the standard Fetch API.
    fetch(input, { ...init, dispatcher } as RequestInit),
});

httpClient.addHook("beforeRequest", (request) => {
  const nextRequest = new Request(request, {
    signal: request.signal || AbortSignal.timeout(5000)
  });

  nextRequest.headers.set("x-custom-header", "custom value");

  return nextRequest;
});

httpClient.addHook("requestError", (error, request) => {
  console.group("Request Error");
  console.log("Reason:", `${error}`);
  console.log("Endpoint:", `${request.method} ${request.url}`);
  console.groupEnd();
});

const sdk = new SteamSets({ httpClient: httpClient });
```
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security scheme globally:

| Name    | Type | Scheme      |
| ------- | ---- | ----------- |
| `token` | http | HTTP Bearer |

To authenticate with the API the `token` parameter must be set when initializing the SDK client instance. For example:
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
<!-- End Authentication [security] -->

<!-- Start Special Types [types] -->

## Special Types

<!-- End Special Types [types] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

The SDK can be installed with either [npm](https://www.npmjs.com/), [pnpm](https://pnpm.io/), [bun](https://bun.sh/) or [yarn](https://classic.yarnpkg.com/en/) package managers.

### NPM

```bash
npm add @steamsets/client-ts
```

### PNPM

```bash
pnpm add @steamsets/client-ts
```

### Bun

```bash
bun add @steamsets/client-ts
```

### Yarn

```bash
yarn add @steamsets/client-ts
```

> [!NOTE]
> This package is published with CommonJS and ES Modules (ESM) support.
<!-- End SDK Installation [installation] -->

<!-- Start Requirements [requirements] -->
## Requirements

For supported JavaScript runtimes, please consult [RUNTIMES.md](RUNTIMES.md).

### Lazy operation loading in Node.js

The `/node` entry point and its lazy SDK classes are generated for every SDK. No `gen.yaml` flag is needed; Node.js applications opt in to loading operation functions on first use by changing their import:

```typescript
import { SteamSets } from "@steamsets/client-ts/node";

const sdk = new SteamSets();
```

The `/node` entry point keeps the same method signatures, pagination behaviour, and response helpers. Operation modules load through dynamic imports when a method is called. Models and error classes are shared with the standard entry points, rather than bundled into separate copies.

The standard package entry point and SDK subpaths retain their static imports. Keep using those entry points in browser bundles, including IIFE and UMD builds, to avoid dynamic-import chunks. Custom root exports may still load additional modules.

The Node SDK classes live in `src/sdk/*.lazy.ts`. Custom code regions in the standard SDK classes are not copied to these classes; apply any required customisations to their separate regions. Accept-header enums have the same values, but their enum objects are specific to each entry point.

Generated model schemas are constructed synchronously and cached on first use with either entry point. Importing a model does not construct its schema; parsing or inspecting a schema does. This does not require changing the configured Zod version.

`Object.freeze`, `Object.seal`, and `Object.preventExtensions` construct the schema and apply to the cached Zod object. Zod's own restrictions on frozen schemas still apply, including methods that install properties on first access.
<!-- End Requirements [requirements] -->

<!-- Start Standalone functions [standalone-funcs] -->
## Standalone functions

All the methods listed above are available as standalone functions. These
functions are ideal for use in applications running in the browser, serverless
runtimes or other environments where application bundle size is a primary
concern. When using a bundler to build your application, all unused
functionality will be either excluded from the final bundle or tree-shaken away.

To read more about standalone functions, check [FUNCTIONS.md](./FUNCTIONS.md).

<details>

<summary>Available standalone functions</summary>

- [`accountGet`](docs/sdks/account/README.md#get) - Get Steam accounts
- [`accountLeaderboardHistoryList`](docs/sdks/leaderboardhistory/README.md#list) - List an account's daily leaderboard history
- [`accountMeListAppIds`](docs/sdks/me/README.md#listappids) - List the apps you own
- [`accountMeListBadges`](docs/sdks/me/README.md#listbadges) - List your crafted badges
- [`accountMeListInventorySets`](docs/sdks/me/README.md#listinventorysets) - List the card sets in your inventory
- [`accountMeRefreshInventory`](docs/sdks/me/README.md#refreshinventory) - Refresh your inventory
- [`appBadgesFileGet`](docs/sdks/badgesfile/README.md#get) - Download every app's card count and name
- [`appBadgesSlimFileGet`](docs/sdks/badgesslimfile/README.md#get) - Download every app's card count
- [`appGet`](docs/sdks/app/README.md#get) - Get the trading card badges of apps
- [`appList`](docs/sdks/app/README.md#list) - List every app with trading cards
- [`badgeList`](docs/sdks/badge/README.md#list) - List and search badges
- [`botPush`](docs/sdks/bot/README.md#push) - Push a bot's status, prices, stock and features
- [`groupGet`](docs/sdks/group/README.md#get) - Get Steam groups by id
- [`inventoryList`](docs/sdks/inventory/README.md#list) - List the items in an account's inventory
- [`itemGet`](docs/sdks/item/README.md#get) - Get trading items by class id or app
- [`leaderboardAccountsList`](docs/sdks/accounts/README.md#list) - List the accounts of a leaderboard
- [`leaderboardChangesList`](docs/sdks/changes/README.md#list) - List the biggest changes on a leaderboard
- [`leaderboardGroupsList`](docs/sdks/groups/README.md#list) - List Steam groups by members
- [`leaderboardRanksGet`](docs/sdks/ranks/README.md#get) - Get the ranks of accounts on a leaderboard
- [`leaderboardScoresRank`](docs/sdks/scores/README.md#rank) - Rank scores on a leaderboard
- [`leaderboardThresholdsList`](docs/sdks/thresholds/README.md#list) - List the rank each level reaches
- [`locationList`](docs/sdks/location/README.md#list) - List the regions, countries, states and cities of the leaderboards
- [`tagList`](docs/sdks/tag/README.md#list) - List every badge tag
- [`websitePush`](docs/sdks/website/README.md#push) - Push a website's status, market and coins

</details>
<!-- End Standalone functions [standalone-funcs] -->

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass a logger that matches `console`'s interface as an SDK option.

> [!WARNING]
> Beware that debug logging will reveal secrets, like API tokens in headers, in log messages printed to a console or files. It's recommended to use this feature only during local development and not in production.

```typescript
import { SteamSets } from "@steamsets/client-ts";

const sdk = new SteamSets({ debugLogger: console });
```
<!-- End Debugging [debug] -->

<!-- Start Summary [summary] -->
## Summary


<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [openapi](#openapi)
  * [SDK Installation](#sdk-installation)
  * [SDK Example Usage](#sdk-example-usage)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
  * [Authentication](#authentication)
  * [Special Types](#special-types)
  * [SDK Installation](#sdk-installation-1)
  * [Requirements](#requirements)
  * [Standalone functions](#standalone-functions)
  * [Debugging](#debugging)
* [Development](#development)
  * [Maturity](#maturity)
  * [Contributions](#contributions)

<!-- End Table of Contents [toc] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->

# Development

## Maturity

This SDK is in beta, and there may be breaking changes between versions without a major version update. Therefore, we recommend pinning usage
to a specific package version. This way, you can install the same version each time without breaking changes unless you are intentionally
looking for the latest version.

## Contributions

While we value open-source contributions to this SDK, this library is generated programmatically. Any manual changes added to internal files will be overwritten on the next generation.
We look forward to hearing your feedback. Feel free to open a PR or an issue with a proof of concept and we'll do our best to include it in a future release.

### SDK Created by [Speakeasy](https://www.speakeasy.com/?utm_source=<no value>&utm_campaign=go)
