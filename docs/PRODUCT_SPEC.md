# Product spec: Waterloo Founder Web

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
| Visitor | Anyone on the internet | View the graph, search names, open a person's card, follow the LinkedIn link, submit an invitation request |
| Member | An approved Waterloo founder | Everything a visitor can, plus: sign in, edit own profile and relationships, add people and companies, see the member directory with emails, read and post on the message board, vouch for invitation requests |
| Admin | DrMike (plus anyone he promotes) | Everything a member can, plus: approve or reject requests, edit or merge any person or company, hide content, promote admins |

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
| Founder / person node | Circular photo (or initials avatar), name label below. Members get a thin accent ring; unclaimed profiles are slightly faded. |
| Co-founder link | Thick solid line, colored by the company. |
| Hired-by link | Thin line with an arrowhead pointing from hirer to hire, grey. |
| Company bubble | A soft, translucent rounded hull drawn behind everyone who worked at the company (founders and employees), labeled with the company name. |

**Interactions**

- Pan and zoom; drag nodes; the layout settles with a force simulation.
- **Hover** a person: highlight their direct connections, fade everything else.
- **Click** a person: side panel with photo, name, headline, companies (with roles and
  years), who hired them, who they hired, co-founders, LinkedIn button.
- **Click** a company bubble: side panel listing founders, alumni, and spin-outs.
- **Search**: type a name or company, the graph flies to it.
- **"How are we connected?"**: pick two people, the shortest path lights up
  (e.g. Pablo Molina → hired by DrMike → hired by Marc Morin). Fun, and very shareable.
- Shareable URLs: `/p/<slug>` and `/c/<slug>` open the graph focused on that person or company.

**Alternative and complementary views** (suggestions; toggle in the header)

The bubble design works beautifully at 10–50 people. At several hundred, overlapping bubbles
get busy because people belong to several companies. We address this three ways:

1. **Bubbles on demand.** By default, draw bubbles only for the hovered/selected person's
   companies, or for the top N companies by size. A toggle shows all.
2. **Company lineage view ("family tree").** Companies are the nodes; an arrow X → Y means
   someone from X founded Y. Sized by number of people. This is the clearest picture of how
   Waterloo's ecosystem spawned itself (PixStream → VideoLocus, Aeryon → Clearpath, Avidbots).
3. **Timeline view (later).** Horizontal time axis, each person a lane, company tenures as
   bars. Good for telling the story chronologically.

Recommendation: ship the **people graph with on-demand bubbles** first, add the **company
lineage view** right after (it is cheap once the data exists), and treat the timeline as a
stretch goal.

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

### 4.3 Sign-in and accounts

- **Passwordless email link** sign-in (Firebase Auth). Members type their email, click the
  link we send. No passwords to manage. Optional: "Sign in with Google" for members whose
  login email is a Google account.
- Only emails that belong to an approved member can sign in. Anyone else gets "this site is
  invitation-only" and a link to `/join`.
- A member can change their login email (with confirmation to both addresses).

### 4.4 Profile editing (members)

- Name, headline (one line), photo, LinkedIn URL, location (optional), public/private toggle
  for photo.
- **My companies**: add a company (pick existing or create), role (founder/employee), years,
  title.
- **People I hired**: pick a person (existing member, unclaimed profile, or add new by name
  + LinkedIn URL), at which company, year.
- **People who hired me**: same, reversed.
- **My co-founders**: implied by founder roles; shown and editable from the company page.
- Live preview of how they appear on the graph.

Members can also edit **unclaimed profiles they created**, and **company pages** where they
are a founder. Admins can edit anything.

### 4.5 Member directory

Members-only page: searchable list/grid of members with photo, name, companies, LinkedIn
link, **email address** (mailto), and "member since". Export to CSV for admins only.

### 4.6 Message board

One shared, members-only board.

- Threads with a title and body (Markdown, links auto-linked, optional image).
- Replies, flat (one level), newest activity first.
- Reactions (+1) to keep noise down.
- Edit/delete own posts; admins can hide anything.
- Notifications: per-member choice of *every post*, *daily digest* (default), or *none*.
  Every email has a one-click unsubscribe.

### 4.7 Admin console

- Invitation queue (pending, vouched, approved, rejected) with one-click approve/reject.
- Merge duplicate people or companies.
- Resolve disputed links.
- Promote/demote admins, deactivate a member.
- Audit log of edits.

## 5. Photos and LinkedIn

LinkedIn does not allow scraping profile pages, and LinkedIn photo URLs are signed links that
expire, so we cannot reliably hot-link photos from a LinkedIn URL. Options:

1. **Member uploads a photo** (crop to circle in the browser, stored in Cloud Storage).
   Simple and reliable. **Recommended for v1.**
2. **"Import from LinkedIn" button** using *Sign In with LinkedIn using OpenID Connect*. It
   returns the member's own name, email, and photo with their consent (copied into our
   storage, because the URL expires). It does **not** return the public profile URL, so the
   member still pastes that. Requires a LinkedIn developer app. **Recommended for v2.**
3. Unclaimed profiles get an initials avatar until the person joins.

The LinkedIn **profile URL** is stored as entered, normalized
(`https://www.linkedin.com/in/<handle>`), and used as the natural unique key for a person, so
two members adding "Marc Morin" with the same URL become one node.

## 6. Privacy and trust

- Public data: name, photo, headline, LinkedIn URL, company roles, hire links.
- Members-only: email, message board, unconfirmed links, who-added-what.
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
- No multiple boards or channels.
- No job board, events, or investor features.
- No native mobile app (the site is responsive).
- No automated LinkedIn scraping.

## 8. Open questions for DrMike

| # | Question | Default if no answer |
|---|---|---|
| Q1 | Who counts as a "Waterloo founder"? Founded in Waterloo Region, or UW/WLU alumni founding anywhere, or worked at a Waterloo startup? | Founded or co-founded a tech company based in Waterloo Region |
| Q2 | Show unclaimed profiles (non-members) publicly? | Yes, as name + LinkedIn only, with a removal link |
| Q3 | Is one voucher's *yes* enough, or does an admin approve every request too? | Voucher yes + admin approve (switchable to auto-approve later) |
| Q4 | Can non-founders who were hired (e.g. early employees who never founded) appear? | Yes, as nodes, since they connect founders; only founders can become members |
| Q5 | Domain name? (e.g. waterloofounders.ca) | Use the free `waterloofounderweb.web.app` until a domain is bought |
| Q6 | Which address should emails come from? | `hello@<your domain>` once a domain exists |
| Q7 | Site name for the header? | "Waterloo Founder Web" |
