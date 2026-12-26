<p align="center"><img src="images/logo.svg" width="72" alt=""></p>

<h1 align="center">Mission Complete</h1>

<p align="center">Track the games you own. Get XP, ranks and achievements for playing them.</p>

<p align="center"><a href="https://app.missioncomplete.workers.dev"><b>Open the live app</b></a><br>No sign-up needed: select <b>Continue as guest</b>.</p>

<p align="center">
<picture><source media="(prefers-color-scheme: light)" srcset="images/hq-light.webp"><img src="images/hq-dark.webp" width="69.4%" alt="HQ, the home page: a rank and XP bar, the games being played as cover cards, and the next achievements."></picture>
<picture><source media="(prefers-reduced-motion: reduce)" srcset="images/reward-still.webp"><source media="(prefers-color-scheme: light)" srcset="images/reward-light.webp"><img src="images/reward-dark.webp" width="28.8%" alt="The reward screen after finishing a game: XP lines add up, the level bar fills, confetti falls for a promotion to Major, and two achievements flip in."></picture>
</p>

Most game trackers feel like admin: a list you mean to update. Mission Complete makes updating it the fun part. This repository shows what the app does, how it's built and why. **The source code is private.** [Ask to see it](#about-the-code).

## How it works

1. **Acquire.** Search for any game and add it on the platform you own it on, or mark it as a target for your wishlist. You can also bring in your whole Steam library at once.
2. **Play.** That's the mission.
3. **Debrief.** Log your progress, your hours and a note in a few taps. The form shows what the debrief will pay before you file it.
4. **Get rewarded.** Finishing a game, levelling up or earning an achievement gets the full reveal. HQ then suggests what to play next.

<table>
<tr>
<td colspan="2"><picture><source media="(prefers-color-scheme: light)" srcset="images/game-light.webp"><img src="images/game-dark.webp" alt="The page of Baldur's Gate III: its art and logo, copies on PC and PS5 that are linked, a progress line at 34% with a stop for each debrief, and the note from last time."></picture><br><b>A page for every game.</b> Its art, your progress with a stop for each debrief, and the note you left yourself last time. Trailers, awards and how long it takes to finish are there too.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/hangar.webp" alt="The Hangar page with finished games as cover cards."><br><b>Hangar.</b> Your games as cards. Finished ones get a gold edge, and platinum ones a foil shine.</td>
<td width="50%" valign="top"><img src="images/acquire.webp" alt="The Acquire page with a search box and carousels of games."><br><b>Acquire.</b> What's popular, new and coming up, or search every game on IGDB.</td>
</tr>
<tr>
<td colspan="2"><picture><source media="(prefers-color-scheme: light)" srcset="images/ally-light.webp"><img src="images/ally-dark.webp" alt="An ally's page: two players on either side of a VS, each in front of the game they're playing, with their XP, finished games and hours compared below."></picture><br><b>Allies, side by side.</b> Find a friend by their <code>@handle</code>, or send them an invite link. Once they accept, you can compare your stats, achievements and games.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/steam.webp" alt="The last step of a Steam import: the player's games with their hours, and the finished ones ticked."><br><b>Import from Steam.</b> Sign in on Steam's own site, pick the games to add and tick the ones you've finished. Your hours come along, and your wishlist becomes targets.</td>
<td width="50%" valign="top"><img src="images/privacy.webp" alt="The settings for what allies see: a switch for each part of the page, with targets and hours played turned off."><br><b>You decide what allies see.</b> Switch off any part of your page, or hide a single game. A live preview shows what's left.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/record.webp" alt="The service record with charts of playtime, collection and weekly XP."><br><b>Service record.</b> Playtime, finish rate and 12 weeks of XP. Every chart has a table view.</td>
<td width="50%" valign="top"><img src="images/recap-email.webp" alt="A weekly recap email with XP, debriefs and the games finished."><br><b>Emails you choose.</b> Release alerts, reminders and recaps, each on its own schedule.</td>
</tr>
<tr>
<td colspan="2"><picture><source media="(prefers-reduced-motion: reduce)" srcset="images/looks-still.webp"><source media="(prefers-color-scheme: light)" srcset="images/looks-light.webp"><img src="images/looks-dark.webp" alt="Settings, while the look changes: the page turns violet and then orange, the cursor takes three shapes, and the menu in the header shows how each of its styles moves."></picture><br><b>Make it yours.</b> Pick an accent colour, a cursor and how the menu moves. Your account keeps them, so the app looks the same on every device you sign in on.</td>
</tr>
</table>

Also in the app:

- **Fair XP.** Editing the same game back and forth never pays twice.
- **56 achievements** in 9 categories, and 9 ranks from Recruit to Legend.
- **Games with no ending**, like Rocket League, pay ribbons for hours played instead of for finishing.
- **One card for each game,** even if you own it on two platforms. If both use the same save, link them, and a debrief on one counts for both.
- **A skull on games that have shut down,** and a plain "Cancelled" on ones that never came out.
- **Laurels for awards.** They count what a game has won, and its page lists the wins show by show.
- **Your record stays yours.** Until you accept someone as an ally, all they can see is your name and photo. Allies never see your notes, ratings or reminders. You can stop anyone new from finding you, or block a single player, who isn't told.
- **Guests first.** Start without an account. Create one later with an emailed code, Google, Discord or Twitch, and keep everything you logged.
- **Light and dark themes,** following your device or your own choice, with six accent colours in each.

<p align="center">
<img src="images/phone-hq.webp" width="23%" alt="HQ on a phone.">
<img src="images/phone-game.webp" width="23%" alt="A game's page on a phone.">
<img src="images/phone-ally.webp" width="23%" alt="An ally's page on a phone, in the light theme.">
<img src="images/phone-record.webp" width="23%" alt="The service record on a phone, in the light theme.">
</p>

## How it's built

| Layer     | Choice                                                                                   |
| --------- | ---------------------------------------------------------------------------------------- |
| Web       | React 19, TypeScript, Vite, TanStack Router and Query, Tailwind CSS 4, Motion            |
| API       | Hono on Cloudflare Workers, with Zod validation                                          |
| Database  | Neon Postgres with Drizzle ORM, and PGlite (Postgres in WebAssembly) locally             |
| Accounts  | Better Auth: guests, emailed codes, Google, Discord and Twitch                           |
| Emails    | A Durable Object's alarm, which wakes when the next email is due                         |
| Game data | IGDB, and Steam for importing a library                                                  |
| Tooling   | pnpm workspaces, Turborepo, ESLint, Prettier, Vitest, GitHub Actions                     |

```mermaid
flowchart TB
  core[["packages/core: rules engine"]]
  browser["Browser: React app"]
  subgraph cloudflare["Cloudflare Worker"]
    assets["Static files"]
    api["Hono API"]
    alarm["Email alarm"]
  end
  igdb["IGDB API"]
  steam["Steam API"]
  neon[("Neon Postgres")]
  gmail["Gmail"]

  core -. "previews rewards" .-> browser
  core -. "decides rewards" .-> api
  browser -- "pages" --> assets
  browser -- "/api/*" --> api
  api -- "next email due" --> alarm
  api --> igdb
  api --> steam
  api --> neon
  api -- "sign-in codes" --> gmail
  alarm --> neon
  alarm -- "alerts, recaps" --> gmail
```

- **One Worker serves the web app and the API.** They share an address, so there's no CORS, and session cookies just work.
- **The rules engine runs on both sides.** The API decides what a debrief pays. The web app runs the same code to preview it.
- **The API runs beside the database.** Pages come from the Cloudflare location nearest each player. API requests run next to Postgres, so a player far away waits for one long trip per request, not one per query.

### Project structure

```text
mission-complete/
├─ apps/
│  ├─ api/                  Hono API on Cloudflare Workers
│  │  ├─ src/
│  │  │  ├─ worker.ts       Entry point on Cloudflare
│  │  │  ├─ dev-server.ts   The same API on Node, for local development
│  │  │  ├─ app.ts          Routes, limits, headers and errors
│  │  │  ├─ auth.ts         Guests, emailed codes and sign-in providers
│  │  │  ├─ steam.ts        Signing in on Steam, and reading a library there
│  │  │  ├─ routes/         Missions, catalog, allies, privacy, imports, account, emails, photos
│  │  │  ├─ services/       Missions, rewards, stats, allies, privacy, imports, profiles, devices
│  │  │  ├─ catalog/        IGDB client and its rules, and an offline sample
│  │  │  ├─ notifications/  Which emails are due, what they say, and sending them
│  │  │  ├─ email/          Email layout and the mail service
│  │  │  └─ db/             Database schema and connections
│  │  ├─ drizzle/           Migrations
│  │  └─ test/              API tests, on real Postgres
│  └─ web/                  React app
│     ├─ src/
│     │  ├─ pages/          HQ, Hangar, a game's page, Acquire, Allies, Record and more
│     │  ├─ components/     Cards, sheets, charts, settings, and parts for games and allies
│     │  ├─ rewards/        The reward screen, toasts and confetti
│     │  └─ lib/            API client, queries, looks, cursors, sounds, dates, logo checks
│     ├─ public/            Security headers, manifest, theme script
│     └─ test/
├─ packages/
│  └─ core/                 Rules engine and API contracts, shared by both apps
├─ docs/                    Game design and the decision log
└─ .github/                 Checks and deploys
```

<details>
<summary>Every file (380, as of 26 December 2026)</summary>

```text
├─ .github/
│  ├─ workflows/
│  │  └─ ci.yml
│  └─ dependabot.yml
├─ apps/
│  ├─ api/
│  │  ├─ drizzle/
│  │  │  ├─ meta/ (16 generated files)
│  │  │  ├─ 0000_init.sql
│  │  │  ├─ 0001_endless_and_releases.sql
│  │  │  ├─ 0002_accounts.sql
│  │  │  ├─ 0003_shut_down_games.sql
│  │  │  ├─ 0004_handles.sql
│  │  │  ├─ 0005_settings.sql
│  │  │  ├─ 0006_awards.sql
│  │  │  ├─ 0007_email_notifications.sql
│  │  │  ├─ 0008_debrief_hours.sql
│  │  │  ├─ 0009_allies.sql
│  │  │  ├─ 0010_declined_at.sql
│  │  │  ├─ 0011_ally_privacy.sql
│  │  │  ├─ 0012_finite_games.sql
│  │  │  ├─ 0013_linked_copies.sql
│  │  │  └─ 0014_looks.sql
│  │  ├─ src/
│  │  │  ├─ catalog/
│  │  │  │  ├─ igdb-common.ts
│  │  │  │  ├─ igdb-intel.ts
│  │  │  │  ├─ igdb-media.ts
│  │  │  │  ├─ igdb.ts
│  │  │  │  ├─ provider.ts
│  │  │  │  └─ sample.ts
│  │  │  ├─ db/
│  │  │  │  ├─ index.ts
│  │  │  │  ├─ json.ts
│  │  │  │  ├─ local.ts
│  │  │  │  └─ schema.ts
│  │  │  ├─ email/
│  │  │  │  ├─ console.ts
│  │  │  │  ├─ gmail.ts
│  │  │  │  ├─ layout.ts
│  │  │  │  ├─ mailer.ts
│  │  │  │  ├─ subject.ts
│  │  │  │  └─ templates.ts
│  │  │  ├─ notifications/
│  │  │  │  ├─ clock.ts
│  │  │  │  ├─ content.ts
│  │  │  │  ├─ context.ts
│  │  │  │  ├─ due.ts
│  │  │  │  ├─ links.ts
│  │  │  │  ├─ send.ts
│  │  │  │  ├─ settings.ts
│  │  │  │  ├─ upkeep.ts
│  │  │  │  └─ wording.ts
│  │  │  ├─ routes/
│  │  │  │  ├─ allies.ts
│  │  │  │  ├─ avatars.ts
│  │  │  │  ├─ catalog.ts
│  │  │  │  ├─ email.ts
│  │  │  │  ├─ me.ts
│  │  │  │  ├─ privacy.ts
│  │  │  │  └─ steam.ts
│  │  │  ├─ services/
│  │  │  │  ├─ alliances.ts
│  │  │  │  ├─ ally-records.ts
│  │  │  │  ├─ avatars.ts
│  │  │  │  ├─ blocks.ts
│  │  │  │  ├─ devices.ts
│  │  │  │  ├─ games.ts
│  │  │  │  ├─ linked-copies.ts
│  │  │  │  ├─ missions.ts
│  │  │  │  ├─ players.ts
│  │  │  │  ├─ privacy.ts
│  │  │  │  ├─ profile.ts
│  │  │  │  ├─ rewards.ts
│  │  │  │  ├─ stats.ts
│  │  │  │  └─ steam-import.ts
│  │  │  ├─ allowance.ts
│  │  │  ├─ app.ts
│  │  │  ├─ auth.ts
│  │  │  ├─ cloudflare.d.ts
│  │  │  ├─ context.ts
│  │  │  ├─ dev-server.ts
│  │  │  ├─ errors.ts
│  │  │  ├─ handles.ts
│  │  │  ├─ hash.ts
│  │  │  ├─ sessions.ts
│  │  │  ├─ signed-in.ts
│  │  │  ├─ signer.ts
│  │  │  ├─ steam.ts
│  │  │  ├─ validation.ts
│  │  │  └─ worker.ts
│  │  ├─ test/
│  │  │  ├─ allies.test.ts
│  │  │  ├─ api.test.ts
│  │  │  ├─ auth.test.ts
│  │  │  ├─ discord.ts
│  │  │  ├─ email-sign-in.test.ts
│  │  │  ├─ emails.test.ts
│  │  │  ├─ helpers.ts
│  │  │  ├─ igdb-media.test.ts
│  │  │  ├─ igdb.test.ts
│  │  │  ├─ linked-copies.test.ts
│  │  │  ├─ notifications.test.ts
│  │  │  ├─ players.ts
│  │  │  ├─ privacy.test.ts
│  │  │  ├─ settings.test.ts
│  │  │  └─ steam.test.ts
│  │  ├─ .dev.vars.example
│  │  ├─ .env.example
│  │  ├─ drizzle.config.ts
│  │  ├─ package.json
│  │  ├─ tsconfig.json
│  │  ├─ vitest.config.ts
│  │  └─ wrangler.jsonc
│  └─ web/
│     ├─ public/
│     │  ├─ _headers
│     │  ├─ favicon.svg
│     │  ├─ manifest.webmanifest
│     │  └─ theme.js
│     ├─ src/
│     │  ├─ components/
│     │  │  ├─ allies/
│     │  │  │  ├─ AllyAchievements.tsx
│     │  │  │  ├─ AllyActions.tsx
│     │  │  │  ├─ AllyCard.tsx
│     │  │  │  ├─ AllyGames.tsx
│     │  │  │  ├─ AllyMenu.tsx
│     │  │  │  ├─ AllyTabs.tsx
│     │  │  │  ├─ FindPlayer.tsx
│     │  │  │  ├─ GameArt.tsx
│     │  │  │  ├─ HandleInput.tsx
│     │  │  │  ├─ Heading.tsx
│     │  │  │  ├─ Invite.tsx
│     │  │  │  ├─ SideBySide.tsx
│     │  │  │  ├─ SignInForAllies.tsx
│     │  │  │  ├─ Versus.tsx
│     │  │  │  └─ Who.tsx
│     │  │  ├─ game/
│     │  │  │  ├─ ArtView.tsx
│     │  │  │  ├─ Awards.tsx
│     │  │  │  ├─ Details.tsx
│     │  │  │  ├─ GameHero.tsx
│     │  │  │  ├─ GameTabs.tsx
│     │  │  │  ├─ HoursLine.tsx
│     │  │  │  ├─ LinkSheet.tsx
│     │  │  │  ├─ Media.tsx
│     │  │  │  ├─ MediaViewer.tsx
│     │  │  │  ├─ MissionLog.tsx
│     │  │  │  ├─ MissionPanel.tsx
│     │  │  │  ├─ Overview.tsx
│     │  │  │  ├─ ProgressTrail.tsx
│     │  │  │  └─ Section.tsx
│     │  │  ├─ settings/
│     │  │  │  ├─ AllySettings.tsx
│     │  │  │  ├─ AppearanceSettings.tsx
│     │  │  │  ├─ DeviceSettings.tsx
│     │  │  │  ├─ EmailSettings.tsx
│     │  │  │  ├─ NotificationSettings.tsx
│     │  │  │  ├─ PhotoSheet.tsx
│     │  │  │  ├─ ProfileSettings.tsx
│     │  │  │  ├─ SettingRow.tsx
│     │  │  │  └─ SignInMethods.tsx
│     │  │  ├─ steam/
│     │  │  │  ├─ Choose.tsx
│     │  │  │  ├─ Connect.tsx
│     │  │  │  ├─ Done.tsx
│     │  │  │  ├─ HoursHidden.tsx
│     │  │  │  ├─ ImportLink.tsx
│     │  │  │  ├─ KeptPrivate.tsx
│     │  │  │  ├─ layout.tsx
│     │  │  │  ├─ MakePublic.tsx
│     │  │  │  ├─ Others.tsx
│     │  │  │  ├─ PickGroups.tsx
│     │  │  │  ├─ Standing.tsx
│     │  │  │  └─ Working.tsx
│     │  │  ├─ AccountMenu.tsx
│     │  │  ├─ AcquireFlow.tsx
│     │  │  ├─ AcquireSheet.tsx
│     │  │  ├─ AppShell.tsx
│     │  │  ├─ Avatar.tsx
│     │  │  ├─ badges.tsx
│     │  │  ├─ Carousel.tsx
│     │  │  ├─ CatalogCard.tsx
│     │  │  ├─ charts.tsx
│     │  │  ├─ Collapsible.tsx
│     │  │  ├─ Cursor.tsx
│     │  │  ├─ DebriefSheet.tsx
│     │  │  ├─ DeleteZone.tsx
│     │  │  ├─ EditMissionSheet.tsx
│     │  │  ├─ EmailCode.tsx
│     │  │  ├─ EmailSignIn.tsx
│     │  │  ├─ fields.tsx
│     │  │  ├─ GameCover.tsx
│     │  │  ├─ GameLink.tsx
│     │  │  ├─ HoloCard.tsx
│     │  │  ├─ icons.tsx
│     │  │  ├─ insignia.tsx
│     │  │  ├─ IntelDrop.tsx
│     │  │  ├─ MainMenu.tsx
│     │  │  ├─ Medal.tsx
│     │  │  ├─ MenuText.tsx
│     │  │  ├─ MissionCard.tsx
│     │  │  ├─ MissionSheet.tsx
│     │  │  ├─ NameFields.tsx
│     │  │  ├─ NextAchievements.tsx
│     │  │  ├─ Notices.tsx
│     │  │  ├─ RecordDashboard.tsx
│     │  │  ├─ ReminderField.tsx
│     │  │  ├─ Sheet.tsx
│     │  │  ├─ ShowAll.tsx
│     │  │  ├─ ShutDownNote.tsx
│     │  │  ├─ SignIn.tsx
│     │  │  ├─ SignInAgain.tsx
│     │  │  ├─ ui.tsx
│     │  │  └─ XpBar.tsx
│     │  ├─ lib/
│     │  │  ├─ allies.ts
│     │  │  ├─ api.ts
│     │  │  ├─ art.ts
│     │  │  ├─ auth.ts
│     │  │  ├─ batch.ts
│     │  │  ├─ celebrate.ts
│     │  │  ├─ clipboard.ts
│     │  │  ├─ copies.ts
│     │  │  ├─ cursors.ts
│     │  │  ├─ discover.ts
│     │  │  ├─ follow-mouse.ts
│     │  │  ├─ format.ts
│     │  │  ├─ game-facts.ts
│     │  │  ├─ hours.ts
│     │  │  ├─ intel-drop.ts
│     │  │  ├─ labels.ts
│     │  │  ├─ logo.ts
│     │  │  ├─ looks.ts
│     │  │  ├─ media.ts
│     │  │  ├─ mission-facts.ts
│     │  │  ├─ motion.ts
│     │  │  ├─ next-step.ts
│     │  │  ├─ page-title.ts
│     │  │  ├─ photo.ts
│     │  │  ├─ progress-line.ts
│     │  │  ├─ progress.ts
│     │  │  ├─ queries.ts
│     │  │  ├─ reminders.ts
│     │  │  ├─ rewards.ts
│     │  │  ├─ schedule.ts
│     │  │  ├─ scramble.ts
│     │  │  ├─ sound.ts
│     │  │  ├─ steam.ts
│     │  │  ├─ stored-choice.ts
│     │  │  ├─ suggest.ts
│     │  │  ├─ summaries.ts
│     │  │  ├─ time-zones.ts
│     │  │  ├─ turnstile.ts
│     │  │  ├─ use-address-text.ts
│     │  │  ├─ use-debounced-value.ts
│     │  │  ├─ use-media.ts
│     │  │  ├─ use-modal.ts
│     │  │  ├─ use-tab-column.ts
│     │  │  └─ use-width.ts
│     │  ├─ pages/
│     │  │  ├─ AcquirePage.tsx
│     │  │  ├─ AlliesPage.tsx
│     │  │  ├─ AllyPage.tsx
│     │  │  ├─ ErrorPage.tsx
│     │  │  ├─ GamePage.tsx
│     │  │  ├─ HangarPage.tsx
│     │  │  ├─ HqPage.tsx
│     │  │  ├─ NotFoundPage.tsx
│     │  │  ├─ PreviewPage.tsx
│     │  │  ├─ PrivacyPage.tsx
│     │  │  ├─ RecordPage.tsx
│     │  │  ├─ SettingsPage.tsx
│     │  │  ├─ ShelfPage.tsx
│     │  │  ├─ SteamImportPage.tsx
│     │  │  └─ UnsubscribePage.tsx
│     │  ├─ rewards/
│     │  │  ├─ Confetti.tsx
│     │  │  ├─ RewardOverlay.tsx
│     │  │  ├─ RewardsProvider.tsx
│     │  │  └─ RewardToast.tsx
│     │  ├─ main.tsx
│     │  ├─ router.tsx
│     │  ├─ styles.css
│     │  └─ vite-env.d.ts
│     ├─ test/
│     │  ├─ addresses.test.ts
│     │  ├─ allies.test.ts
│     │  ├─ api.test.ts
│     │  ├─ art.test.ts
│     │  ├─ auth.test.ts
│     │  ├─ batch.test.ts
│     │  ├─ celebrate.test.ts
│     │  ├─ copies.test.ts
│     │  ├─ cursors.test.ts
│     │  ├─ discover.test.ts
│     │  ├─ follow-mouse.test.ts
│     │  ├─ format.test.ts
│     │  ├─ game-facts.test.ts
│     │  ├─ hours.test.ts
│     │  ├─ intel-drop.test.ts
│     │  ├─ labels.test.ts
│     │  ├─ logo.test.ts
│     │  ├─ looks.test.ts
│     │  ├─ media.test.ts
│     │  ├─ mission-facts.test.ts
│     │  ├─ missions.ts
│     │  ├─ next-step.test.ts
│     │  ├─ photo.test.ts
│     │  ├─ progress-line.test.ts
│     │  ├─ progress.test.ts
│     │  ├─ reminders.test.ts
│     │  ├─ rewards.test.ts
│     │  ├─ schedule.test.ts
│     │  ├─ scramble.test.ts
│     │  ├─ steam.test.ts
│     │  ├─ suggest.test.ts
│     │  ├─ summaries.test.ts
│     │  ├─ theme.test.ts
│     │  ├─ time-zones.test.ts
│     │  └─ turnstile.test.ts
│     ├─ index.html
│     ├─ package.json
│     ├─ tsconfig.json
│     ├─ vite.config.ts
│     └─ vitest.config.ts
├─ docs/
│  ├─ decisions.md
│  └─ game-design.md
├─ packages/
│  └─ core/
│     ├─ src/
│     │  ├─ accounts.ts
│     │  ├─ achievements.ts
│     │  ├─ ally-page.ts
│     │  ├─ collection.ts
│     │  ├─ contracts.ts
│     │  ├─ copies.ts
│     │  ├─ dates.ts
│     │  ├─ emails.ts
│     │  ├─ game-path.ts
│     │  ├─ games.ts
│     │  ├─ genres.ts
│     │  ├─ index.ts
│     │  ├─ intel.ts
│     │  ├─ levels.ts
│     │  ├─ links.ts
│     │  ├─ looks.ts
│     │  ├─ missions.ts
│     │  ├─ platforms.ts
│     │  ├─ player-colours.ts
│     │  ├─ playtime.ts
│     │  ├─ projection.ts
│     │  ├─ schemas.ts
│     │  ├─ steam.ts
│     │  ├─ text.ts
│     │  └─ xp.ts
│     ├─ test/
│     │  ├─ accounts.test.ts
│     │  ├─ achievements.test.ts
│     │  ├─ ally-missions.ts
│     │  ├─ ally-page.test.ts
│     │  ├─ collection.test.ts
│     │  ├─ copies.test.ts
│     │  ├─ dates.test.ts
│     │  ├─ emails.test.ts
│     │  ├─ game-path.test.ts
│     │  ├─ games.test.ts
│     │  ├─ genres.test.ts
│     │  ├─ intel.test.ts
│     │  ├─ levels.test.ts
│     │  ├─ missions.test.ts
│     │  ├─ platforms.test.ts
│     │  ├─ player-colours.test.ts
│     │  ├─ playtime.test.ts
│     │  ├─ schemas.test.ts
│     │  ├─ steam.test.ts
│     │  └─ xp.test.ts
│     ├─ package.json
│     └─ tsconfig.json
├─ .editorconfig
├─ .gitattributes
├─ .gitignore
├─ .nvmrc
├─ .prettierignore
├─ .prettierrc.json
├─ eslint.config.js
├─ LICENSE
├─ package.json
├─ pnpm-lock.yaml
├─ pnpm-workspace.yaml
├─ README.md
├─ tsconfig.base.json
└─ turbo.json
```

</details>

## Decisions worth a look

**XP is a ledger, not a counter.** Every award is its own row, and a player's total can always be added up again from them. Each change locks the player's row first, so a double tap or two open tabs can't be paid twice. Removing a game takes back the XP it paid.

**Codes instead of passwords.** Hashing a password safely is slow on purpose. It took about 75 ms of CPU here, and Cloudflare's free plan stops a request at 10 ms. So people sign up and sign in with a 6-digit code sent by email. The code also proves the address is real, and there's no password to leak, forget or reset.

**A Steam library, 10 ms at a time.** That limit applies to an import too, and a library can have thousands of games. So the API passes Steam's list on without reading it. The browser works out which games are new, looks them up 100 at a time and sends the chosen ones 50 at a time. Sending a part twice changes nothing, so an import that was cut off can carry on. Showing a big library had the same problem: listing 1,013 games took 21 ms, until Postgres started writing the JSON itself. Now it takes about 6. Of the 1,000 apps that most people own on Steam, 990 were found in December 2026, and most of the others are tools.

**Emails on time, with nothing polling.** Checking for due emails every few minutes would keep the database awake all day. Instead, one Durable Object holds a single alarm, set for the next email anyone is due. It sends that one, sets itself for the next, and the database sleeps in between.

**Working out which online games are dead.** The skull is for games nobody can play any more. IGDB marks a game offline even when only its multiplayer has closed, so the app works out whether the game needs its servers at all. Of the 2,066 games IGDB had marked offline in December 2026, 1,229 get the skull, and none of the most-rated campaign games do.

**Art that suits any game.** A game's page opens on its art, and IGDB's is a mixed bag. It files logos and infographics as artwork too, and for 56 of the 500 most rated games the first picture was one of those. So the API goes by each picture's type and size instead. Logos have to be looked at, because some are dark lettering that vanishes on dark art. The browser draws each one small and uses the first that can be read, or the game's name if none can. Of 313 games with a logo, 293 kept one.

**Trailers that wait to be asked.** Putting YouTube's player on a page loads its scripts for everyone who opens it, whether or not they press play. Here, a trailer is one of the game's own pictures with a play button on it, and the player is added when that's pressed. YouTube never hears about people who don't watch.

**A cursor that keeps up.** A custom cursor on the web is often an element that a script moves, and it falls behind whenever the page is busy. Here the pointer is an image, and the browser moves it like its own. A script only moves the brackets that close around what you point at, or the ring that follows. That takes about 0.1 ms a frame. On a device set to show less motion, the brackets appear in place instead.

**Allies only see what's on the list.** A player's data has things in it that aren't for anyone else, like notes, reminders and an email address. So everything an ally gets comes from one file, which names each field it sends. Anything new stays private until it's added there. What a player hides is left out in the same file, so it never leaves the server. A hidden game isn't in the number of games or hours they see either. Photos are covered too. The address of a Discord or Twitch photo can say who its owner is there, so the app fetches the photo itself and passes on only the picture.

**Photos shrink before they're sent.** Resizing a phone photo on the server would also blow the 10 ms limit. The browser crops it, shrinks it to 256 pixels and sends only that. The original stays on the device, along with anything saved in it, such as where it was taken.

**The crash that reloading couldn't fix.** Browsers keep game data for up to an hour, which makes pages quick. When the shape of that data changed during development, new code read an old copy and crashed, and every reload read the same copy again. Now each build of the app asks for data under its own address, so it never gets an older build's answers.

**Real Postgres, with nothing to set up.** Production runs on Neon. Local development and the tests run PGlite, which is Postgres compiled to WebAssembly, with the same migrations. So the API tests run against the real thing instead of a mock, and `pnpm install && pnpm dev` starts the whole app.

## Quality

- **1,115 automated tests** cover the rules engine, the API on real Postgres, and the web app's logic.
- **Checks run on every pull request:** linting, formatting, type checks, all the tests and a full build.
- **Merging to main deploys it.** GitHub Actions runs the checks again, applies any new migrations, then puts the new version live. A failed check stops the deploy.
- **Accessibility is tested too.** The tests work out the contrast of text and shapes in every accent colour, in both themes, and fail below WCAG AA. The app also respects reduced-motion settings.
- **Security is built in.** A Content-Security-Policy that blocks inline scripts, hashed sign-in codes, encrypted provider tokens, and a list of signed-in browsers that players can sign out.

## What's next

An Android app, built with Expo on the same rules engine.

## About the code

The source code is private. If you're hiring and would like to see it, [message me on LinkedIn](https://www.linkedin.com/in/jaydeepmithani) and I'll walk you through it. My other work is on [my portfolio](https://jaydeepmithani.vercel.app).

Found a bug, or have a question about the app or your data? [Open an issue](https://github.com/jaydeep-mithani/mission-complete/issues).

© 2026 Jaydeep Mithani. All rights reserved. The text and pictures here are for reading about the project, not for reuse. See [LICENSE](LICENSE).

Game data, covers and art come from [IGDB](https://www.igdb.com), and belong to their owners. The players in the screenshots are made up.
