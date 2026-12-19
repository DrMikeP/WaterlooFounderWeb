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
                     └─ buildPublicGraph → graph.json snapshot
                             │
                             └──► Email provider API (Resend), key in Secret Manager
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
  status: "member" | "unclaimed", hiddenFromPublic: bool,
  createdBy, createdAt, updatedAt

people_private/{personId}         MEMBERS read; owner + admin write
  email, joinedAt, notifyPref: "all" | "digest" | "none", isAdmin

companies/{companyId}             PUBLIC read
  slug, name, website, logoUrl, foundedYear, status, createdBy, ...

roles/{roleId}                    PUBLIC read (confirmed only, via graph snapshot)
  personId, companyId, kind: "founder" | "employee",
  title?, startYear?, endYear?, addedBy, confirmed: bool, disputed: bool

hires/{hireId}                    PUBLIC read (confirmed only, via graph snapshot)
  hirerId, hireeId, companyId, year?, addedBy, confirmed, disputed

joinRequests/{requestId}          ADMIN read; created only by a Function
  name, linkedinUrl, email, voucherPersonId, note,
  state: "pending" | "vouched" | "approved" | "rejected" | "expired",
  vouchTokenHash, createdAt, decidedBy, decidedAt

posts/{postId}                    MEMBERS read/write
  authorId, title, body, createdAt, lastActivityAt, replyCount, hidden
posts/{postId}/replies/{replyId}  MEMBERS read/write
  authorId, body, createdAt, hidden

auditLog/{entryId}                ADMIN read; written by Functions only
publicGraph/current               PUBLIC read; written by Functions only
  version, generatedAt, nodes[], links[], companies[]  (or a JSON file in Storage)
```

**Membership check in rules:** a Function sets a custom claim `member: true` (and
`admin: true`) on the user's Auth token when they are approved. Rules check
`request.auth.token.member == true`, so no extra document reads per request.

**Public graph snapshot:** Instead of every visitor reading thousands of small documents, a
Function rebuilds one `graph.json` whenever people/roles/hires change (debounced), stores it
in Cloud Storage, and Hosting serves it with CDN caching. The front page loads one file.
Members load the same snapshot plus a members-only overlay (unconfirmed links).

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

**Email:** [Resend](https://resend.com) (simple API, generous free tier, React email
templates). SendGrid or Postmark are fine alternatives. The API key lives in Google
**Secret Manager** and is read by Functions at runtime. Login links are sent by Firebase
Auth itself, and we customize its template and sender domain.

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
