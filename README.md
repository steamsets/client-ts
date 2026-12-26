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
  const result = await steamSets.account.addPushSubscription({
    auth: "<value>",
    endpoint: "<value>",
    p256dh: "<value>",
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

* [addPushSubscription](docs/sdks/account/README.md#addpushsubscription) - Get push notifications in this browser
* [archiveNotifications](docs/sdks/account/README.md#archivenotifications) - Archive notifications or move them back to the inbox
* [bookRefresh](docs/sdks/account/README.md#bookrefresh) - Book an account refresh for when your cooldown ends
* [bookmarkBadge](docs/sdks/account/README.md#bookmarkbadge) - Bookmark or unbookmark a badge
* [cancelRefreshBooking](docs/sdks/account/README.md#cancelrefreshbooking) - Cancel a booked account refresh
* [compareBadges](docs/sdks/account/README.md#comparebadges) - Compare badge collections between accounts
* [createConnection](docs/sdks/account/README.md#createconnection) - Create OAuth or domain connection
* [createDeveloperApp](docs/sdks/account/README.md#createdeveloperapp) - Create developer application
* [deleteConnection](docs/sdks/account/README.md#deleteconnection) - Delete OAuth or domain connection
* [deleteDeveloperApp](docs/sdks/account/README.md#deletedeveloperapp) - Delete developer application
* [deleteNotifications](docs/sdks/account/README.md#deletenotifications) - Delete notifications
* [deleteOtherSessions](docs/sdks/account/README.md#deleteothersessions) - Sign out every other session
* [deleteSession](docs/sdks/account/README.md#deletesession) - Delete user session
* [findFriendPath](docs/sdks/account/README.md#findfriendpath) - Find up to N shortest friend paths between two accounts
* [get](docs/sdks/account/README.md#get) - Get Steam accounts
* [getAchievements](docs/sdks/account/README.md#getachievements) - Get an account's Steam achievements in some games
* [getBadgeHeatmap](docs/sdks/account/README.md#getbadgeheatmap) - Get monthly badge crafting counts for an account
* [getBadgeStats](docs/sdks/account/README.md#getbadgestats) - Get account badge statistics
* [getDataPoints](docs/sdks/account/README.md#getdatapoints) - Get account data points for charts
* [getInfo](docs/sdks/account/README.md#getinfo) - Get account profile information
* [getNotificationSettings](docs/sdks/account/README.md#getnotificationsettings) - Get the account's notification settings
* [getRefreshBooking](docs/sdks/account/README.md#getrefreshbooking) - Get your booked account refresh
* [getRemovalRequest](docs/sdks/account/README.md#getremovalrequest) - Get the signed-in account's removal request
* [getSession](docs/sdks/account/README.md#getsession) - Get user session information
* [getSettings](docs/sdks/account/README.md#getsettings) - Get account settings
* [getTrending](docs/sdks/account/README.md#gettrending) - Top accounts by unique viewers in a window
* [getViewStats](docs/sdks/account/README.md#getviewstats) - Get profile view counts (24h/7d/30d × unique/total) for an account
* [ignoreTradeMatch](docs/sdks/account/README.md#ignoretradematch) - Ignore an account in the trade matches, or restore it
* [listApps](docs/sdks/account/README.md#listapps) - List account owned apps
* [listBadgeBookmarks](docs/sdks/account/README.md#listbadgebookmarks) - List bookmarked badges
* [listBadges](docs/sdks/account/README.md#listbadges) - List account badges
* [listCardWatches](docs/sdks/account/README.md#listcardwatches) - List the trading cards the account watches
* [~~listCraftedLevels~~](docs/sdks/account/README.md#listcraftedlevels) - List crafted badge levels :warning: **Deprecated**
* [listFriends](docs/sdks/account/README.md#listfriends) - List account friends
* [listIgnoredTradeMatches](docs/sdks/account/README.md#listignoredtradematches) - List the accounts that the account ignores in its trade matches
* [listInventoryItems](docs/sdks/account/README.md#listinventoryitems) - List the community items in your inventory
* [~~listInventorySets~~](docs/sdks/account/README.md#listinventorysets) - List inventory sets :warning: **Deprecated**
* [listJoinedGroups](docs/sdks/account/README.md#listjoinedgroups) - List the groups you are a member of
* [listLeaderboardHistory](docs/sdks/account/README.md#listleaderboardhistory) - Get leaderboard history
* [listNeededCards](docs/sdks/account/README.md#listneededcards) - List the cards the account misses to finish sets it almost has
* [listNotifications](docs/sdks/account/README.md#listnotifications) - List the account's inbox or archive
* [~~listOwnedAppIds~~](docs/sdks/account/README.md#listownedappids) - List owned app ids :warning: **Deprecated**
* [~~listOwnedBadges~~](docs/sdks/account/README.md#listownedbadges) - List owned badges :warning: **Deprecated**
* [listOwnedGroups](docs/sdks/account/README.md#listownedgroups) - List groups owned by account
* [listSpareCards](docs/sdks/account/README.md#listsparecards) - List the account's spare trading cards that another account wants
* [listTradeSwaps](docs/sdks/account/README.md#listtradeswaps) - List the people the account can swap trading cards with
* [login](docs/sdks/account/README.md#login) - Login with Steam
* [logout](docs/sdks/account/README.md#logout) - Logout from session
* [markNotificationsRead](docs/sdks/account/README.md#marknotificationsread) - Mark notifications read or unread
* [queueInventoryRefresh](docs/sdks/account/README.md#queueinventoryrefresh) - Queue inventory refresh
* [queueUpdate](docs/sdks/account/README.md#queueupdate) - Queue account update
* [reconnectConnection](docs/sdks/account/README.md#reconnectconnection) - Reconnect OAuth connection
* [~~refreshInventory~~](docs/sdks/account/README.md#refreshinventory) - Refresh inventory :warning: **Deprecated**
* [refreshSession](docs/sdks/account/README.md#refreshsession) - Refresh session token
* [removePushSubscription](docs/sdks/account/README.md#removepushsubscription) - Stop push notifications on one device
* [requestRemoval](docs/sdks/account/README.md#requestremoval) - Ask staff to remove the signed-in account from SteamSets
* [resolveMany](docs/sdks/account/README.md#resolvemany) - Resolve SteamIDs and vanities to accounts
* [sendEmailVerification](docs/sdks/account/README.md#sendemailverification) - Send email verification
* [sendTestPush](docs/sdks/account/README.md#sendtestpush) - Send a test push notification
* [setTradeMatchVisibility](docs/sdks/account/README.md#settradematchvisibility) - Show or hide the account in other accounts' trade matches
* [setWishlistWatch](docs/sdks/account/README.md#setwishlistwatch) - Watch every trading card on the wishlist
* [subscribeEmail](docs/sdks/account/README.md#subscribeemail) - Subscribe to email notifications
* [updateConnection](docs/sdks/account/README.md#updateconnection) - Update OAuth connection
* [updateDeveloperApp](docs/sdks/account/README.md#updatedeveloperapp) - Update developer application
* [updateNotificationSettings](docs/sdks/account/README.md#updatenotificationsettings) - Turn notifications on or off per channel
* [updateProgress](docs/sdks/account/README.md#updateprogress) - Get the live progress of an account's most recent update.
* [updateRole](docs/sdks/account/README.md#updaterole) - Update account role
* [updateSettings](docs/sdks/account/README.md#updatesettings) - Update account settings
* [updateVanity](docs/sdks/account/README.md#updatevanity) - Update account vanity URL
* [verifyConnection](docs/sdks/account/README.md#verifyconnection) - Verify OAuth connection
* [verifyEmail](docs/sdks/account/README.md#verifyemail) - Verify email address
* [watchCard](docs/sdks/account/README.md#watchcard) - Watch or stop watching a trading card

#### [Account.Me](docs/sdks/me/README.md)

* [listAppIds](docs/sdks/me/README.md#listappids) - List the apps you own
* [listBadges](docs/sdks/me/README.md#listbadges) - List your crafted badges
* [listInventorySets](docs/sdks/me/README.md#listinventorysets) - List the card sets in your inventory
* [refreshInventory](docs/sdks/me/README.md#refreshinventory) - Refresh your inventory

### [Activity](docs/sdks/activity/README.md)

* [listAccountFeed](docs/sdks/activity/README.md#listaccountfeed) - List the activity feed for a single account (profile timeline)
* [listAccountTimeline](docs/sdks/activity/README.md#listaccounttimeline) - List an account's activity as rows, with each burst of crafts as one row
* [listGlobalFeed](docs/sdks/activity/README.md#listglobalfeed) - List the global activity feed

### [Admin](docs/sdks/admin/README.md)

* [addSteamApiKey](docs/sdks/admin/README.md#addsteamapikey) - Add a Steam Web API key
* [annotations](docs/sdks/admin/README.md#annotations) - Admin: what changed in a window, for the chart marks: settings, flags, staff actions, Cloudflare rules, the bot scorer and maintenance
* [banPlayer](docs/sdks/admin/README.md#banplayer) - Ban a player from the configured game
* [createScrapeBot](docs/sdks/admin/README.md#createscrapebot) - Add a directory bot measured by the inventory scraper
* [deleteSteamApiKey](docs/sdks/admin/README.md#deletesteamapikey) - Delete a Steam Web API key
* [exportSteamApiKeys](docs/sdks/admin/README.md#exportsteamapikeys) - Export Steam Web API keys in plaintext
* [featureUsage](docs/sdks/admin/README.md#featureusage) - Admin: page views, sessions and custom events per feature, with trends and series
* [featureUsageBreakdown](docs/sdks/admin/README.md#featureusagebreakdown) - Admin: one custom event's sends per property value, split by route, week, day, country or device
* [featureUsageClicks](docs/sdks/admin/README.md#featureusageclicks) - Admin: the clicks on one page of a feature per section and target, and where the newest landed
* [featureUsageFlow](docs/sdks/admin/README.md#featureusageflow) - Admin: the steps sessions take through one feature's custom events after they view its pages
* [findSteamApiKey](docs/sdks/admin/README.md#findsteamapikey) - Find a stored Steam Web API key by its plaintext
* [getAccount](docs/sdks/admin/README.md#getaccount) - Get account for admin
* [getBot](docs/sdks/admin/README.md#getbot) - Get everything stored about a directory bot
* [getPlayerBanStatus](docs/sdks/admin/README.md#getplayerbanstatus) - Get a player's game-ban status
* [listBotBrands](docs/sdks/admin/README.md#listbotbrands) - List every bot brand
* [listBotChanges](docs/sdks/admin/README.md#listbotchanges) - List a directory bot's changes
* [listBotPushIssues](docs/sdks/admin/README.md#listbotpushissues) - List bot push issues by client version
* [listBots](docs/sdks/admin/README.md#listbots) - List and search directory bots
* [listHiddenAccounts](docs/sdks/admin/README.md#listhiddenaccounts) - List hidden, opted-out and restricted accounts
* [listLinkedAccounts](docs/sdks/admin/README.md#listlinkedaccounts) - List the accounts that share a browser, a device or a network with an account
* [listSteamApiKeys](docs/sdks/admin/README.md#liststeamapikeys) - List Steam Web API keys
* [listUsers](docs/sdks/admin/README.md#listusers) - List new and active users
* [restrictAccount](docs/sdks/admin/README.md#restrictaccount) - Restrict an account: hide it site-wide and lock it out of login
* [revealSteamApiKey](docs/sdks/admin/README.md#revealsteamapikey) - Reveal a Steam Web API key
* [saveBotBrand](docs/sdks/admin/README.md#savebotbrand) - Create or edit a bot brand and its sponsorship
* [searchQueries](docs/sdks/admin/README.md#searchqueries) - Admin: what people search for, what finds nothing and which words no filter understood
* [testSteamApiKey](docs/sdks/admin/README.md#teststeamapikey) - Test a Steam Web API key against Steam
* [traffic](docs/sdks/admin/README.md#traffic) - Admin: who reached steamsets.com in the window, what Cloudflare stopped and the busiest crawlers
* [trafficAction](docs/sdks/admin/README.md#trafficaction) - Admin: pardon or enforce a user agent, pardon an IP or a range, block a crawler, sync the cluster rule, delete a hand rule, or apply, dismiss, snooze or undo a suggested rule
* [trafficCluster](docs/sdks/admin/README.md#trafficcluster) - Admin: one device cluster's beacons, browser signals, networks and page loads in the window
* [trafficDefenses](docs/sdks/admin/README.md#trafficdefenses) - Admin: the bot scorer's verdicts and lists and the zone's custom rules with what each did in the window
* [unbanPlayer](docs/sdks/admin/README.md#unbanplayer) - Remove a player's game ban
* [updateAccount](docs/sdks/admin/README.md#updateaccount) - Update staff-managed account fields (custom donations, staff note, staff title, country override)
* [updateBot](docs/sdks/admin/README.md#updatebot) - Edit a directory bot
* [updateBots](docs/sdks/admin/README.md#updatebots) - Edit many directory bots
* [updateCosmetics](docs/sdks/admin/README.md#updatecosmetics) - Update an account's vanity, theme color, name effect and supporter streak
* [updateResources](docs/sdks/admin/README.md#updateresources) - Update account resources
* [updateRoleOverride](docs/sdks/admin/README.md#updateroleoverride) - Set or remove a tier role override for an account
* [updateRoles](docs/sdks/admin/README.md#updateroles) - Update account roles
* [updateWebsite](docs/sdks/admin/README.md#updatewebsite) - Edit a directory website

#### [Admin.Announcement](docs/sdks/announcement/README.md)

* [create](docs/sdks/announcement/README.md#create) - Create an announcement
* [list](docs/sdks/announcement/README.md#list) - Admin: list every announcement including disabled and scheduled
* [update](docs/sdks/announcement/README.md#update) - Update an announcement (any subset of fields)

#### [Admin.Audit](docs/sdks/audit/README.md)

* [list](docs/sdks/audit/README.md#list) - List the admin audit log

#### [Admin.BadgeTags](docs/sdks/badgetags/README.md)

* [activity](docs/sdks/badgetags/README.md#activity) - List badge tag activity
* [overview](docs/sdks/badgetags/README.md#overview) - Badge tagging dashboard
* [queue](docs/sdks/badgetags/README.md#queue) - Show the badge tag review queue
* [releaseClaim](docs/sdks/badgetags/README.md#releaseclaim) - Release badge tag claims
* [requeue](docs/sdks/badgetags/README.md#requeue) - Put badges back in the tag review queue
* [taggers](docs/sdks/badgetags/README.md#taggers) - List badge scouts and their work

#### [Admin.Crawler](docs/sdks/crawler/README.md)

* [stats](docs/sdks/crawler/README.md#stats) - Admin: crawler cursors, queue and run history

#### [Admin.DiscordLink](docs/sdks/discordlink/README.md)

* [confirm](docs/sdks/discordlink/README.md#confirm) - Confirm the Discord account connected to your account
* [get](docs/sdks/discordlink/README.md#get) - Get your Discord connection and its confirmation
* [removeConfirmation](docs/sdks/discordlink/README.md#removeconfirmation) - Remove your Discord confirmation

#### [Admin.Donations](docs/sdks/donations/README.md)

* [listMonth](docs/sdks/donations/README.md#listmonth) - List how a month's donation goal adds up

#### [Admin.Events](docs/sdks/events/README.md)

* [counts](docs/sdks/events/README.md#counts) - Count a product's staff events
* [list](docs/sdks/events/README.md#list) - List a product's staff events

#### [Admin.Flags](docs/sdks/steamsetsflags/README.md)

* [delete](docs/sdks/steamsetsflags/README.md#delete) - Delete a feature flag
* [deleteOverride](docs/sdks/steamsetsflags/README.md#deleteoverride) - Delete a flag override for an account
* [getAccount](docs/sdks/steamsetsflags/README.md#getaccount) - Get the flags for an account
* [list](docs/sdks/steamsetsflags/README.md#list) - List feature flags
* [setOverride](docs/sdks/steamsetsflags/README.md#setoverride) - Set a flag override for an account
* [update](docs/sdks/steamsetsflags/README.md#update) - Update a feature flag

#### [Admin.Giveaways](docs/sdks/giveaways/README.md)

* [uploadArtwork](docs/sdks/giveaways/README.md#uploadartwork) - Upload giveaway artwork

#### [Admin.Maintenance](docs/sdks/steamsetsmaintenance/README.md)

* [create](docs/sdks/steamsetsmaintenance/README.md#create) - Create a maintenance event
* [delete](docs/sdks/steamsetsmaintenance/README.md#delete) - Hard-delete a maintenance event or an announcement
* [list](docs/sdks/steamsetsmaintenance/README.md#list) - Admin: list every maintenance event including disabled and scheduled
* [listAudit](docs/sdks/steamsetsmaintenance/README.md#listaudit) - Admin: the audit log of maintenance events and announcements, newest first
* [update](docs/sdks/steamsetsmaintenance/README.md#update) - Update a maintenance event (any subset of fields)

#### [Admin.Oauth](docs/sdks/oauth/README.md)

* [approve](docs/sdks/oauth/README.md#approve) - Approve an MCP sign-in with a security key
* [inspect](docs/sdks/oauth/README.md#inspect) - Read an MCP sign-in request

#### [Admin.PrivacyRequest](docs/sdks/privacyrequest/README.md)

* [list](docs/sdks/privacyrequest/README.md#list) - List the requests to be removed from SteamSets
* [update](docs/sdks/privacyrequest/README.md#update) - Approve a request to be removed from SteamSets

#### [Admin.Roles](docs/sdks/steamsetsroles/README.md)

* [addHolder](docs/sdks/steamsetsroles/README.md#addholder) - Add a role member
* [create](docs/sdks/steamsetsroles/README.md#create) - Create a role
* [delete](docs/sdks/steamsetsroles/README.md#delete) - Delete a role
* [list](docs/sdks/steamsetsroles/README.md#list) - List roles
* [listHolders](docs/sdks/steamsetsroles/README.md#listholders) - List role members
* [removeHolder](docs/sdks/steamsetsroles/README.md#removeholder) - Remove a role member
* [reorder](docs/sdks/steamsetsroles/README.md#reorder) - Reorder roles
* [setGrants](docs/sdks/steamsetsroles/README.md#setgrants) - Set a role's grants
* [setResources](docs/sdks/steamsetsroles/README.md#setresources) - Set a role's resources
* [setSettings](docs/sdks/steamsetsroles/README.md#setsettings) - Set a role's settings
* [update](docs/sdks/steamsetsroles/README.md#update) - Update a role
* [uploadIcon](docs/sdks/steamsetsroles/README.md#uploadicon) - Upload a role icon

#### [Admin.SecurityKeys](docs/sdks/securitykeys/README.md)

* [add](docs/sdks/securitykeys/README.md#add) - Register a security key
* [approveFirst](docs/sdks/securitykeys/README.md#approvefirst) - Approve another staff member's first security key
* [beginAdd](docs/sdks/securitykeys/README.md#beginadd) - Open a security key registration
* [beginCheck](docs/sdks/securitykeys/README.md#begincheck) - Open a security key check
* [clear](docs/sdks/securitykeys/README.md#clear) - Clear another staff member's security keys
* [list](docs/sdks/securitykeys/README.md#list) - List a staff member's security keys
* [remove](docs/sdks/securitykeys/README.md#remove) - Remove one of your security keys
* [signIn](docs/sdks/securitykeys/README.md#signin) - Confirm a sign-in with a security key
* [stepUp](docs/sdks/securitykeys/README.md#stepup) - Approve one write of a config setting with a security key

### [Analytics](docs/sdks/analytics/README.md)

* [trackEvent](docs/sdks/analytics/README.md#trackevent) - Track a frontend-only profile view. Frontend API key + logged-in users only.
* [trackSearchParse](docs/sdks/analytics/README.md#tracksearchparse) - Record what the search parse model read from a settled query
* [trackSearches](docs/sdks/analytics/README.md#tracksearches) - Record the site's settled searches and the results opened from them

### [App](docs/sdks/app/README.md)

* [get](docs/sdks/app/README.md#get) - Get the trading card badges of apps
* [list](docs/sdks/app/README.md#list) - List every app with trading cards
* [listCapsules](docs/sdks/app/README.md#listcapsules) - List the small capsule art of apps
* [queueUpdate](docs/sdks/app/README.md#queueupdate) - Queue app update
* [appBadgesFile](docs/sdks/app/README.md#appbadgesfile) - Download every app's card count and name
* [appBadgesSlimFile](docs/sdks/app/README.md#appbadgesslimfile) - Download every app's card count

### [Apps](docs/sdks/apps/README.md)

* [~~listBadges~~](docs/sdks/apps/README.md#listbadges) - List app badges :warning: **Deprecated**
* [listOwners](docs/sdks/apps/README.md#listowners) - List accounts that own an app (highest playtime first). Donator perk — page size scales with Patreon tier.

### [Badge](docs/sdks/badge/README.md)

* [plan](docs/sdks/badge/README.md#plan) - Plan which Steam Market sets to craft to reach a level

### [Badges](docs/sdks/badges/README.md)

* [claimTagReviews](docs/sdks/badges/README.md#claimtagreviews) - Claim badge tag reviews
* [getTags](docs/sdks/badges/README.md#gettags) - Get a badge's tags for editing
* [listCrafters](docs/sdks/badges/README.md#listcrafters) - List accounts that own a badge (earliest completion first). Donator perk — page size scales with Patreon tier.
* [listTags](docs/sdks/badges/README.md#listtags) - List badge tags
* [reviseTagReview](docs/sdks/badges/README.md#revisetagreview) - Revise a completed badge tag review
* [setTags](docs/sdks/badges/README.md#settags) - Replace a badge's tags
* [submitTagReview](docs/sdks/badges/README.md#submittagreview) - Submit a badge tag review

### [Bot](docs/sdks/bot/README.md)

* [claim](docs/sdks/bot/README.md#claim) - List or claim a bot by signing in to Steam as it
* [createKey](docs/sdks/bot/README.md#createkey) - Make a push key for all your bots
* [delete](docs/sdks/bot/README.md#delete) - Delete a directory bot
* [deleteMany](docs/sdks/bot/README.md#deletemany) - Delete many directory bots
* [get](docs/sdks/bot/README.md#get) - Get one bot with its set stock and history
* [list](docs/sdks/bot/README.md#list) - List the bots in the bot directory
* [listMine](docs/sdks/bot/README.md#listmine) - List your own directory bots
* [plan](docs/sdks/bot/README.md#plan) - Plan which sets to buy from which bots to reach a level
* [push](docs/sdks/bot/README.md#push) - Push a bot's status, prices, stock and features
* [register](docs/sdks/bot/README.md#register) - List a bot in the bot directory
* [registerMany](docs/sdks/bot/README.md#registermany) - List many bots in the bot directory
* [rotateKey](docs/sdks/bot/README.md#rotatekey) - Rotate a bot's API key
* [setListed](docs/sdks/bot/README.md#setlisted) - Show or hide one of your bots or websites
* [stats](docs/sdks/bot/README.md#stats) - Get a directory bot's daily unique visitors
* [track](docs/sdks/bot/README.md#track) - Record directory bots a visitor saw, opened or clicked through to
* [~~update~~](docs/sdks/bot/README.md#update) - Report a bot's status, prices and stock :warning: **Deprecated**

### [Donate](docs/sdks/donate/README.md)

* [getGoal](docs/sdks/donate/README.md#getgoal) - Get this month's donation goal progress
* [getPrepaid](docs/sdks/donate/README.md#getprepaid) - Get your prepaid supporter balance
* [updatePrepaid](docs/sdks/donate/README.md#updateprepaid) - Choose the tier your prepaid balance pays for

### [Exchange](docs/sdks/exchange/README.md)

* [cardPrices](docs/sdks/exchange/README.md#cardprices) - Read market prices for cards by class id
* [classifyInventory](docs/sdks/exchange/README.md#classifyinventory) - Classify an inventory for the card exchange

### [Flags](docs/sdks/flags/README.md)

* [getDefaults](docs/sdks/flags/README.md#getdefaults) - Get the flags for an anonymous caller

### [Group](docs/sdks/group/README.md)

* [get](docs/sdks/group/README.md#get) - Get Steam groups by id
* [liveCounts](docs/sdks/group/README.md#livecounts) - Get Steam group live member counts
* [queueUpdate](docs/sdks/group/README.md#queueupdate) - Queue group update

### [Inventory](docs/sdks/inventory/README.md)

* [list](docs/sdks/inventory/README.md#list) - List the items in an account's inventory

### [Item](docs/sdks/item/README.md)

* [findOwners](docs/sdks/item/README.md#findowners) - Find owners of one or more trading cards or booster packs. Friend paths from the requester are included for logged-in callers.
* [findSpareHolders](docs/sdks/item/README.md#findspareholders) - Find accounts with a spare copy of one or more trading cards: a copy their badge does not need. Only cards with few owners are looked up. Every caller gets the totals. A donator gets the holders, nearest in the friend graph first.
* [findWanters](docs/sdks/item/README.md#findwanters) - Find accounts that want one or more trading cards: they watch the card, have it on their wishlist, or need it to finish a set they almost have, and do not own it. Every caller gets the totals. A donator gets the wanters, nearest in the friend graph first.
* [get](docs/sdks/item/README.md#get) - Get trading items by class id or app

### [Kv](docs/sdks/kv/README.md)

* [delete](docs/sdks/kv/README.md#delete) - Delete a user's key/value entry
* [list](docs/sdks/kv/README.md#list) - List a user's stored key/value entries
* [set](docs/sdks/kv/README.md#set) - Set a user's key/value entry

### [Leaderboard](docs/sdks/leaderboard/README.md)

* [getAccount](docs/sdks/leaderboard/README.md#getaccount) - Get account leaderboard
* [getBucketLeaders](docs/sdks/leaderboard/README.md#getbucketleaders) - Get the top account in each value bucket
* [getChanges](docs/sdks/leaderboard/README.md#getchanges) - Top movers in a windowed delta on a leaderboard
* [getGroup](docs/sdks/leaderboard/README.md#getgroup) - Get group leaderboard
* [getLevelWindows](docs/sdks/leaderboard/README.md#getlevelwindows) - Get the XP rank and the accounts around it for every level in a range
* [getLowestRanks](docs/sdks/leaderboard/README.md#getlowestranks) - Get lowest ranked accounts
* [previewAccountRank](docs/sdks/leaderboard/README.md#previewaccountrank) - Preview account rank

### [Leaderboards](docs/sdks/leaderboards/README.md)

* [list](docs/sdks/leaderboards/README.md#list) - List leaderboard badges

### [Live](docs/sdks/live/README.md)

* [subscribe](docs/sdks/live/README.md#subscribe) - Stream live topics: wakes for the caller's own data and the values of public topics

### [Maintenance](docs/sdks/maintenance/README.md)

* [list](docs/sdks/maintenance/README.md#list) - List currently active maintenance events and announcements

### [Market](docs/sdks/market/README.md)

* [listCurrencies](docs/sdks/market/README.md#listcurrencies) - List Steam currency rates

### [Packs](docs/sdks/packs/README.md)

* [open](docs/sdks/packs/README.md#open) - Open the booster pack on the 404 page

### [Roles](docs/sdks/roles/README.md)

* [listCustom](docs/sdks/roles/README.md#listcustom) - List roles

### [Search](docs/sdks/search/README.md)

* [getTrending](docs/sdks/search/README.md#gettrending) - Top search queries in a window, by search count
* [parseQuery](docs/sdks/search/README.md#parsequery) - Read the filters a typed search asks for

### [Site](docs/sdks/site/README.md)

* [announceVersion](docs/sdks/site/README.md#announceversion) - Announce the build a frontend app runs, so its open tabs can offer a refresh. Frontend API key only.

### [Staff](docs/sdks/staff/README.md)

* [list](docs/sdks/staff/README.md#list) - List staff members

### [Stats](docs/sdks/stats/README.md)

* [get](docs/sdks/stats/README.md#get) - Get platform statistics

### [Website](docs/sdks/website/README.md)

* [push](docs/sdks/website/README.md#push) - Push a website's status, market and coins
* [register](docs/sdks/website/README.md#register) - List a website in the bot directory
* [rotateKey](docs/sdks/website/README.md#rotatekey) - Rotate a website's push key
* [verify](docs/sdks/website/README.md#verify) - Check the proof that you run a website's host

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Server-sent event streaming [eventstream] -->
## Server-sent event streaming

[Server-sent events][mdn-sse] are used to stream content from certain
operations. These operations will expose the stream as an async iterable that
can be consumed using a [`for await...of`][mdn-for-await-of] loop. The loop will
terminate when the server no longer has any events to send and closes the
underlying connection.

```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await steamSets.live.subscribe({
    topics: null,
  });

  if (result.serverSentEvents == null) {
    throw new Error("failed to create stream: received null value");
  }
  for await (const event of result.serverSentEvents) {
    console.log(event);
  }
}

run();

```

[mdn-sse]: https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events
[mdn-for-await-of]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of
<!-- End Server-sent event streaming [eventstream] -->

<!-- Start Pagination [pagination] -->
## Pagination

Some of the endpoints in this SDK support pagination. To use pagination, you
make your SDK calls as usual, but the returned response object will also be an
async iterable that can be consumed using the [`for await...of`][for-await-of]
syntax.

[for-await-of]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of

Here's an example of one such pagination call:

```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await steamSets.account.compareBadges({
    accounts: [
      {},
    ],
  });

  for await (const page of result) {
    console.log(page);
  }
}

run();

```
<!-- End Pagination [pagination] -->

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
  const result = await steamSets.account.addPushSubscription({
    auth: "<value>",
    endpoint: "<value>",
    p256dh: "<value>",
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
  const result = await steamSets.account.addPushSubscription({
    auth: "<value>",
    endpoint: "<value>",
    p256dh: "<value>",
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
    const result = await steamSets.account.addPushSubscription({
      auth: "<value>",
      endpoint: "<value>",
      p256dh: "<value>",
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
  const result = await steamSets.account.addPushSubscription({
    auth: "<value>",
    endpoint: "<value>",
    p256dh: "<value>",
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
  const result = await steamSets.account.addPushSubscription({
    auth: "<value>",
    endpoint: "<value>",
    p256dh: "<value>",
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
  const result = await steamSets.account.addPushSubscription({
    auth: "<value>",
    endpoint: "<value>",
    p256dh: "<value>",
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

- [`accountAddPushSubscription`](docs/sdks/account/README.md#addpushsubscription) - Get push notifications in this browser
- [`accountArchiveNotifications`](docs/sdks/account/README.md#archivenotifications) - Archive notifications or move them back to the inbox
- [`accountBookmarkBadge`](docs/sdks/account/README.md#bookmarkbadge) - Bookmark or unbookmark a badge
- [`accountBookRefresh`](docs/sdks/account/README.md#bookrefresh) - Book an account refresh for when your cooldown ends
- [`accountCancelRefreshBooking`](docs/sdks/account/README.md#cancelrefreshbooking) - Cancel a booked account refresh
- [`accountCompareBadges`](docs/sdks/account/README.md#comparebadges) - Compare badge collections between accounts
- [`accountCreateConnection`](docs/sdks/account/README.md#createconnection) - Create OAuth or domain connection
- [`accountCreateDeveloperApp`](docs/sdks/account/README.md#createdeveloperapp) - Create developer application
- [`accountDeleteConnection`](docs/sdks/account/README.md#deleteconnection) - Delete OAuth or domain connection
- [`accountDeleteDeveloperApp`](docs/sdks/account/README.md#deletedeveloperapp) - Delete developer application
- [`accountDeleteNotifications`](docs/sdks/account/README.md#deletenotifications) - Delete notifications
- [`accountDeleteOtherSessions`](docs/sdks/account/README.md#deleteothersessions) - Sign out every other session
- [`accountDeleteSession`](docs/sdks/account/README.md#deletesession) - Delete user session
- [`accountFindFriendPath`](docs/sdks/account/README.md#findfriendpath) - Find up to N shortest friend paths between two accounts
- [`accountGet`](docs/sdks/account/README.md#get) - Get Steam accounts
- [`accountGetAchievements`](docs/sdks/account/README.md#getachievements) - Get an account's Steam achievements in some games
- [`accountGetBadgeHeatmap`](docs/sdks/account/README.md#getbadgeheatmap) - Get monthly badge crafting counts for an account
- [`accountGetBadgeStats`](docs/sdks/account/README.md#getbadgestats) - Get account badge statistics
- [`accountGetDataPoints`](docs/sdks/account/README.md#getdatapoints) - Get account data points for charts
- [`accountGetInfo`](docs/sdks/account/README.md#getinfo) - Get account profile information
- [`accountGetNotificationSettings`](docs/sdks/account/README.md#getnotificationsettings) - Get the account's notification settings
- [`accountGetRefreshBooking`](docs/sdks/account/README.md#getrefreshbooking) - Get your booked account refresh
- [`accountGetRemovalRequest`](docs/sdks/account/README.md#getremovalrequest) - Get the signed-in account's removal request
- [`accountGetSession`](docs/sdks/account/README.md#getsession) - Get user session information
- [`accountGetSettings`](docs/sdks/account/README.md#getsettings) - Get account settings
- [`accountGetTrending`](docs/sdks/account/README.md#gettrending) - Top accounts by unique viewers in a window
- [`accountGetViewStats`](docs/sdks/account/README.md#getviewstats) - Get profile view counts (24h/7d/30d × unique/total) for an account
- [`accountIgnoreTradeMatch`](docs/sdks/account/README.md#ignoretradematch) - Ignore an account in the trade matches, or restore it
- [`accountListApps`](docs/sdks/account/README.md#listapps) - List account owned apps
- [`accountListBadgeBookmarks`](docs/sdks/account/README.md#listbadgebookmarks) - List bookmarked badges
- [`accountListBadges`](docs/sdks/account/README.md#listbadges) - List account badges
- [`accountListCardWatches`](docs/sdks/account/README.md#listcardwatches) - List the trading cards the account watches
- [`accountListFriends`](docs/sdks/account/README.md#listfriends) - List account friends
- [`accountListIgnoredTradeMatches`](docs/sdks/account/README.md#listignoredtradematches) - List the accounts that the account ignores in its trade matches
- [`accountListInventoryItems`](docs/sdks/account/README.md#listinventoryitems) - List the community items in your inventory
- [`accountListJoinedGroups`](docs/sdks/account/README.md#listjoinedgroups) - List the groups you are a member of
- [`accountListLeaderboardHistory`](docs/sdks/account/README.md#listleaderboardhistory) - Get leaderboard history
- [`accountListNeededCards`](docs/sdks/account/README.md#listneededcards) - List the cards the account misses to finish sets it almost has
- [`accountListNotifications`](docs/sdks/account/README.md#listnotifications) - List the account's inbox or archive
- [`accountListOwnedGroups`](docs/sdks/account/README.md#listownedgroups) - List groups owned by account
- [`accountListSpareCards`](docs/sdks/account/README.md#listsparecards) - List the account's spare trading cards that another account wants
- [`accountListTradeSwaps`](docs/sdks/account/README.md#listtradeswaps) - List the people the account can swap trading cards with
- [`accountLogin`](docs/sdks/account/README.md#login) - Login with Steam
- [`accountLogout`](docs/sdks/account/README.md#logout) - Logout from session
- [`accountMarkNotificationsRead`](docs/sdks/account/README.md#marknotificationsread) - Mark notifications read or unread
- [`accountMeListAppIds`](docs/sdks/me/README.md#listappids) - List the apps you own
- [`accountMeListBadges`](docs/sdks/me/README.md#listbadges) - List your crafted badges
- [`accountMeListInventorySets`](docs/sdks/me/README.md#listinventorysets) - List the card sets in your inventory
- [`accountMeRefreshInventory`](docs/sdks/me/README.md#refreshinventory) - Refresh your inventory
- [`accountQueueInventoryRefresh`](docs/sdks/account/README.md#queueinventoryrefresh) - Queue inventory refresh
- [`accountQueueUpdate`](docs/sdks/account/README.md#queueupdate) - Queue account update
- [`accountReconnectConnection`](docs/sdks/account/README.md#reconnectconnection) - Reconnect OAuth connection
- [`accountRefreshSession`](docs/sdks/account/README.md#refreshsession) - Refresh session token
- [`accountRemovePushSubscription`](docs/sdks/account/README.md#removepushsubscription) - Stop push notifications on one device
- [`accountRequestRemoval`](docs/sdks/account/README.md#requestremoval) - Ask staff to remove the signed-in account from SteamSets
- [`accountResolveMany`](docs/sdks/account/README.md#resolvemany) - Resolve SteamIDs and vanities to accounts
- [`accountSendEmailVerification`](docs/sdks/account/README.md#sendemailverification) - Send email verification
- [`accountSendTestPush`](docs/sdks/account/README.md#sendtestpush) - Send a test push notification
- [`accountSetTradeMatchVisibility`](docs/sdks/account/README.md#settradematchvisibility) - Show or hide the account in other accounts' trade matches
- [`accountSetWishlistWatch`](docs/sdks/account/README.md#setwishlistwatch) - Watch every trading card on the wishlist
- [`accountSubscribeEmail`](docs/sdks/account/README.md#subscribeemail) - Subscribe to email notifications
- [`accountUpdateConnection`](docs/sdks/account/README.md#updateconnection) - Update OAuth connection
- [`accountUpdateDeveloperApp`](docs/sdks/account/README.md#updatedeveloperapp) - Update developer application
- [`accountUpdateNotificationSettings`](docs/sdks/account/README.md#updatenotificationsettings) - Turn notifications on or off per channel
- [`accountUpdateProgress`](docs/sdks/account/README.md#updateprogress) - Get the live progress of an account's most recent update.
- [`accountUpdateRole`](docs/sdks/account/README.md#updaterole) - Update account role
- [`accountUpdateSettings`](docs/sdks/account/README.md#updatesettings) - Update account settings
- [`accountUpdateVanity`](docs/sdks/account/README.md#updatevanity) - Update account vanity URL
- [`accountVerifyConnection`](docs/sdks/account/README.md#verifyconnection) - Verify OAuth connection
- [`accountVerifyEmail`](docs/sdks/account/README.md#verifyemail) - Verify email address
- [`accountWatchCard`](docs/sdks/account/README.md#watchcard) - Watch or stop watching a trading card
- [`activityListAccountFeed`](docs/sdks/activity/README.md#listaccountfeed) - List the activity feed for a single account (profile timeline)
- [`activityListAccountTimeline`](docs/sdks/activity/README.md#listaccounttimeline) - List an account's activity as rows, with each burst of crafts as one row
- [`activityListGlobalFeed`](docs/sdks/activity/README.md#listglobalfeed) - List the global activity feed
- [`adminAddSteamApiKey`](docs/sdks/admin/README.md#addsteamapikey) - Add a Steam Web API key
- [`adminAnnotations`](docs/sdks/admin/README.md#annotations) - Admin: what changed in a window, for the chart marks: settings, flags, staff actions, Cloudflare rules, the bot scorer and maintenance
- [`adminAnnouncementCreate`](docs/sdks/announcement/README.md#create) - Create an announcement
- [`adminAnnouncementList`](docs/sdks/announcement/README.md#list) - Admin: list every announcement including disabled and scheduled
- [`adminAnnouncementUpdate`](docs/sdks/announcement/README.md#update) - Update an announcement (any subset of fields)
- [`adminAuditList`](docs/sdks/audit/README.md#list) - List the admin audit log
- [`adminBadgeTagsActivity`](docs/sdks/badgetags/README.md#activity) - List badge tag activity
- [`adminBadgeTagsOverview`](docs/sdks/badgetags/README.md#overview) - Badge tagging dashboard
- [`adminBadgeTagsQueue`](docs/sdks/badgetags/README.md#queue) - Show the badge tag review queue
- [`adminBadgeTagsReleaseClaim`](docs/sdks/badgetags/README.md#releaseclaim) - Release badge tag claims
- [`adminBadgeTagsRequeue`](docs/sdks/badgetags/README.md#requeue) - Put badges back in the tag review queue
- [`adminBadgeTagsTaggers`](docs/sdks/badgetags/README.md#taggers) - List badge scouts and their work
- [`adminBanPlayer`](docs/sdks/admin/README.md#banplayer) - Ban a player from the configured game
- [`adminCrawlerStats`](docs/sdks/crawler/README.md#stats) - Admin: crawler cursors, queue and run history
- [`adminCreateScrapeBot`](docs/sdks/admin/README.md#createscrapebot) - Add a directory bot measured by the inventory scraper
- [`adminDeleteSteamApiKey`](docs/sdks/admin/README.md#deletesteamapikey) - Delete a Steam Web API key
- [`adminDiscordLinkConfirm`](docs/sdks/discordlink/README.md#confirm) - Confirm the Discord account connected to your account
- [`adminDiscordLinkGet`](docs/sdks/discordlink/README.md#get) - Get your Discord connection and its confirmation
- [`adminDiscordLinkRemoveConfirmation`](docs/sdks/discordlink/README.md#removeconfirmation) - Remove your Discord confirmation
- [`adminDonationsListMonth`](docs/sdks/donations/README.md#listmonth) - List how a month's donation goal adds up
- [`adminEventsCounts`](docs/sdks/events/README.md#counts) - Count a product's staff events
- [`adminEventsList`](docs/sdks/events/README.md#list) - List a product's staff events
- [`adminExportSteamApiKeys`](docs/sdks/admin/README.md#exportsteamapikeys) - Export Steam Web API keys in plaintext
- [`adminFeatureUsage`](docs/sdks/admin/README.md#featureusage) - Admin: page views, sessions and custom events per feature, with trends and series
- [`adminFeatureUsageBreakdown`](docs/sdks/admin/README.md#featureusagebreakdown) - Admin: one custom event's sends per property value, split by route, week, day, country or device
- [`adminFeatureUsageClicks`](docs/sdks/admin/README.md#featureusageclicks) - Admin: the clicks on one page of a feature per section and target, and where the newest landed
- [`adminFeatureUsageFlow`](docs/sdks/admin/README.md#featureusageflow) - Admin: the steps sessions take through one feature's custom events after they view its pages
- [`adminFindSteamApiKey`](docs/sdks/admin/README.md#findsteamapikey) - Find a stored Steam Web API key by its plaintext
- [`adminFlagsDelete`](docs/sdks/steamsetsflags/README.md#delete) - Delete a feature flag
- [`adminFlagsDeleteOverride`](docs/sdks/steamsetsflags/README.md#deleteoverride) - Delete a flag override for an account
- [`adminFlagsGetAccount`](docs/sdks/steamsetsflags/README.md#getaccount) - Get the flags for an account
- [`adminFlagsList`](docs/sdks/steamsetsflags/README.md#list) - List feature flags
- [`adminFlagsSetOverride`](docs/sdks/steamsetsflags/README.md#setoverride) - Set a flag override for an account
- [`adminFlagsUpdate`](docs/sdks/steamsetsflags/README.md#update) - Update a feature flag
- [`adminGetAccount`](docs/sdks/admin/README.md#getaccount) - Get account for admin
- [`adminGetBot`](docs/sdks/admin/README.md#getbot) - Get everything stored about a directory bot
- [`adminGetPlayerBanStatus`](docs/sdks/admin/README.md#getplayerbanstatus) - Get a player's game-ban status
- [`adminGiveawaysUploadArtwork`](docs/sdks/giveaways/README.md#uploadartwork) - Upload giveaway artwork
- [`adminListBotBrands`](docs/sdks/admin/README.md#listbotbrands) - List every bot brand
- [`adminListBotChanges`](docs/sdks/admin/README.md#listbotchanges) - List a directory bot's changes
- [`adminListBotPushIssues`](docs/sdks/admin/README.md#listbotpushissues) - List bot push issues by client version
- [`adminListBots`](docs/sdks/admin/README.md#listbots) - List and search directory bots
- [`adminListHiddenAccounts`](docs/sdks/admin/README.md#listhiddenaccounts) - List hidden, opted-out and restricted accounts
- [`adminListLinkedAccounts`](docs/sdks/admin/README.md#listlinkedaccounts) - List the accounts that share a browser, a device or a network with an account
- [`adminListSteamApiKeys`](docs/sdks/admin/README.md#liststeamapikeys) - List Steam Web API keys
- [`adminListUsers`](docs/sdks/admin/README.md#listusers) - List new and active users
- [`adminMaintenanceCreate`](docs/sdks/steamsetsmaintenance/README.md#create) - Create a maintenance event
- [`adminMaintenanceDelete`](docs/sdks/steamsetsmaintenance/README.md#delete) - Hard-delete a maintenance event or an announcement
- [`adminMaintenanceList`](docs/sdks/steamsetsmaintenance/README.md#list) - Admin: list every maintenance event including disabled and scheduled
- [`adminMaintenanceListAudit`](docs/sdks/steamsetsmaintenance/README.md#listaudit) - Admin: the audit log of maintenance events and announcements, newest first
- [`adminMaintenanceUpdate`](docs/sdks/steamsetsmaintenance/README.md#update) - Update a maintenance event (any subset of fields)
- [`adminOauthApprove`](docs/sdks/oauth/README.md#approve) - Approve an MCP sign-in with a security key
- [`adminOauthInspect`](docs/sdks/oauth/README.md#inspect) - Read an MCP sign-in request
- [`adminPrivacyRequestList`](docs/sdks/privacyrequest/README.md#list) - List the requests to be removed from SteamSets
- [`adminPrivacyRequestUpdate`](docs/sdks/privacyrequest/README.md#update) - Approve a request to be removed from SteamSets
- [`adminRestrictAccount`](docs/sdks/admin/README.md#restrictaccount) - Restrict an account: hide it site-wide and lock it out of login
- [`adminRevealSteamApiKey`](docs/sdks/admin/README.md#revealsteamapikey) - Reveal a Steam Web API key
- [`adminRolesAddHolder`](docs/sdks/steamsetsroles/README.md#addholder) - Add a role member
- [`adminRolesCreate`](docs/sdks/steamsetsroles/README.md#create) - Create a role
- [`adminRolesDelete`](docs/sdks/steamsetsroles/README.md#delete) - Delete a role
- [`adminRolesList`](docs/sdks/steamsetsroles/README.md#list) - List roles
- [`adminRolesListHolders`](docs/sdks/steamsetsroles/README.md#listholders) - List role members
- [`adminRolesRemoveHolder`](docs/sdks/steamsetsroles/README.md#removeholder) - Remove a role member
- [`adminRolesReorder`](docs/sdks/steamsetsroles/README.md#reorder) - Reorder roles
- [`adminRolesSetGrants`](docs/sdks/steamsetsroles/README.md#setgrants) - Set a role's grants
- [`adminRolesSetResources`](docs/sdks/steamsetsroles/README.md#setresources) - Set a role's resources
- [`adminRolesSetSettings`](docs/sdks/steamsetsroles/README.md#setsettings) - Set a role's settings
- [`adminRolesUpdate`](docs/sdks/steamsetsroles/README.md#update) - Update a role
- [`adminRolesUploadIcon`](docs/sdks/steamsetsroles/README.md#uploadicon) - Upload a role icon
- [`adminSaveBotBrand`](docs/sdks/admin/README.md#savebotbrand) - Create or edit a bot brand and its sponsorship
- [`adminSearchQueries`](docs/sdks/admin/README.md#searchqueries) - Admin: what people search for, what finds nothing and which words no filter understood
- [`adminSecurityKeysAdd`](docs/sdks/securitykeys/README.md#add) - Register a security key
- [`adminSecurityKeysApproveFirst`](docs/sdks/securitykeys/README.md#approvefirst) - Approve another staff member's first security key
- [`adminSecurityKeysBeginAdd`](docs/sdks/securitykeys/README.md#beginadd) - Open a security key registration
- [`adminSecurityKeysBeginCheck`](docs/sdks/securitykeys/README.md#begincheck) - Open a security key check
- [`adminSecurityKeysClear`](docs/sdks/securitykeys/README.md#clear) - Clear another staff member's security keys
- [`adminSecurityKeysList`](docs/sdks/securitykeys/README.md#list) - List a staff member's security keys
- [`adminSecurityKeysRemove`](docs/sdks/securitykeys/README.md#remove) - Remove one of your security keys
- [`adminSecurityKeysSignIn`](docs/sdks/securitykeys/README.md#signin) - Confirm a sign-in with a security key
- [`adminSecurityKeysStepUp`](docs/sdks/securitykeys/README.md#stepup) - Approve one write of a config setting with a security key
- [`adminTestSteamApiKey`](docs/sdks/admin/README.md#teststeamapikey) - Test a Steam Web API key against Steam
- [`adminTraffic`](docs/sdks/admin/README.md#traffic) - Admin: who reached steamsets.com in the window, what Cloudflare stopped and the busiest crawlers
- [`adminTrafficAction`](docs/sdks/admin/README.md#trafficaction) - Admin: pardon or enforce a user agent, pardon an IP or a range, block a crawler, sync the cluster rule, delete a hand rule, or apply, dismiss, snooze or undo a suggested rule
- [`adminTrafficCluster`](docs/sdks/admin/README.md#trafficcluster) - Admin: one device cluster's beacons, browser signals, networks and page loads in the window
- [`adminTrafficDefenses`](docs/sdks/admin/README.md#trafficdefenses) - Admin: the bot scorer's verdicts and lists and the zone's custom rules with what each did in the window
- [`adminUnbanPlayer`](docs/sdks/admin/README.md#unbanplayer) - Remove a player's game ban
- [`adminUpdateAccount`](docs/sdks/admin/README.md#updateaccount) - Update staff-managed account fields (custom donations, staff note, staff title, country override)
- [`adminUpdateBot`](docs/sdks/admin/README.md#updatebot) - Edit a directory bot
- [`adminUpdateBots`](docs/sdks/admin/README.md#updatebots) - Edit many directory bots
- [`adminUpdateCosmetics`](docs/sdks/admin/README.md#updatecosmetics) - Update an account's vanity, theme color, name effect and supporter streak
- [`adminUpdateResources`](docs/sdks/admin/README.md#updateresources) - Update account resources
- [`adminUpdateRoleOverride`](docs/sdks/admin/README.md#updateroleoverride) - Set or remove a tier role override for an account
- [`adminUpdateRoles`](docs/sdks/admin/README.md#updateroles) - Update account roles
- [`adminUpdateWebsite`](docs/sdks/admin/README.md#updatewebsite) - Edit a directory website
- [`analyticsTrackEvent`](docs/sdks/analytics/README.md#trackevent) - Track a frontend-only profile view. Frontend API key + logged-in users only.
- [`analyticsTrackSearches`](docs/sdks/analytics/README.md#tracksearches) - Record the site's settled searches and the results opened from them
- [`analyticsTrackSearchParse`](docs/sdks/analytics/README.md#tracksearchparse) - Record what the search parse model read from a settled query
- [`appAppBadgesFile`](docs/sdks/app/README.md#appbadgesfile) - Download every app's card count and name
- [`appAppBadgesSlimFile`](docs/sdks/app/README.md#appbadgesslimfile) - Download every app's card count
- [`appGet`](docs/sdks/app/README.md#get) - Get the trading card badges of apps
- [`appList`](docs/sdks/app/README.md#list) - List every app with trading cards
- [`appListCapsules`](docs/sdks/app/README.md#listcapsules) - List the small capsule art of apps
- [`appQueueUpdate`](docs/sdks/app/README.md#queueupdate) - Queue app update
- [`appsListOwners`](docs/sdks/apps/README.md#listowners) - List accounts that own an app (highest playtime first). Donator perk — page size scales with Patreon tier.
- [`badgePlan`](docs/sdks/badge/README.md#plan) - Plan which Steam Market sets to craft to reach a level
- [`badgesClaimTagReviews`](docs/sdks/badges/README.md#claimtagreviews) - Claim badge tag reviews
- [`badgesGetTags`](docs/sdks/badges/README.md#gettags) - Get a badge's tags for editing
- [`badgesListCrafters`](docs/sdks/badges/README.md#listcrafters) - List accounts that own a badge (earliest completion first). Donator perk — page size scales with Patreon tier.
- [`badgesListTags`](docs/sdks/badges/README.md#listtags) - List badge tags
- [`badgesReviseTagReview`](docs/sdks/badges/README.md#revisetagreview) - Revise a completed badge tag review
- [`badgesSetTags`](docs/sdks/badges/README.md#settags) - Replace a badge's tags
- [`badgesSubmitTagReview`](docs/sdks/badges/README.md#submittagreview) - Submit a badge tag review
- [`botClaim`](docs/sdks/bot/README.md#claim) - List or claim a bot by signing in to Steam as it
- [`botCreateKey`](docs/sdks/bot/README.md#createkey) - Make a push key for all your bots
- [`botDelete`](docs/sdks/bot/README.md#delete) - Delete a directory bot
- [`botDeleteMany`](docs/sdks/bot/README.md#deletemany) - Delete many directory bots
- [`botGet`](docs/sdks/bot/README.md#get) - Get one bot with its set stock and history
- [`botList`](docs/sdks/bot/README.md#list) - List the bots in the bot directory
- [`botListMine`](docs/sdks/bot/README.md#listmine) - List your own directory bots
- [`botPlan`](docs/sdks/bot/README.md#plan) - Plan which sets to buy from which bots to reach a level
- [`botPush`](docs/sdks/bot/README.md#push) - Push a bot's status, prices, stock and features
- [`botRegister`](docs/sdks/bot/README.md#register) - List a bot in the bot directory
- [`botRegisterMany`](docs/sdks/bot/README.md#registermany) - List many bots in the bot directory
- [`botRotateKey`](docs/sdks/bot/README.md#rotatekey) - Rotate a bot's API key
- [`botSetListed`](docs/sdks/bot/README.md#setlisted) - Show or hide one of your bots or websites
- [`botStats`](docs/sdks/bot/README.md#stats) - Get a directory bot's daily unique visitors
- [`botTrack`](docs/sdks/bot/README.md#track) - Record directory bots a visitor saw, opened or clicked through to
- [`donateGetGoal`](docs/sdks/donate/README.md#getgoal) - Get this month's donation goal progress
- [`donateGetPrepaid`](docs/sdks/donate/README.md#getprepaid) - Get your prepaid supporter balance
- [`donateUpdatePrepaid`](docs/sdks/donate/README.md#updateprepaid) - Choose the tier your prepaid balance pays for
- [`exchangeCardPrices`](docs/sdks/exchange/README.md#cardprices) - Read market prices for cards by class id
- [`exchangeClassifyInventory`](docs/sdks/exchange/README.md#classifyinventory) - Classify an inventory for the card exchange
- [`flagsGetDefaults`](docs/sdks/flags/README.md#getdefaults) - Get the flags for an anonymous caller
- [`groupGet`](docs/sdks/group/README.md#get) - Get Steam groups by id
- [`groupLiveCounts`](docs/sdks/group/README.md#livecounts) - Get Steam group live member counts
- [`groupQueueUpdate`](docs/sdks/group/README.md#queueupdate) - Queue group update
- [`inventoryList`](docs/sdks/inventory/README.md#list) - List the items in an account's inventory
- [`itemFindOwners`](docs/sdks/item/README.md#findowners) - Find owners of one or more trading cards or booster packs. Friend paths from the requester are included for logged-in callers.
- [`itemFindSpareHolders`](docs/sdks/item/README.md#findspareholders) - Find accounts with a spare copy of one or more trading cards: a copy their badge does not need. Only cards with few owners are looked up. Every caller gets the totals. A donator gets the holders, nearest in the friend graph first.
- [`itemFindWanters`](docs/sdks/item/README.md#findwanters) - Find accounts that want one or more trading cards: they watch the card, have it on their wishlist, or need it to finish a set they almost have, and do not own it. Every caller gets the totals. A donator gets the wanters, nearest in the friend graph first.
- [`itemGet`](docs/sdks/item/README.md#get) - Get trading items by class id or app
- [`kvDelete`](docs/sdks/kv/README.md#delete) - Delete a user's key/value entry
- [`kvList`](docs/sdks/kv/README.md#list) - List a user's stored key/value entries
- [`kvSet`](docs/sdks/kv/README.md#set) - Set a user's key/value entry
- [`leaderboardGetAccount`](docs/sdks/leaderboard/README.md#getaccount) - Get account leaderboard
- [`leaderboardGetBucketLeaders`](docs/sdks/leaderboard/README.md#getbucketleaders) - Get the top account in each value bucket
- [`leaderboardGetChanges`](docs/sdks/leaderboard/README.md#getchanges) - Top movers in a windowed delta on a leaderboard
- [`leaderboardGetGroup`](docs/sdks/leaderboard/README.md#getgroup) - Get group leaderboard
- [`leaderboardGetLevelWindows`](docs/sdks/leaderboard/README.md#getlevelwindows) - Get the XP rank and the accounts around it for every level in a range
- [`leaderboardGetLowestRanks`](docs/sdks/leaderboard/README.md#getlowestranks) - Get lowest ranked accounts
- [`leaderboardPreviewAccountRank`](docs/sdks/leaderboard/README.md#previewaccountrank) - Preview account rank
- [`leaderboardsList`](docs/sdks/leaderboards/README.md#list) - List leaderboard badges
- [`liveSubscribe`](docs/sdks/live/README.md#subscribe) - Stream live topics: wakes for the caller's own data and the values of public topics
- [`maintenanceList`](docs/sdks/maintenance/README.md#list) - List currently active maintenance events and announcements
- [`marketListCurrencies`](docs/sdks/market/README.md#listcurrencies) - List Steam currency rates
- [`packsOpen`](docs/sdks/packs/README.md#open) - Open the booster pack on the 404 page
- [`rolesListCustom`](docs/sdks/roles/README.md#listcustom) - List roles
- [`searchGetTrending`](docs/sdks/search/README.md#gettrending) - Top search queries in a window, by search count
- [`searchParseQuery`](docs/sdks/search/README.md#parsequery) - Read the filters a typed search asks for
- [`siteAnnounceVersion`](docs/sdks/site/README.md#announceversion) - Announce the build a frontend app runs, so its open tabs can offer a refresh. Frontend API key only.
- [`staffList`](docs/sdks/staff/README.md#list) - List staff members
- [`statsGet`](docs/sdks/stats/README.md#get) - Get platform statistics
- [`websitePush`](docs/sdks/website/README.md#push) - Push a website's status, market and coins
- [`websiteRegister`](docs/sdks/website/README.md#register) - List a website in the bot directory
- [`websiteRotateKey`](docs/sdks/website/README.md#rotatekey) - Rotate a website's push key
- [`websiteVerify`](docs/sdks/website/README.md#verify) - Check the proof that you run a website's host
- ~~[`accountListCraftedLevels`](docs/sdks/account/README.md#listcraftedlevels)~~ - List crafted badge levels :warning: **Deprecated**
- ~~[`accountListInventorySets`](docs/sdks/account/README.md#listinventorysets)~~ - List inventory sets :warning: **Deprecated**
- ~~[`accountListOwnedAppIds`](docs/sdks/account/README.md#listownedappids)~~ - List owned app ids :warning: **Deprecated**
- ~~[`accountListOwnedBadges`](docs/sdks/account/README.md#listownedbadges)~~ - List owned badges :warning: **Deprecated**
- ~~[`accountRefreshInventory`](docs/sdks/account/README.md#refreshinventory)~~ - Refresh inventory :warning: **Deprecated**
- ~~[`appsListBadges`](docs/sdks/apps/README.md#listbadges)~~ - List app badges :warning: **Deprecated**
- ~~[`botUpdate`](docs/sdks/bot/README.md#update)~~ - Report a bot's status, prices and stock :warning: **Deprecated**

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
  * [Server-sent event streaming](#server-sent-event-streaming)
  * [Pagination](#pagination)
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
