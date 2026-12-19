# Product spec: Waterloo Roots

Tagline idea: *"Every company has a root node."*

Status: draft for review · Owner: DrMike

## 1. Purpose

Waterloo's tech ecosystem is a family tree. People who were hired at one startup went on to
found the next one, and they hired the people who founded the one after that. That history
lives in people's heads. This app makes it visible: one shared, interactive map of the
founders, the companies they built, and the hiring and co-founding links between them.

It is deliberately small and exclusive:

- **Public** can look at the map and click through to a founder's LinkedIn.
- **Members** (verified Waterloo founders, by invitation only) can edit their own
  connections, see each other's email addresses, and talk on one private message board.

### The motivating example

```
PixStream (co-founders: Marc Morin, Brad Siim, Steve Bacso)
 ├─ hired DrMike  (hired by Marc Morin)
 └─ hired Mate Prgin ──────────────► founded VideoLocus

Aeryon Labs (co-founders: DrMike, Dave Kroetsch, Steffen Lindner)
 ├─ hired Ryan Gariepy ────────────► co-founded Clearpath Robotics (with Matt Rendall)
 └─ hired Pablo Molina ────────────► co-founded Avidbots
```

This example is the seed data set (`docs/seed/example-network.json`) and the acceptance test
for the graph view: if this reads clearly on screen, the design works.

## 2. Users and roles

| Role | Who | Can do |
|---|---|---|
| Visitor | Anyone on the internet | View the graph, search names, open a person's card, follow the LinkedIn link, request an invitation, sign up as Network |
| Network member | Anyone who worked at a company on the map (self sign-up, no invitation) | Sign in, edit own profile, add jobs and who hired them (each job pending until confirmed, see §4.3). **Cannot** invite or vouch, see emails, or use the founders' board |
| Founder member | An approved Waterloo founder (invitation + vouch) | Everything a Network member can, plus: add people and companies, confirm Network members' jobs at their companies, see the member directory with emails, read and post on the message board, vouch for invitation requests |
| Moderator | Founder members appointed by an admin | Everything a founder can, plus: hide/restore posts, lock threads, review the AI host's flags, warn or mute a member on the board |
| Admin | DrMike (plus anyone he promotes) | Everything a moderator can, plus: approve or reject requests, edit or merge any person or company, promote moderators and admins, configure the AI host |
| AI host (Goose) | An AI account on the board, clearly labeled as AI | Welcomes new members, posts conversation starters, summarizes threads, answers `@goose` questions, flags posts for moderators (see §4.9). Cannot see emails or take admin actions |

Throughout this doc, "member" with no qualifier means **founder member**.

## 3. Core concepts (the data, in plain words)

- **Person.** Anyone on the map. A person is either a **member** (has an account) or an
  **unclaimed profile** (added by a member, e.g. Marc Morin before he joins). When that person
  later joins, they *claim* the existing profile instead of creating a duplicate.
- **Company.** A startup or employer (PixStream, Aeryon Labs, Clearpath...). Has a name,
  optional logo, website, founded year, and status (active / acquired / closed).
- **Role.** A person's relationship to a company: `founder` or `employee`, with optional start
  and end years and title. Co-founders are simply two or more people with a `founder` role at
  the same company. This avoids storing co-founder links separately.
- **Hire.** "Person A hired person B at company C." This is the directed, weaker link.
  Hiring at a company implies B had an `employee` role at C.
- **Spin-out (derived).** When an employee of company X later founds company Y, the app can
  draw a lineage arrow X → Y. Nobody enters this by hand; it falls out of the roles.

Every role and hire records who added it. If a member adds a link that involves another
member, that member is notified and can **confirm** or **dispute** it. Unconfirmed links show
with a subtle dashed style for members; admins resolve disputes.

## 4. Features

### 4.1 Public front page: the network graph

The graph is the home page, full-screen, with a small header (site name, search box,
"Request an invitation", "Member sign in").

**Default visual language** (your proposal, refined):

| Element | Look |
|---|---|
| Person node | Circle with photo (or initials avatar), name label below. Ring and other details per "Node encodings" below. |
| Company node (clustered view) | Rounded square with logo, so companies never look like people. |
| Co-founder link | Thick solid line, colored by the company's sector. |
| Hired-by link | Thin line with an arrowhead pointing from hirer to hire, grey. |
| Company bubble | A soft, translucent rounded hull drawn behind everyone who worked at the company (founders and employees), labeled with the company name. |

**Node encodings** (what a person's circle tells you)

| Attribute | Encodes | Detail |
|---|---|---|
| **Ring segments** (default on) | Companies founded, colored by each company's sector | One arc per company founded, like a small pie chart around the photo, in founding order clockwise from 12 o'clock. A serial founder across robotics and AI shows, say, two blue arcs and one purple. Hover an arc to see the company; click to jump to it. This replaces a single fill color, which can't show founders in several sectors |
| **Ring style** (default on) | Tier | Founders: the segmented ring above (they always have at least one company). Network members: thin grey ring. People not yet on the site: dashed grey outline |
| **Size** (default: Connections) | Connections or Roots of, or off | See "Connection stats" |
| **Glow** (default on) | "Open to" | Soft halo for anyone open to advising, investing, co-founding, or hiring. Members-only unless the person made their tags public |
| **Photo vs. initials** | Claimed profile | Natural signal; no extra styling |
| **Badge** (optional) | Exit, moderator, AI | Small corner icon: exit (a company acquired or IPO'd), moderator shield, and Goose gets a goose icon |
| **Opacity** (optional) | Recency | People with a current role are solid; those whose last role ended long ago fade slightly. Pairs well with the time-lapse |

Rules:
- At most 3–4 encodings visible at once, with a small always-visible **legend** that only
  lists what is currently on.
- A **"Style by"** menu switches encodings on/off and changes what size and ring color mean
  (e.g. color ring arcs by company status instead of sector).
- **Sector filter and multi-sector founders:** a person matches a sector filter if *any* of
  their companies is in that sector; the matching arcs stay bright and the others dim.
- Sector colors come from one fixed, colorblind-safe palette (8–10 sectors max, the rest
  grouped as "Other"), and every color also has a text label in the legend and tooltips.

**Interactions**

- Pan and zoom; drag nodes; the layout settles with a force simulation.
- **Hover** a person: highlight their direct connections, fade everything else.
- **Click** a person: side panel with photo, name, headline, companies (with roles and
  years), who hired them, who they hired, co-founders, connection stats (below), LinkedIn
  button.
- **Click** a company bubble: side panel listing founders, alumni, and spin-outs.
- **Search**: type a name or company, the graph flies to it.
- **"How are we connected?"**: pick two people, the shortest path lights up
  (e.g. Pablo Molina → hired by DrMike → hired by Marc Morin). Fun, and very shareable.
- Shareable URLs: `/p/<slug>` and `/c/<slug>` open the graph focused on that person or company.

**Alternative and complementary views** (suggestions; toggle in the header)

The bubble design works beautifully at 10–50 people. At several hundred, overlapping bubbles
get busy because people belong to several companies. We address this three ways:

1. **Bubbles on demand.** By default, draw bubbles only for the hovered/selected person's
   companies, or for the top N companies by size. An **"Always show company bubbles"**
   toggle draws them all; it switches on automatically when the current filters leave a
   small view (roughly 15 companies or 150 people or fewer) and is remembered in the URL.
   How people are placed so bubbles stay clean is described in ARCHITECTURE.md §2.1.
2. **Company lineage view ("family tree").** Companies are the nodes; an arrow X → Y means
   someone from X founded Y. Sized by number of people. This is the clearest picture of how
   Waterloo's ecosystem spawned itself (PixStream → VideoLocus, Aeryon → Clearpath, Avidbots).
3. **Time-lapse (animated history).** Press play and watch the ecosystem grow, year by
   year. See below.

Recommendation: ship the **people graph with on-demand bubbles** first, add the **company
lineage view** right after (it is cheap once the data exists), then the **time-lapse**.

**Time-lapse view**

A play button on the Era slider turns the map into an animation of Waterloo's history.

- A large year counter ticks forward (about one second per year by default).
- **Companies** appear in their founding year as a bubble or cluster that grows as people
  join. Acquired companies get a small badge in the year of the acquisition; closed ones
  fade to grey.
- **People** fade in when their first role starts. **Links** draw themselves in: a hire
  link grows from hirer to hire, and a spin-out arrow sweeps from the parent company to the
  new one, with a brief pulse so the moment is noticeable.
- **Captions** in a corner narrate key events as they happen: "2009: Clearpath Robotics
  founded by Ryan Gariepy and Matt Rendall (ex-Aeryon)".
- **Stable layout:** the final positions are computed first and every node appears in its
  final spot, so nothing jumps around as the animation runs.
- Controls: play/pause, scrub along the timeline, speed (0.5×, 1×, 2×, 4×), and loop.
- **Works with filters:** play just one company's family, one sector, or your own network
  ("watch my network grow").
- **Shareable:** the URL can start the animation at a given year with given filters. Later:
  export a short video or GIF for LinkedIn posts.
- **Needs dates.** Undated roles appear in their company's founding year, and profile
  editing nudges people to add years ("add your start year so you show up in the
  time-lapse"). Companies without a founded year are listed as "date unknown" and appear at
  the end.
- Respects reduced-motion settings (shows a year-by-year slideshow instead).

**3D and VR explore mode (after launch)**

A **2D / 3D** switch, plus an **"Enter VR"** button on headsets (Meta Quest, Apple Vision
Pro) through the browser's WebXR support, so no app install is needed.

- Same data and filters as the 2D map; 2D stays the main working view.
- 3D layout uses the same forces as §2.1 of ARCHITECTURE.md in three dimensions.
- Company bubbles become soft translucent clouds and appear only on selection; labels show
  for the nearest and selected people to stay readable.
- In VR you can fly through the network, point at a person to see their card, and play the
  time-lapse with the ecosystem growing around you.
- Built with three.js via the `react-force-graph` family (it has 2D, 3D, VR and AR
  versions over the same data).

Bonus idea: a **"Year in review"** playback that only animates the past 12 months of
additions, which the AI host can post on the board each January.

**Filters and focus** (keeping a large map readable)

Three principles apply to every filter:

- **Fade, don't remove.** Whatever is outside the filter fades to ~10% opacity, so context
  stays visible. A "hide faded" switch removes it entirely when wanted.
- **Detail grows with zoom.** Zoomed out, each company collapses into one **cluster node**
  (sized by headcount, labeled with the company name); clicking or zooming in expands it into
  its people. This keeps a few thousand people readable.
- **Every view is a URL.** All filter settings live in the address
  (e.g. `/?focus=pixstream&family=1&era=1998-2008`), so any view can be shared or bookmarked.

| Filter | What it shows | Notes |
|---|---|---|
| **My network** | Centered on a person, with a 1 / 2 / 3-hop slider | Default view for signed-in members (centered on themselves). Visitors can do it from any person's card |
| **Company family** | A company's founders and alumni, plus every company they went on to found, across generations | "Everything that came out of PixStream." Uses the derived spin-out links |
| **How are we connected** | Shortest path between two chosen people | Shows the chain as steps in the side panel too |
| **Who** | Founders only / + Network members / + people not yet on the site | Public default: founders, plus Network people on a hire path between founders |
| **Link type** | Co-founder links, hire links, or both | |
| **Era** | A year-range slider; shows people and links active in that range | Uses role start/end years; undated roles are shown with a "no dates" marker |
| **Sector and status** | Companies tagged with a sector (robotics, video, AI, fintech, health, ...) and a status (active, acquired, IPO, closed) | Multi-select chips |
| **Open to** | People who marked themselves open to advising, investing, co-founding, being hired, or hiring | Likely the most useful for real connections. Members-only filter by default (see Q11) |

Filters combine (e.g. "robotics companies, 2005–2015, founders open to advising"). A
**Reset** button and a few **preset views** sit above the filter panel: *Founders map*,
*My network*, *Company families*, *Open to advising*.

**Connection stats**

Every person's card shows a few simple counts, computed from confirmed links:

| Stat | Meaning |
|---|---|
| **Connections** | Number of distinct people directly linked to them (co-founders, people they hired, people who hired them) |
| **Co-founders** | Number of people they co-founded with |
| **Hired** | Number of people on the map they hired |
| **Companies founded** | Number of companies where they have a founder role |
| **Roots of** | Number of companies founded by people they hired, directly or down the line. The "Waterloo Roots" stat: how much of the ecosystem grew from them |

Where they show up:
- On each card, and on the member directory (sortable by Connections or Roots of).
- A **"Size nodes by"** option on the map: same size (default), Connections, or Roots of.
- A small **"Most connected"** list in the side panel when nothing is selected, filterable
  by the current filters (e.g. most connected in robotics).
- The time-lapse can show counts growing over the years.

Members can hide their stats from the public along with the rest of their profile; there is
no ranking page for *people*, to keep it friendly rather than competitive.

**Company stats and "Founder factories"**

Companies, unlike people, do get ranked; they enjoy it and it's the most shareable view.

| Stat | Meaning |
|---|---|
| **Alumni** | People on the map who worked there |
| **Founder factory score** | Companies founded by its alumni (direct spin-outs) |
| **Family size** | All companies descended from it, across generations (spin-outs of spin-outs) |

- Shown on every company card and in the Company family filter.
- A public **Founder factories** page: a sortable leaderboard (by score or family size,
  filterable by sector and era), each row opening that company's family on the map. This
  doubles as the **list view** for phones: companies and people as scannable lists.

**What visitors see about each person:** name, photo, headline (optional), companies and
roles, connections, LinkedIn link. **Never** email or private fields.

### 4.2 Invitation requests

A public form at `/join`:

- Full name
- Your LinkedIn profile URL
- Your email address
- The LinkedIn URL of an existing member who can vouch for you (picked from a
  type-ahead of members, or pasted)
- Optional: companies you founded, a short note
- Bot protection (reCAPTCHA Enterprise via Firebase App Check) and rate limiting

**Flow**

1. Request is saved as `pending`. The requester gets a "we got it" email.
2. The voucher gets an email: "Do you know <name>, and are they a Waterloo founder?"
   with **Yes, I vouch** / **No** buttons (one-click, signed link; no login needed, but if
   signed in it shows in their dashboard too).
3. On a *yes*, the request moves to the admin queue (or is auto-approved, see open
   question Q3).
4. On approval, the app creates (or links to an existing unclaimed) profile and emails the
   invitation: a one-time sign-in link.
5. On *no* or rejection, the requester gets a polite, non-specific decline.

Requests expire after 30 days without a vouch, with one reminder to the voucher at day 7.

### 4.3 Network (alumni) sign-up

The founder tier stays invitation-only. A second, open tier lets the people who connect
founders (early employees like Ryan and Pablo before they founded) add themselves.

- **Sign up** at `/network`: name, LinkedIn URL, email, and at least one job at a company
  already on the map (or a new company, which an admin reviews). Bot protection as in §4.2.
- If an unclaimed profile with the same LinkedIn URL exists, they claim it (with the email
  confirmed by sign-in link).
- **Each job they add is pending** until confirmed by a founder of that company, or by a
  confirmed coworker at that company (someone whose own job there is already confirmed). One
  confirmation is enough. Confirmers get a one-click email: "Did <name> work at <company>?"
  If no one can confirm within 30 days (e.g. no founder of that company is on the site), it
  goes to the admin queue.
- Pending jobs are visible only to the person and to moderators/admins; they never appear on
  the public map.
- **Promotion:** when a Network member founds a company, they request founder status; it
  follows the normal vouch + approve flow (§4.2) but skips re-entering their details.
- **v1 is profile-only.** Network members get no board and see no emails. (A separate
  alumni board is a later idea; see Q8.)
- Network members can hide themselves from the public map like anyone else.

**On the graph:** by default the public map shows founders and the links between them, plus
the Network people who sit on a hire path between two founders. A **"Show everyone"** toggle
reveals all confirmed Network members. Company bubbles include Network members only when
zoomed in or when a company is selected.

### 4.4 Sign-in and accounts

- **Passwordless email link** sign-in (Firebase Auth). Members type their email, click the
  link we send. No passwords to manage. Optional: "Sign in with Google" for members whose
  login email is a Google account.
- Only emails that belong to an approved founder or a Network member can sign in. Anyone
  else gets "this site is invitation-only" with links to `/join` and `/network`.
- A member can change their login email (with confirmation to both addresses).

### 4.5 Profile editing (members)

- Name, headline (one line), photo, LinkedIn URL, location (optional), public/private toggle
  for photo.
- **My companies**: add a company (pick existing or create), role (founder/employee), years,
  title.
- **People I hired**: pick a person (existing member, unclaimed profile, or add new by name
  + LinkedIn URL), at which company, year.
- **People who hired me**: same, reversed.
- **My co-founders**: implied by founder roles; shown and editable from the company page.
- **Open to**: optional tags (advising, investing, co-founding, being hired, hiring).
- **Company tags** (on company pages, editable by its founders): sector(s) and status.
- Live preview of how they appear on the graph.

Members can also edit **unclaimed profiles they created**, and **company pages** where they
are a founder. Admins can edit anything.

### 4.5b Import my history (seeding helper)

To make entering a career fast, a member can paste the text of their own LinkedIn
"Experience" section, or upload their LinkedIn profile PDF (LinkedIn → their profile →
**More → Save to PDF**). We never scrape LinkedIn; the file is read once and not kept. **Goose** turns it into a
list of proposed roles: company, title, founder/employee, start and end years. It matches
companies already on the map and proposes new ones. Nothing is saved until the member
reviews each row (edit, accept, or drop). Hire links ("who hired you") are still added by
hand, since they aren't in the text.

### 4.6 Member directory

Members-only page: searchable list/grid of members with photo, name, companies, LinkedIn
link, **email address** (mailto), and "member since". Export to CSV for admins only.

### 4.7 Message board

One shared board for founder members.

- Threads with a title and body (Markdown, links auto-linked, optional image).
- Replies, flat (one level), newest activity first.
- Reactions (+1) to keep noise down.
- Edit/delete own posts.
- **Moderation:** moderators and admins can hide/restore any post, lock a thread, and mute a
  member on the board for a set time. Every action is logged with a reason. A short code of
  conduct is pinned at the top. Members can **report** a post, which goes to the moderator
  queue alongside the AI host's flags.
- Notifications: per-member choice of *every post*, *daily digest* (default), or *none*.
  Every email has a one-click unsubscribe.

### 4.8 Admin console

- Invitation queue (pending, vouched, approved, rejected) with one-click approve/reject.
- Network job confirmations that timed out.
- Moderator queue: reported posts and AI flags (moderators see this too).
- AI host settings: on/off, which duties are enabled, its instructions, weekly cost.
- Merge duplicate people or companies.
- Resolve disputed links.
- Promote/demote admins, deactivate a member.
- Audit log of edits.

### 4.9 AI host for the board

An AI account named **Goose** (shown with an "AI" badge on every post; Canadian, cheeky, and it flies in formation, like a network) that keeps
the board lively and tidy. It is built on Anthropic's Claude API and runs in our Cloud
Functions. Humans stay in charge: the AI **never deletes or hides anything on its own**
except obvious spam, and a moderator can undo that with one click.

| Duty | When | What it does |
|---|---|---|
| Welcome | A founder joins | Posts a short welcome that says who they are and how they connect to people already on the board (from the graph: "Ryan was hired at Aeryon by DrMike") |
| Conversation starters | Weekly (e.g. Monday 9:00 Toronto) | One question or prompt for the community, drawn from recent activity and the network (anniversaries, new spin-outs, a quiet company) |
| Thread summaries | A thread passes ~20 replies, or on request | A short "where this landed" summary at the top of the thread |
| `@goose` questions | A member mentions `@goose` | Answers questions about the network ("who from PixStream went on to found companies?") using read-only lookups on the graph data; says so when it doesn't know |
| Screening | Every new post and reply | Checks against the code of conduct. Clear spam is hidden at once and flagged; anything borderline is left visible and flagged for a moderator with a one-line reason |
| Digest | Daily, with the email digest | Writes the short intro paragraph for the digest email |

**Guardrails**

- Clearly labeled as AI everywhere; members can mute it.
- Read-only access to public graph data and board posts. It never sees email addresses,
  join requests, or admin data.
- Admins can turn each duty on or off, and edit its instructions, from the admin console.
- Spending cap: a monthly budget in the function (and a billing alert on the Anthropic
  account); if reached, it pauses and tells the admins.
- The privacy page says that board posts are processed by an AI provider (Anthropic) for
  moderation and hosting.

### 4.10 Embeddable map

A live, read-only copy of the public map that other sites can drop into a page with one
line of code, like a YouTube embed.

- An **"Embed"** button on any public map view (e.g. "everything that came out of PixStream",
  "robotics founders since 2010") gives a short snippet to paste.
- Shows only public data: names, photos, LinkedIn links, companies, and the graph. Never
  emails, the board, unconfirmed links, or members-only tags.
- **Live**: updates as members update their profiles. Carries a small "Powered by Waterloo
  Roots · join the network" link.
- The host site can choose the preset view and filters, a light/dark theme, and whether the
  time-lapse autoplays.
- Opt-outs apply everywhere: anyone hidden from the public map is hidden from every embed,
  and people not yet on the site show as name only.
- Uses: Communitech, Velocity, UW, Laurier and local VCs showing ecosystem growth; a company
  showing its own family tree on its careers page ("our alumni founded 12 companies").
- Admins can see which sites embed the map and block one if needed.

## 5. Photos and LinkedIn

LinkedIn does not allow scraping profile pages, and LinkedIn photo URLs are signed links that
expire, so we cannot reliably hot-link photos from a LinkedIn URL. Options:

1. **"Connect LinkedIn" button** (planned, Phase 6b) using LinkedIn's official *Sign In with
   LinkedIn using OpenID Connect*. With the member's consent it returns their **name,
   email, and profile photo**. We copy the photo into our storage (LinkedIn's photo links
   expire) and mark the profile "LinkedIn connected". It is a one-time connect from the
   profile page, not a login method; members still sign in by email link.
   - What it does **not** give: the public profile URL or work history. LinkedIn's API
     doesn't offer those to apps like ours, and scraping is against LinkedIn's terms. So the
     member still pastes their profile URL, and we show a warning if the connected name
     doesn't match the name on the profile.
2. **Member uploads a photo** (crop to circle in the browser), for anyone who'd rather not
   connect LinkedIn.
3. Unclaimed profiles get an initials avatar until the person joins.

**Work history** comes from the member, not from LinkedIn: they paste their Experience
section, or upload the PDF that LinkedIn's **"More → Save to PDF"** creates, and Goose
proposes roles for them to confirm (§4.5b).

The LinkedIn **profile URL** is stored as entered, normalized
(`https://www.linkedin.com/in/<handle>`), and used as the natural unique key for a person, so
two members adding "Marc Morin" with the same URL become one node.

## 6. Privacy and trust

- Public data: name, photo, headline, LinkedIn URL, company roles, hire links.
- Founder members only: email, message board, unconfirmed links, who-added-what.
- Network members: their own pending jobs; nothing about other people beyond the public map.
- Admin-only: invitation request details, audit log.
- Unclaimed profiles are of people who have not consented. Default: show them publicly as
  **name + LinkedIn link + initials avatar only**, and give anyone a "This is me, remove /
  claim" link. (See Q2.)
- A member can hide themselves from the public graph (they still appear to members).
- Account deletion removes the profile; links they appear in are kept but anonymized to
  "A Waterloo founder" unless the other party is also gone.
- A short privacy page and terms page at launch. PIPEDA (Canada) applies: say what we
  collect, why, and how to get it removed.

## 7. Non-goals (v1)

- No direct messages between members (email does that).
- No multiple boards or channels (an alumni board for Network members is a later idea).
- The AI host does not take admin actions (approve, ban, edit profiles).
- No job board, events, or investor features.
- No native mobile app (the site is responsive).
- No automated LinkedIn scraping.

## 8. Questions and decisions

| # | Question | Decision, or default while open |
|---|---|---|
| Q1 | Who counts as a "Waterloo founder"? Founded in Waterloo Region, or UW/WLU alumni founding anywhere, or worked at a Waterloo startup? | **Decided:** founded or co-founded a tech company based in Waterloo Region |
| Q2 | Show unclaimed profiles (non-members) publicly? | **Decided:** yes, as name + LinkedIn only, with a removal link |
| Q3 | Is one voucher's *yes* enough, or does an admin approve every request too? | **Decided:** voucher yes + admin approve (switchable to auto-approve later) |
| Q4 | Can non-founders who were hired (e.g. early employees who never founded) appear? | **Decided:** yes, via the Network tier (§4.3) |
| Q5 | Domain name? | Candidate: `waterlooroots.ca` (availability not yet checked). Use the free `waterloofounderweb.web.app` until a domain is bought |
| Q6 | Which address should emails come from? | **Decided:** `hello@<your domain>` once a domain exists |
| Q7 | Site name for the header? | **Decided:** **Waterloo Roots** |
| Q8 | Should Network members get anything social (their own board, see each other's emails)? | **Decided:** profile-only in v1 |
| Q9 | Who can confirm a Network member's job? | **Decided:** a founder of that company, or a confirmed coworker there; admin as fallback |
| Q10 | AI host name and personality? | **Decided:** **Goose**: charismatic, Canadian, friendly and brief, Waterloo-proud, never salesy |
| Q11 | Should "Open to" tags be visible to the public, or only to members? | **Decided:** members only; each person can choose to make theirs public |
| Q12 | Message board filters? | **Decided:** topic tags, threads I follow, mentions of me, posts by people in my network |
