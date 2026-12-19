# Setup: what DrMike needs to do

Everything here happens in web consoles you are signed in to. Nothing needs to be installed
on your computer: the one command-line step runs in **Google Cloud Shell** in your browser.

Do sections A–F now (about 45 minutes). Sections G–I can wait until the phase that needs them.

When you finish, paste the outputs listed in the **"Send back"** boxes into the project
thread. None of them are secrets.

---

## A. Turn on billing (needed for Cloud Functions)

1. Open <https://console.cloud.google.com/billing/linkedaccount?project=waterloofounderweb>.
2. If the project shows "This project has no billing account", click **Link a billing
   account** and pick or create one (credit card required).
3. Recommended: set a safety budget. Go to **Billing → Budgets & alerts → Create budget**,
   scope it to project `waterloofounderweb`, amount **$25/month**, alerts at 50%, 90%, 100%.
   (Expected spend is a few dollars a month at most.)

## B. Add Firebase to the existing Google Cloud project

1. Open <https://console.firebase.google.com/>.
2. Click **Create a project** (or **Add project**). On the first screen, choose the option to
   **add Firebase to an existing Google Cloud project** and select **waterloofounderweb**.
   Do *not* create a brand-new project with a similar name.
3. Google Analytics: **off** is fine (we can add it later).
4. When asked for a plan, confirm the **Blaze (pay as you go)** plan using the billing account
   from step A.

## C. Create the database (Firestore)

1. In the Firebase console, left menu **Build → Firestore Database → Create database**.
2. Edition: **Standard**.
3. Database ID: leave as `(default)`.
4. Location: **northamerica-northeast2 (Toronto)**. If it is not offered, pick
   **northamerica-northeast1 (Montréal)**. *This cannot be changed later.*
5. Start in **production mode** (locked down; our rules will open what's needed).

## D. Create file storage (for profile photos)

1. **Build → Storage → Get started**.
2. Same location as Firestore if offered.
3. Start in **production mode**.

## E. Turn on email-link sign-in

1. **Build → Authentication → Get started**.
2. **Sign-in method** tab → **Email/Password** → turn on **Enable**, and also turn on
   **Email link (passwordless sign-in)** → **Save**.
3. Optional now, recommended: also enable **Google** as a provider (lets members with Gmail
   sign in with one click). Set the support email to your address.

## F. Register the web app and send back its config

1. Click the gear icon → **Project settings** → **General** tab → **Your apps** →
   click the **Web** icon (`</>`).
2. App nickname: `web`. **Check** "Also set up Firebase Hosting for this app". Click
   **Register app**.
3. It shows a `firebaseConfig = { apiKey: ..., authDomain: ..., projectId: ..., ... }` block.
   Skip the "install SDK" and "deploy" steps (Claude will do those); just click through.

> **Send back:** the whole `firebaseConfig` block.
> (These values are public by design; they ship in every Firebase web page. Security comes
> from the rules, not from hiding this.)

## G. Let GitHub deploy to Google Cloud (one script in Cloud Shell)

This creates a deploy-only service account and lets **only** the GitHub repository
`DrMikeP/WaterlooFounderWeb` use it, without any password or key file stored in GitHub
(this is called Workload Identity Federation).

1. Open <https://console.cloud.google.com/?project=waterloofounderweb> and click the
   **Activate Cloud Shell** icon (`>_`, top right). A terminal opens at the bottom.
2. After the planning pull request is merged, paste this line and press Enter:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/DrMikeP/WaterlooFounderWeb/main/scripts/gcp/bootstrap-github-deploy.sh | bash
   ```

   (If you'd rather not pipe a script from the internet, open
   [scripts/gcp/bootstrap-github-deploy.sh](../scripts/gcp/bootstrap-github-deploy.sh) on
   GitHub, copy the whole file, paste it into Cloud Shell, and press Enter.)
3. If Cloud Shell asks to **Authorize**, click Authorize. The script takes 2–3 minutes and is
   safe to run twice.

> **Send back:** the two lines it prints at the end (`GCP_WIF_PROVIDER=...` and
> `GCP_DEPLOY_SA=...`). Claude will add them to the GitHub repository settings.

---

## Later steps (Claude will ask when we get there)

### H. Email sending (Phase 5)

1. Decide on a domain (see open question Q5 in PRODUCT_SPEC.md). Buying one through
   Squarespace Domains, Cloudflare, or any registrar is fine (~$15–25/year for a `.ca`).
2. Create a free account at <https://resend.com>, **Domains → Add domain**, and add the DNS
   records it shows at your registrar.
3. **API Keys → Create API key** (permission: Sending access). Do **not** paste the key in
   chat. Instead store it in Google Secret Manager from Cloud Shell:

   ```bash
   printf '%s' 'PASTE_KEY_HERE' | gcloud secrets create RESEND_API_KEY \
     --project=waterloofounderweb --data-file=-
   ```

### I. Custom domain for the website (Phase 9)

1. Firebase console → **Hosting** → **Add custom domain** → enter the domain.
2. Add the DNS records it shows at your registrar. Certificates are automatic (can take a
   few hours).
3. **Authentication → Settings → Authorized domains → Add domain** with the same domain.

### J. Upgrade Auth to Identity Platform (Phase 3)

Needed so we can block sign-in for non-members at the door (a "blocking function").
Free for well over the number of members we expect.

1. **Authentication → Settings** tab → **Upgrade** to Firebase Authentication with
   Identity Platform → confirm.

### K. Bot protection for the join form (Phase 5)

1. Firebase console → **App Check** → register the web app with **reCAPTCHA Enterprise**.
   Claude will give exact values when we get there.

### L. Anthropic API key for Goose, the AI host (Phase 6b)

1. Create an account at <https://platform.claude.com> (the Claude Console; separate from a
   claude.ai subscription) and add a payment method.
2. **Settings → Limits**: set a monthly spend limit (e.g. $30).
3. **API Keys → Create key**, name it `waterloofounderweb-host`. Don't paste it in chat;
   store it from Cloud Shell:

   ```bash
   printf '%s' 'PASTE_KEY_HERE' | gcloud secrets create ANTHROPIC_API_KEY \
     --project=waterloofounderweb --data-file=-
   ```

### M. LinkedIn developer app for "Connect LinkedIn" (Phase 6b)

LinkedIn requires every app to be linked to a LinkedIn **Company Page**, so first:

1. On LinkedIn, **For Business → Create a Company Page** for Waterloo Roots (a basic page is
   fine; you can keep it minimal).
2. Go to <https://www.linkedin.com/developers/apps> → **Create app**. Name: *Waterloo Roots*.
   LinkedIn Page: the page from step 1. Add a logo. Accept the terms.
3. On the page you're asked to **verify** the app with the Company Page: send yourself the
   verification link and approve it as the page admin.
4. **Products** tab → request **Sign In with LinkedIn using OpenID Connect** (approved
   instantly).
5. **Auth** tab → **Authorized redirect URLs** → add the address Claude gives you (it will
   look like `https://waterloofounderweb.web.app/api/linkedin/callback`, plus the custom
   domain later).
6. Still on **Auth**: copy the **Client ID** and paste it in the thread (it's public). Store
   the **Client Secret** from Cloud Shell, not in chat:

   ```bash
   printf '%s' 'PASTE_SECRET_HERE' | gcloud secrets create LINKEDIN_CLIENT_SECRET \
     --project=waterloofounderweb --data-file=-
   ```

---

## What Claude can't do for you, and why

- **Billing, project ownership, and plan upgrades** need your Google account.
- **DNS records** need your domain registrar login.
- **API keys for paid services** should never pass through chat, so you store them directly
  in Secret Manager.

Everything else (code, rules, functions, CI, deploys, seed data) Claude does through the
GitHub repository.
