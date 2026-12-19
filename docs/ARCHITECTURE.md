# Architecture

## 1. Summary

A single-page React app (Vite + TypeScript) served from **Firebase Hosting**, backed by
**Firebase Auth**, **Cloud Firestore**, **Cloud Storage**, and a handful of **Cloud
Functions (2nd gen)**, all inside the existing Google Cloud project `waterloofounderweb`.

Firebase *is* Google Cloud: adding Firebase to the project uses the same project, billing,
and IAM. It gives us hosting with a CDN, login, a realtime database, and security rules with
almost no servers to run, which matches "super lightweight". Expected cost at this scale
(hundreds of members, low traffic) is **a few dollars a month or less**, mostly within free
tiers. A Blaze (pay-as-you-go) billing plan is required only because Cloud Functions need it.

```
                ┌───────────────────────────────────────────┐
 Browser  ───►  │ Firebase Hosting (CDN)                    │
 (React SPA)    │   static Vite build, SPA rewrites         │
                └───────────────────────────────────────────┘
     │  Firebase JS SDK
     ├──────────► Firebase Auth (email link, optional Google)
     ├──────────► Cloud Firestore   (data + security rules)
     ├──────────► Cloud Storage     (profile photos, logos)
     └──────────► Cloud Functions 2nd gen (callable + triggers)
                     ├─ submitJoinRequest   (App Check, rate limit)
                     ├─ vouch / approve / reject
                     ├─ beforeUserSignedIn (blocks non-members)
                     ├─ onLinkWrite → notify & confirm flow
                     ├─ onPostWrite → notifications
                     ├─ dailyDigest (scheduled)
                     ├─ aiHost* (board triggers + weekly schedule)
                     └─ buildPublicGraph → graph.json snapshot
                             │
                             ├──► Email provider API (Resend), key in Secret Manager
                             └──► Anthropic Claude API (AI host), key in Secret Manager
```

### Why not Cloud Run + Cloud SQL?

That stack is more flexible but means running and paying for a database and an API server,
writing auth from scratch, and more ops. Nothing in this app needs relational joins at
scale; the whole graph is a few thousand records. We can move later if needed, because the
frontend talks to a thin data layer (`src/data/*`) rather than to Firestore all over the code.

## 2. Frontend

| Concern | Choice | Notes |
|---|---|---|
| Build | Vite + React 19 + TypeScript | `npm create vite@latest` template `react-ts` |
| Routing | React Router | `/`, `/p/:slug`, `/c/:slug`, `/join`, `/signin`, `/members`, `/board`, `/board/:id`, `/me`, `/admin` |
| Server state | TanStack Query | Caching around Firestore reads |
| Graph rendering | **d3-force** for layout + **Canvas** for drawing (via a small custom React component) | Full control over hulls, link styles, hover. Canvas stays smooth at 1,000+ nodes. Hulls via `d3.polygonHull` padded and smoothed with a Catmull-Rom curve. |
| Graph data | **graphology** | Graph model, shortest path ("how are we connected"), neighbor lookups |
| UI | Tailwind CSS + Radix UI primitives | Light, accessible, no heavy component kit |
| Forms | React Hook Form + Zod | Same Zod schemas validate in Functions |
| Images | Browser-side crop/resize to 400×400 WebP before upload | |
| Tests | Vitest + React Testing Library; Playwright for a few end-to-end flows | Run against the Firebase Emulator Suite |

### 2.1 Layout: placing people so company bubbles stay clean

This is a known hard problem: drawing overlapping sets on top of a network (an "Euler
diagram" or "set visualization" over a graph). Finding the *optimal* placement is NP-hard
(even minimizing edge crossings alone is), so no tool computes a true optimum at this scale.
Good heuristics get very close for a few hundred to a few thousand people. Our approach:

1. **Company anchors.** Each company gets an invisible anchor node in the simulation. Every
   person is attached by a spring to the anchor of *each* company they worked at. Spring
   strength is higher for founders and for longer tenures. Someone who worked at PixStream
   then founded Aeryon settles between the two, exactly where the bubbles should overlap.
2. **Company-to-company forces.** Anchors repel each other, but companies that share people
   (or have a spin-out link) attract in proportion to how many people they share. Related
   companies end up as neighbors, so overlaps are short and local.
3. **Keep outsiders out.** A custom force pushes a person away from the centre of any company
   they did *not* work at when they drift inside its bubble. This is the main fix for messy
   bubbles.
4. **Collision.** A collision force stops photos from overlapping.
5. **Draw the bubbles with Bubble Sets** (Collins et al., 2009; npm `bubblesets-js`). Instead
   of a plain convex hull, it draws a smooth contour around a company's people that bends
   around non-members, so a bubble never swallows someone who didn't work there.
6. **Polish pass.** After the simulation settles, a short local optimization (simulated
   annealing) nudges nodes to reduce a score: outsiders inside bubbles, bubble overlap area,
   and link crossings. We also report that score so we can tune the weights on real data.
7. **Precompute and keep stable.** The layout is computed in the `buildPublicGraph` function
   (or a Web Worker) and saved in the snapshot, so visitors see a settled map instantly. On
   updates the simulation starts from the previous positions, so the map doesn't reshuffle
   when one person is added, and the time-lapse can use the final positions.
8. **Fallback for heavy overlap.** For people in many companies, or very dense filtered
   views, bubbles stop being readable. There the clustered view (companies as rounded
   squares, people orbiting them) takes over.

Alternatives to evaluate with real data: ForceAtlas2 (graphology) instead of d3-force for
the base layout, and LineSets or KelpFusion (thin coloured lines linking a company's
members instead of filled areas) for dense views.

### 2.2 Connect LinkedIn

- Standard OAuth 2.0 authorization-code flow run by two Functions (`linkedinStart`,
  `linkedinCallback`), scopes `openid profile email`. Not wired into Firebase Auth, so it
  doesn't affect sign-in.
- The callback reads LinkedIn's userinfo (name, email, picture), copies the picture into
  Cloud Storage, and sets `linkedinConnected: true`, `linkedinSub` on the person.
- Client ID is config; the client secret lives in Secret Manager as `LINKEDIN_CLIENT_SECRET`.

### 2.3 Embeds

- Route `/embed?view=...` renders only the map (no header, no sign-in) from the same public
  `graph.json` snapshot, so embeds add almost no load: the snapshot is CDN-cached.
- Firebase Hosting headers allow framing (`Content-Security-Policy: frame-ancestors *`)
  **only** for `/embed`; every other route forbids framing.
- The snippet is an `<iframe>` with a small optional script that resizes it.
- Hosting/CDN caching plus per-referrer counters in a Function give basic rate limiting and
  the "which sites embed us" admin list.

Alternatives considered for the graph: **Cytoscape.js** (great, but compound nodes allow
only one parent, while people belong to several companies), **Sigma.js** (WebGL, best for
10k+ nodes, but custom hulls are harder), **react-force-graph** (quick start, less control
over bubbles). If the custom canvas component becomes a burden, Sigma.js is the fallback.

## 3. Data model (Firestore)

Firestore security rules work per document, not per field, so public and private data live
in separate collections.

```
people/{personId}                 PUBLIC read
  slug, name, headline, photoUrl, linkedinUrl (normalized, unique),
  openTo: ["advising" | "investing" | "cofounding" | "being-hired" | "hiring"],
  openToPublic: bool,
  status: "founder" | "network" | "unclaimed", hiddenFromPublic: bool,
  createdBy, createdAt, updatedAt

people_private/{personId}         MEMBERS read; owner + admin write
  email, joinedAt, notifyPref: "all" | "digest" | "none",
  roles: ["moderator", "admin"]   (mirrored into Auth custom claims)

companies/{companyId}             PUBLIC read
  slug, name, website, logoUrl, foundedYear,
  status: "active" | "acquired" | "ipo" | "closed", exitYear?, sectors: [string],
  createdBy, ...

roles/{roleId}                    PUBLIC read (confirmed only, via graph snapshot)
  personId, companyId, kind: "founder" | "employee",
  title?, startYear?, endYear?, addedBy, confirmed: bool, disputed: bool,
  confirmedBy?, confirmRequestedAt?   (Network members' jobs start unconfirmed)

hires/{hireId}                    PUBLIC read (confirmed only, via graph snapshot)
  hirerId, hireeId, companyId, year?, addedBy, confirmed, disputed

joinRequests/{requestId}          ADMIN read; created only by a Function
  name, linkedinUrl, email, voucherPersonId, note,
  state: "pending" | "vouched" | "approved" | "rejected" | "expired",
  vouchTokenHash, createdAt, decidedBy, decidedAt

posts/{postId}                    FOUNDERS read/write; moderators hide/lock
  authorId (or "goose", the AI host), title, body, createdAt, lastActivityAt, replyCount,
  hidden, hiddenBy, locked, aiSummary?
posts/{postId}/replies/{replyId}  FOUNDERS read/write
  authorId, body, createdAt, hidden, hiddenBy

modQueue/{itemId}                 MODERATORS read/write
  targetPath, source: "report" | "ai", reason, reportedBy?, state, resolvedBy
modActions/{actionId}             MODERATORS read; written by Functions only
  actorId, action: "hide" | "restore" | "lock" | "mute", targetPath, reason, at
boardMutes/{personId}             MODERATORS write; rules block posting while active
  until, reason
aiHost/config                     ADMIN read/write
  enabled, duties: {welcome, starters, summaries, mentions, screening, digest},
  instructions, monthlyBudgetUsd
aiHost/usage-{yyyy-mm}            ADMIN read; Functions write (token and cost tally)

auditLog/{entryId}                ADMIN read; written by Functions only
publicGraph/current               PUBLIC read; written by Functions only
  version, generatedAt, nodes[], links[], companies[]  (or a JSON file in Storage)
```

**Membership check in rules:** a Function sets custom claims on the user's Auth token:
`tier: "founder" | "network"`, plus `moderator: true` / `admin: true` where granted. Rules
check e.g. `request.auth.token.tier == "founder"`, so no extra document reads per request.

**Public graph snapshot:** Instead of every visitor reading thousands of small documents, a
Function rebuilds one `graph.json` whenever people/roles/hires change (debounced), stores it
in Cloud Storage, and Hosting serves it with CDN caching. The front page loads one file.
Members load the same snapshot plus a members-only overlay (unconfirmed links).
The snapshot also carries each person's precomputed connection stats (connections,
co-founders, hired, companies founded, "roots of" descendant count), so the browser never
has to walk the whole graph to show them.

## 4. Backend (Cloud Functions, Node 22, TypeScript)

| Function | Trigger | Purpose |
|---|---|---|
| `submitJoinRequest` | Callable, App Check enforced | Validate, dedupe by LinkedIn URL and email, store request, email requester and voucher |
| `respondToVouch` | HTTPS (signed one-time token) | Record voucher's yes/no |
| `decideJoinRequest` | Callable, admin only | Approve: create/claim person, private doc, Auth user, custom claims, send invite link |
| `beforeUserSignedIn` | Auth blocking function | Reject sign-in for emails that are not approved members |
| `onLinkWrite` | Firestore trigger on roles/hires | Notify the other party to confirm; mark confirmed when they do; rebuild graph |
| `onPostWrite` | Firestore trigger on posts/replies | Send instant notifications to "all" subscribers |
| `dailyDigest` | Scheduler, 8:00 America/Toronto | Digest email of new posts |
| `buildPublicGraph` | Called by triggers, debounced | Write `graph.json` |
| `mergePeople` / `mergeCompanies` | Callable, admin only | Merge duplicates |
| `submitNetworkSignup` | Callable, App Check enforced | Create Network person (or claim unclaimed), pending roles, email confirmers |
| `respondToJobConfirm` | HTTPS (signed one-time token) | Founder/coworker confirms or rejects a Network member's job |
| `requestFounderUpgrade` | Callable, Network members | Start the vouch flow for promotion to founder |
| `moderate` | Callable, moderators | Hide/restore/lock/mute with reason; writes `modActions` |
| `aiHostOnPost` | Firestore trigger on posts/replies | Screen the post; answer `@goose` mentions; summarize long threads |
| `aiHostOnMemberJoin` | Firestore trigger on people (status → founder) | Welcome post |
| `aiHostWeekly` | Scheduler, Monday 9:00 America/Toronto | Conversation starter |

**Email:** [Resend](https://resend.com) (simple API, generous free tier, React email
templates). SendGrid or Postmark are fine alternatives. The API key lives in Google
**Secret Manager** and is read by Functions at runtime. Login links are sent by Firebase
Auth itself, and we customize its template and sender domain.

**AI host:** Anthropic's Claude API through the official TypeScript SDK
(`@anthropic-ai/sdk`), called from the `aiHost*` functions.

- Model: `claude-opus-5-5` (Anthropic's current default). Effort `low` for screening,
  `medium` for welcomes, summaries and `@goose` answers.
- Screening returns a **structured output** (JSON schema: `verdict: ok | flag | spam`,
  `reason`), so the function never parses free text.
- `@goose` answers use **tool use** with read-only tools over our own data
  (`searchPeople`, `getPerson`, `getCompany`, `shortestPath`), backed by the graph snapshot.
- The system prompt (persona, code of conduct, guardrails) is stable and **prompt-cached**.
- Refusal handling: check `stop_reason` and use the API's server-side `fallbacks` option.
- The API key lives in Secret Manager as `ANTHROPIC_API_KEY`.
- **Import my history** (`importHistory` callable, members only): the pasted text, or the
  uploaded LinkedIn PDF (sent to Claude as a PDF document block; deleted right after), goes
  to Claude with a structured-output schema (list of roles) and a tool to look up existing
  companies; the function returns proposals only and writes nothing.
- Cost ballpark at Opus 5.5 rates ($4 / $20 per million input/output tokens): screening a
  post is roughly 1–2¢, an `@goose` answer a few cents. For a board with ~20 posts a day,
  that's about **$10–20/month**. The monthly budget in `aiHost/config` is a hard stop. If
  that's more than you want, routine screening can move to a cheaper model (Claude Haiku
  5.5) later, but that's your call.

**Region:** `northamerica-northeast2` (Toronto) for Firestore, Storage, and Functions to keep
data in Canada. If a Firebase feature we need is not available there at setup time, fall back
to `northamerica-northeast1` (Montréal). Note: the Firestore location cannot be changed after
creation.

## 5. Security

- Firestore and Storage **security rules** are the real access control, with unit tests run
  against the emulator in CI.
- **App Check** (reCAPTCHA Enterprise) on the join form and callable functions.
- Join requests are rate-limited per IP and per email in the Function.
- Vouch links are random, single-use, expire in 30 days, stored only as a hash.
- Member emails are only ever returned to signed-in members.
- Admin actions are logged to `auditLog`.
- Dependabot and `npm audit` in CI.

## 6. Environments and delivery

| Env | Firebase project | Deployed from |
|---|---|---|
| Local | Firebase Emulator Suite (Auth, Firestore, Storage, Functions) | `npm run dev` |
| Preview | `waterloofounderweb`, Hosting **preview channel** per PR (uses prod data in read-only views; writes disabled in previews) | GitHub Actions on every PR |
| Production | `waterloofounderweb` live channel | GitHub Actions on merge to `main` |

A separate staging project (`waterloofounderweb-staging`) is optional; recommended once
real members are on the site, so testing never touches real data.

GitHub Actions authenticates to Google Cloud with **Workload Identity Federation** (no
long-lived keys stored in GitHub).

## 7. Repository layout (target)

```
/
├─ web/                    Vite + React app
│  ├─ src/
│  │  ├─ graph/            force layout, canvas renderer, hulls, path finding
│  │  ├─ pages/            Home, Person, Company, Join, SignIn, Members, Board, Me, Admin
│  │  ├─ data/             typed Firestore access + Zod schemas (shared)
│  │  └─ components/
│  └─ index.html
├─ functions/              Cloud Functions (TypeScript)
├─ shared/                 Zod schemas and types used by web + functions
├─ firestore.rules
├─ storage.rules
├─ firestore.indexes.json
├─ firebase.json
├─ scripts/seed.ts         loads docs/seed/example-network.json into the emulator
├─ docs/
└─ .github/workflows/      ci.yml, deploy.yml
```
