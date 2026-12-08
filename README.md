# Expedition Board

A drop-in scheduling board for the Kresthalis West Marches network, built the West Marches way:
**players propose, GMs schedule.**

- A **player** marks the weekly windows they can play — plus overrides on specific dates —
  keeps a roster of characters, proposes an expedition (title, destination, notes — their
  character goes on it first) and joins other people's proposals or GM-posted expeditions by
  dragging a character onto a seat.
- A **GM** (flagged on the allowlist, never self-declared) marks the windows they can run, posts
  dated expeditions, schedules a proposal into the window where everyone joined is free (the
  dialog is pre-filled with that date, seat count and level band), locks rosters, cancels, and
  can take anyone off a roster.

A shared dispatch feed records every proposal, posting, scheduling, seating and withdrawal. The
overlap grid runs over real dates a week at a time, dims everything no GM can run, and a
**party picker** narrows it to a chosen set of characters — ringed cells are dates where all of
their players are free, with one click to request an expedition there or (for a GM) post one.

## Layout rule: *Who's free when* stays on screen

On the three-column layout (windows 1360px and wider), **the whole *Who's free when* panel must
be visible when the board loads, without scrolling** — from its heading down to the last row of
*Best dates*. It is the GM's planning tool, and the right-hand rail is the only place it lives.

**Nothing goes above it in the rail.** A new rail panel goes below it. Anything that has to be
seen first belongs somewhere else — the board column, or the strip under the masthead — not on
top of the grid. There is no height to spare: the masthead, the notice strip and the panel
itself take nearly all of a 900px-tall window.

**The check**, before shipping any change to the rail, the masthead or the notice strip: open the
**live** board at **1600 × 900** (Chrome DevTools → device toolbar → Responsive), signed in, and
confirm the last *Best dates* row is on screen without scrolling. Don't check with `?demo` — its
sample Broadsheet issue has no cover image, so it understates the height of a real one.

This has broken twice, both times by a panel added above the grid by a session that had not seen
the requirement: Dispatches in September 2026 (977px tall; it pushed the grid 245px below the
fold at 1600 × 900), and the Broadsheet in October 2026.

Narrower windows are exempt: between 820 and 1359px the rail sits below the board in two
columns, and on a phone everything stacks.

## Announcements

A GM-written notice strip sits directly under the masthead — one line on a desktop, wrapping on
a phone — and is absent entirely when there is nothing to say. Post one from **Post an
announcement** in the GM panel, or **Manage** on the strip itself.

With more than one notice it holds each for six seconds and steps to the next; hovering or
focusing it pauses, and the dots jump straight to one. Under `prefers-reduced-motion` it does not
move at all — it lists every notice instead.

Announcements carry an optional **show until** date and default to two weeks, because a stale
notice at the top of the page is worse than no notice. Players cannot dismiss them: if it is
worth the top of the board, it stays until it expires or the GM takes it down. They live in
`announcements/{id}` — readable by the network, writable only by a GM.

This is deliberately not the dispatch feed. Dispatches is an automatic log of what happened;
announcements are what a person wants said.

A notice may carry one **in-page link** (`link: '#paper'`, with a `linkLabel`). Only anchors on this
board are rendered; a notice can never link off-site.

## Proposals have a party size

A proposal carries a **party size** (1–8, counting the proposer; 1 is a solo expedition), set when it is proposed. The board
draws that many slots on it — open ones as **+** for everyone, the proposer included — and refuses
a join once it is full; "Open seats" and the stats still count scheduled expeditions only. The
proposer's **Edit** reopens the form to change the title, destination, notes and size, never below
the number already joined, and logs an *edited* line. Scheduling starts from the proposal's size.
Proposals made before sizes existed stay open-ended until their proposer sets one.

## Requests become expeditions

A player's **Request an expedition** (from the party picker) is a line in Dispatches, not an entry on
the board. A GM sees **Post this** on each request: it opens *Post an expedition* already filled
with the request's date and window, a seat count and the party's level band, and a note quoting the
request. The posted expedition records `fromRequest`, and the request line then reads **Posted**
with its title — dispatches are append-only, so the answer lives on the expedition, not the line.
A request whose date has passed opens on tomorrow instead, and the note says to pick another date.

## The Broadsheet

*The Quill, Claw & Kaboodle*, the campaign's in-world paper, sits in the right-hand rail directly
under **Who's free when** — not above it; see the layout rule. A new issue still gets the top of the
page, through the seven-day notice that posting it puts in the strip under the masthead. On a phone
the paper moves up under **Signed in**, because the rail would otherwise fall to the bottom of the
page. It shows the newest issue — page-one cover, masthead,
in-world date, up to three headlines and **Read the issue** — with back issues behind a fold.
Players see nothing until an issue exists; a GM sees the panel empty, with **Post an issue**.

**The PDFs live on the Forge**, as PDF journal pages in Foundry. The board stores only links, in
`issues/{id}` — `{no, date, heads[], pdf, cover}` — readable by the network, writable only by a GM.
Post an issue **when it is revealed in Foundry**, so the two never disagree. Posting also writes a
*Broadsheet* line to Dispatches and, by default, a seven-day banner notice linking to the panel.

The form refuses a link containing `.proof.` (the GM proof carries the GM's notes), an issue number
already on the board, and anything that is not an `https://` link. Taking an issue down removes it
from the board only; the file stays on the Forge, and the feed line stays in the feed.

⚠️ **Deploy the rules before the site.** The issues listener is soft — refused, it leaves the panel
empty rather than failing the board — but only the new rules let a GM post.

## Players: adding and deactivating (GM)

**Players**, in the GM panel, opens the allowlist as a list: every account that may sign in, with
the name they chose (and yours for them, when it differs — that's what tells two Chrises apart),
their characters, and when they were last seen. It is a dialog, not a rail panel, so it costs the
layout nothing.

- **Add player** takes a Google address and a name. The board does not e-mail anyone; send them the
  link. Addresses are stored lower-case, because the rules compare them exactly.
- **Deactivate** locks someone out and drops them from every count on the board — the grid, the
  party picker, Best dates. Their profile is kept, so **Reactivate** brings everything back as it
  was. Their names on past rosters are history and never change. A seat they still hold on an
  upcoming expedition or proposal is released or kept according to `seatsToRelease()` in `app.js`.
- A GM cannot deactivate another GM or themselves, and nothing on the board can grant GM status —
  that stays a console job.

**How it is enforced.** The rules' `allowed()`, which every collection already checks, refuses an
allowlist entry marked `inactive`, so a deactivated player is locked out of everything at once and
told so when they sign in. Players cannot read the allowlist, so the board also keeps the
deactivated uids in `config/board.inactiveUids`; both are written in one batch, so they never
disagree.

**Matching an entry to a profile.** Profiles never carry e-mail addresses, because every member
can read every profile. Instead each allowlist entry records its owner's uid the first time they
sign in. An entry with no uid yet shows as *hasn't signed in yet*.

## Availability

Availability resolves in three layers, most specific first:

1. **Date overrides** — set by hand on the *Specific dates* tab; always win. Marked with a dot.
2. **Google Calendar busy times** — only if the GM has synced (see below); blocks, never opens.
   Marked with a hatch.
3. **The usual week** — the *Usual week* tab, the baseline.

Clicking a date cell flips that date's answer. If the new answer is what the layers below
already say, the override is dropped rather than stored, so overrides never pile up. Overrides
for past dates are pruned on every write.

### Expeditions in your calendar

**GM.** Tick **Add expeditions I schedule to my calendar** in the Calendar panel. Posting or
scheduling an expedition then creates an event in your primary calendar; **Edit** moves it;
**Cancel** deletes it. The event id is kept on the session document, so the board can find its
own event later. Ticking the box asks for a wider scope (`calendar.events` alongside
`calendar.readonly`) rather than springing a consent popup on you mid-schedule.

The board is the roster of record, so a calendar failure never undoes a scheduling — the
expedition is posted either way and a toast says the calendar write did not land.

**Players** get a **+ Calendar** link on expeditions they are seated on, which opens a
pre-filled Google Calendar event page. No auth, no scopes, no setup — which is the point, since
only the GM is an OAuth test user on the Cloud project.

**The loop this would otherwise create:** the board writes "The Salt Stair, Thursday 18:00–22:00"
into your calendar; the next sync reads it back through `freeBusy` and blocks the Thursday
evening you are running it in. `freeBusy` returns no event ids, so the sync cannot recognise its
own event — but it does not need to. **A window you are running a scheduled expedition in is
never blocked by a sync**, whatever put the busy time there.

### Google Calendar sync (GM)

The *Specific dates* tab shows a **Sync from Google Calendar** button for GM accounts. It reads
the primary calendar's `freeBusy` — busy intervals only, never event titles, which matters
because every allowlisted account can read every player document — and blocks any window the
usual week opens but the calendar shows as taken. Any overlap counts, however short.

It is a button, not background sync: Firebase hands back a short-lived access token and does not
refresh it, so you re-consent roughly once an hour. Results live in `gcalBusy`, separate from
hand-set overrides, so **Sync again** replaces them wholesale and never clobbers a date you set
deliberately; **Clear** drops them all.

One-time setup in the Google Cloud project behind Firebase:

1. **APIs & Services → Library** → enable **Google Calendar API**.
2. **Google Auth Platform → Audience** (this was "APIs & Services → OAuth consent screen" before
   Google reorganised it). Check **Publishing status**: it must say **Testing** — if it says *In
   production*, click **Back to testing**, because an unverified app in production is blocked
   outright when it asks for a sensitive scope instead of showing a warning you can click past.
   Then under **Test users** → **+ ADD USERS**, add the GM's Google account.

Nothing needs adding under *Data Access*; scopes do not have to be registered while the app is
in Testing.

Calendar is a sensitive scope, so the first sync shows a "Google hasn't verified this app"
screen — click **Advanced → Go to … (unsafe)**. The permissions screen that follows has a
**checkbox** for calendar access that has to be ticked; without it Google returns a token
without the scope and the board says so. Only accounts added as test users can grant it;
players never see any of this, since the button is GM-only.

Plain HTML, CSS and JavaScript — no build step. Hosted on GitHub Pages; live data via Firebase
(Spark / free tier). Until Firebase is configured the page runs as a local demo on sample data.

## Run it locally

Open `index.html` directly — it runs the local demo. To exercise the Firebase path you need a
real origin; any static server works:

```bash
npx --yes serve kresthalis-scheduler
```

## Where it lives

- Repository: <https://github.com/Enzo-83/expedition-board>
- Site: <https://enzo-83.github.io/expedition-board/> — served from the `main` branch root
  (Settings → Pages → Deploy from a branch → `main` / `/ (root)`).

Push to `main` and Pages rebuilds in about a minute (browsers may cache the old files for up to
ten more; Ctrl+Shift+R forces a refresh). `.nojekyll` is included so Pages serves the files as-is.

Add `?demo` to the URL — <https://enzo-83.github.io/expedition-board/?demo> — to open the board
on sample data in the local mode, with no sign-in and nothing shared: handy for showing a new
player the flow without touching real seats. `?demo=gm` does the same from the GM's side.

## Going live with Firebase

Everything below stays inside the free Spark plan. Its quotas (50k document reads, 20k writes a
day) are per Firebase project and unrelated to your Google One / Drive storage; a network of a
couple of dozen players will not get near them.

1. **Create a project** at <https://console.firebase.google.com> (Analytics can be off).
2. **Add a web app** (Project settings → General → Your apps → `</>`). Copy the `firebaseConfig`
   object it shows into `js/firebase-config.js`, replacing the `null`. These values are not
   secrets; the rules are what protect the data.
3. **Authentication** → Get started → Sign-in method → enable **Google**.
   Then Authentication → Settings → **Authorized domains** → add `<you>.github.io`.
4. **Firestore Database** → Create database → *production mode* → pick a region near your players.
5. Firestore → **Rules** → replace the contents with `firestore.rules` from this folder → Publish.
6. Firestore → **Data** → Start collection `allowlist`. Add **yourself**: a document whose
   **Document ID is your Google e-mail address**, with `name` and a boolean **`gm: true`** — that
   flag is what unlocks the GM view and the GM-only writes in the rules, and it can only be set
   here. Everyone else you can add from the board afterwards (**Players**, in the GM panel).
7. Push `js/firebase-config.js` and reload the site. The masthead shows **Live** once you are
   signed in; a first sign-in opens the profile dialog to name yourself and add characters.

A player who signs in without being on the allowlist sees a clear message naming the account,
so you know exactly which e-mail to add.

### What the free tier does not give you

Cloud Functions need the Blaze (pay-as-you-go) plan, so there is no server-side code here. That
rules out push notifications to a closed tab and Discord webhooks fired from the board itself.
What you do get:

- **Dispatches** — the shared feed on the page, with unread counts per player.
- **"For you" flags** — a dispatch is highlighted when it concerns you: a seat opening on an
  expedition you *Watch*, or a seat/expedition appearing in a window you are free for.
- **Browser alerts** — opt in per browser; fires a system notification for the same events
  while the tab is open (Firestore pushes changes live, no polling).

If you later want Discord pings, the cheapest route is a tiny relay that watches the
`dispatches` collection — a Blaze project with a $0 budget alert, or the GM-side relay you
already run for Foundry — posting each new dispatch to a webhook.

## How it is put together

| File | Role |
|---|---|
| `index.html` | Layout, dialogs, script order |
| `css/styles.css` | Editorial theme: parchment / charcoal / crimson, serif headings, system sans for data |
| `js/data.js` | Days, windows, shared rules (`KS.rules.freeOn`, `KS.rules.eligibility`), sample data |
| `js/local-adapter.js` | `localStorage` adapter — single player, sample data |
| `js/firebase-adapter.js` | Firestore adapter (ES module, loads the SDK from Google's CDN) — boots the app |
| `js/firebase-config.js` | Your Firebase config, or `null` for the local demo |
| `js/app.js` | Rendering, drag-and-drop, tap-to-place, dialogs, alerts |
| `js/gcal.js` | Google Calendar sync (GM only) |
| `firestore.rules` | Security rules with the e-mail allowlist |

The UI only ever talks to an **adapter** with a small contract (documented at the top of
`local-adapter.js`); both adapters implement it. Seat changes in Firestore run as transactions
so two players racing for the last seat cannot both get it.

### Data model (Firestore)

- `players/{uid}` — `name, handle, discord, role, characters[{id,name,class,level}], availability["mon-eve", …], exceptions{"2026-09-17-eve": false}, gcalBusy["2026-09-17-eve", …], gcalSyncedAt, watching[sessionId], prefs, readAt, lastSeen` (lastSeen at most once an hour)
- `sessions/{id}` — `status (proposed|scheduled|cancelled), title, region, notes, party[{charId, uid, name, level, owner}], locked, postedAt`;
  proposals add `proposerUid, proposer`; scheduled ones add `gm, gmUid, date "YYYY-MM-DD", block, seats, minLevel, maxLevel`, and `gcalEventId` once the GM's calendar holds it
- `dispatches/{id}` — `ts, kind (proposal|new|scheduled|cancelled|lock|seat|open|full|avail|request|note), text, uid, sessionId?, date?, block?, party?[uid]`
- `announcements/{id}` — `text, until "YYYY-MM-DD", ts, uid, author`; GM-only write
- `allowlist/{email}` — presence admits the account; `gm: true` makes it a GM (console only);
  `inactive: true, inactiveAt` deactivates it; `uid` is written once by its owner at sign-in;
  `name, addedAt, addedBy` when a GM added it from the board. Doc IDs are lower-case.
- `config/board` — `gmUids[]`, written by GMs on sign-in so every client can dim the grid outside their windows;
  `inactiveUids[]`, the deactivated players every client leaves out of its counts

### Rules the board enforces

A proposal has no date, seat cap or level band — any player can join it with one character. A
character can be seated on a scheduled expedition only if it is upcoming and unlocked, has an
open seat, takes the character's level, and the *player* is not already committed to another
expedition in the same date and window. One seat per player per expedition. Refusals show the
reason and shake the row. Only GMs can post dated expeditions, schedule, lock, cancel, or remove
someone; a proposer can withdraw their own proposal while it is still waiting.

### Adjusting it

- Windows and their hours: `KS.BLOCKS` in `js/data.js` (the `from`/`to` hours are what Calendar
  sync compares busy intervals against). Week start: `KS.DAYS`. How far ahead the date views
  run: `KS.HORIZON_WEEKS`.
- Board name and the masthead overline: `index.html`.
- Sample content: `KS.sample()` in `js/data.js` (local demo only; never written to Firestore).
- Times are the viewer's local time, with the zone printed in the masthead. If the network
  spans time zones, agree a "board time" and say so in the overline.
