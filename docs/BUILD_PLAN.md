# Build plan

Each phase ends with something deployed and clickable. Phases are sized as roughly one
focused working session each with Claude doing the coding and DrMike reviewing PRs.
Items marked **(DrMike)** need you; everything else Claude can do once access is set up.
Full click-by-click instructions for the (DrMike) items are in [SETUP.md](SETUP.md).

## Phase 0: Accounts and cloud setup (mostly DrMike, ~1 hour)

- [ ] **(DrMike)** Enable billing (Blaze) and add Firebase to the `waterloofounderweb` project
- [ ] **(DrMike)** Create Firestore, Storage, enable Auth email-link sign-in, register the web app
- [ ] **(DrMike)** Run the Cloud Shell bootstrap script for GitHub deploys (Workload Identity)
- [ ] **(DrMike)** Add the GitHub repository variables it prints
- [ ] **(DrMike)** Answer the open questions in PRODUCT_SPEC.md §8 (defaults are fine to start)
- [ ] Review and merge this planning PR

## Phase 1: Skeleton and deploy pipeline

Goal: a "hello world" page live at `https://waterloofounderweb.web.app`, deployed automatically.

- [ ] Vite + React + TS app in `web/`, Tailwind, React Router, lint/format/test setup
- [ ] `firebase.json`, emulator config, placeholder rules that deny everything
- [ ] Functions package in `functions/` with one health-check function
- [ ] GitHub Actions: `ci.yml` (lint, typecheck, unit tests, rules tests) on PRs
- [ ] GitHub Actions: `deploy.yml` (deploy to live on `main`, preview channel on PRs)
- [ ] Verify the deploy works end to end

## Phase 2: Data model, seed data, public graph (first "wow" milestone)

Goal: the front page shows the PixStream / Aeryon / Clearpath / Avidbots / VideoLocus network.

- [ ] Shared Zod schemas for Person, Company, Role, Hire
- [ ] Firestore rules for public collections + rules unit tests
- [ ] Seed script loading `docs/seed/example-network.json` into emulator and production
- [ ] `buildPublicGraph` function → `graph.json`
- [ ] Graph component: canvas rendering, photos/initials, co-founder and hired-by link
      styles, pan/zoom/drag, hover highlight
- [ ] Layout (ARCHITECTURE §2.1): company anchor springs, company attraction by shared
      people, outsider push-out force, collision; precomputed positions in the snapshot
- [ ] Bubble Sets company bubbles; on-demand by default, "Always show" toggle (auto for
      small filtered views); layout quality score for tuning
- [ ] Person and company side panels; `/p/:slug`, `/c/:slug` deep links
- [ ] Connection stats in the snapshot and on cards; "Size nodes by"; "Most connected" list
- [ ] Node encodings: sector-colored ring segments per company founded, tier ring styles,
      "Open to" glow, badges, legend, "Style by" menu (glow and sector colors need Phase 4 tags)
- [ ] Search box with fly-to
- [ ] Filter framework: fade-not-remove, filters stored in the URL, reset, presets
- [ ] Company cluster nodes when zoomed out, expand on click/zoom
- [ ] Filters: My network (hop slider), Who, Link type
- [ ] Mobile layout check

**Review checkpoint (DrMike):** does the graph read well? Adjust styles before building on it.

## Phase 3: Sign-in and membership

- [ ] Email-link sign-in page; optional Google sign-in
- [ ] `beforeUserSignedIn` blocking function and member/admin custom claims
- [ ] Bootstrap script to make DrMike the first admin member
- [ ] `people_private` collection + rules (members read)
- [ ] Signed-in header, account menu, sign-out
- [ ] Customize Firebase Auth email template

## Phase 4: Profile editing and relationships

- [ ] `/me` profile editor: name, headline, LinkedIn URL (normalized), photo upload with crop
- [ ] My companies (create/pick company, founder/employee, years)
- [ ] People I hired / people who hired me (pick existing, or create unclaimed profile)
- [ ] Confirm/dispute flow for links involving another member (`onLinkWrite`)
- [ ] Company page editing for founders (incl. sector tags, status, founded and exit years)
- [ ] Nudge for start/end years on roles (feeds the time-lapse)
- [ ] "Open to" tags on profiles
- [ ] Graph rebuild on change; members see unconfirmed links dashed

## Phase 5: Invitations

- [ ] Email provider set up (Resend) with key in Secret Manager **(DrMike creates account/key)**
- [ ] `/join` form with App Check, `submitJoinRequest`
- [ ] Voucher email with one-click yes/no (`respondToVouch`)
- [ ] Admin queue in `/admin` with approve/reject (`decideJoinRequest`)
- [ ] Invitation email; claim an existing unclaimed profile on first sign-in
- [ ] Expiry and reminder schedule

## Phase 6: Member directory and message board

- [ ] `/members` directory with emails, search, filters by company, sort by Connections or Roots of
- [ ] `/board` threads, replies, +1 reactions, Markdown, edit/delete
- [ ] Moderator role: hide/restore, lock, mute, report button, moderator queue, action log
- [ ] Code of conduct pinned post
- [ ] Notification preferences; instant and daily digest emails; unsubscribe links

## Phase 6b: Seeding sprint (before the soft launch)

Goal: the map looks full and accurate on the day the first invitations go out.

- [ ] **(DrMike)** Anthropic API key in Secret Manager (SETUP.md §L), moved up from Phase 8
- [ ] "Import my history": paste LinkedIn Experience text → Goose proposes roles → member
      reviews and saves (`importHistory` function)
- [ ] PDF upload option for the import (LinkedIn "Save to PDF")
- [ ] **(DrMike)** LinkedIn developer app (SETUP.md §M)
- [ ] "Connect LinkedIn" on the profile page: pulls name and photo with consent, name-mismatch
      warning
- [ ] Admin bulk tools: CSV import of companies and rosters, quick "add person + roles" form
- [ ] **(DrMike)** Pick ~5 founders from different company families for a sprint session;
      together enter histories and hire links (target: 100+ people, 30+ companies)
- [ ] Data-quality pass: merge duplicates, fill founded years, check sectors

## Phase 7: Network (alumni) tier

- [ ] `/network` self sign-up with App Check; claim unclaimed profiles
- [ ] Pending jobs and one-click confirm emails to founders/confirmed coworkers
- [ ] 30-day timeout to admin queue
- [ ] `tier` custom claim; rules so Network members can't reach the board or emails
- [ ] Graph: founders-plus-hire-paths by default, "Show everyone" toggle, zoom-aware bubbles
- [ ] "Request founder status" upgrade flow

## Phase 8: AI host (Goose)

- [ ] Anthropic API key already set up in Phase 6b
- [ ] `aiHost/config` in admin console: on/off per duty, instructions, monthly budget
- [ ] Screening on every post (structured output) → spam auto-hidden, borderline flagged
- [ ] Welcome posts, weekly conversation starter, long-thread summaries, digest intro
- [ ] `@goose` answers with read-only graph tools
- [ ] Usage/cost tally and budget stop; "AI" badge; members can mute Goose
- [ ] Privacy page update

## Phase 9: Polish and launch

- [ ] "How are we connected?" shortest path
- [ ] Company lineage ("family tree") view and Company family filter
- [ ] Era slider, Sector/status chips, Open to filter (data fields added in Phase 4)
- [ ] Company stats (alumni, founder factory score, family size) and the public
      Founder factories leaderboard / list view
- [ ] Time-lapse: play/pause/scrub/speed on the Era slider, stable pre-computed layout,
      animated appearance of companies, people and links, event captions, filter-aware,
      reduced-motion fallback
- [ ] Admin: merge duplicates, audit log, resolve disputes
- [ ] Privacy and terms pages; "this is me, remove" flow for unclaimed profiles
- [ ] Open Graph share images for `/p/:slug`
- [ ] **(DrMike)** Custom domain DNS records, email sender domain DNS records
- [ ] Backups: scheduled Firestore export to a Storage bucket
- [ ] Invite the first 10–20 founders, gather feedback (this can happen right after
      Phase 6b; Phases 7–8 don't block a soft launch)

## Phase 10: Embeddable map (right after launch)

- [ ] `/embed` route with view/filter/theme/autoplay parameters, framing allowed only there
- [ ] "Embed" button that generates the snippet; optional auto-resize script
- [ ] "Powered by Waterloo Roots · join" link; opt-outs respected
- [ ] Per-site counters, admin list of embedding sites, block a site
- [ ] Outreach: offer embeds to Communitech, Velocity, UW, Laurier

## Later ideas

- Time-lapse export to video/GIF; "Year in review" playback
- 3D / VR "explore" mode (see PRODUCT_SPEC "3D and VR explore mode")
- **On hold:** "Mentored" and "Invested in" link types (Endeavor's multiplier-effect idea)

## How we'll work

- One branch and PR per phase (or smaller). Every PR gets a live preview URL.
- `main` is always deployable; merge = deploy.
- Claude keeps this checklist up to date as phases complete.
