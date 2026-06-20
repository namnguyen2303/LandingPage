# ShopBasic — Landing Page

A single static HTML file: hero, email signup, "what's coming" preview.
No backend, no build step — just `index.html`. That makes it free and easy
to deploy almost anywhere.

## Before you deploy: the email signup

Right now, submitted emails are saved to the visitor's own browser
(`localStorage`) just so the form has something to do — **they are not sent
anywhere or visible to you.** To actually collect signups, swap the
`fetch`-free block in the `<script>` tag at the bottom of `index.html` for
a real signup endpoint. Easiest free options:

- **Formspree** (formspree.io) — free tier, gives you a form endpoint URL,
  emails land in your inbox. No backend needed.
- **Buttondown** or **Mailchimp** — proper email list tools, both have free
  embed/API options for a single signup field.

Look for this section near the bottom of `index.html` and replace it:
```js
// Store locally for now — swap this block for a real signup
// endpoint (Mailchimp, Buttondown, Formspree, your own API, etc.)
```

## Deploy for free (pick one)

### Option A — Cloudflare Pages (drag-and-drop, no account needed to try)
1. Go to https://pages.cloudflare.com
2. Sign up free (just an email)
3. "Create a project" → "Upload assets" → drag in this folder (or just `index.html`)
4. Done — you get a live `*.pages.dev` URL in under a minute
5. Optional: attach your own domain later, still free

### Option B — Netlify Drop (fastest, no signup required to preview)
1. Go to https://app.netlify.com/drop
2. Drag the `index.html` file (or the whole folder) onto the page
3. It deploys instantly to a `*.netlify.app` URL
4. Create a free account afterward if you want the link to stay permanent
   and be editable later

### Option C — GitHub Pages (best if you already use GitHub)
1. Create a new GitHub repo
2. Upload `index.html` to it
3. Repo Settings → Pages → set source to the `main` branch, root folder
4. Your site is live at `https://yourusername.github.io/reponame`

### Option D — Vercel
1. Go to https://vercel.com, sign up free
2. "Add New Project" → drag and drop this folder
3. Deployed instantly to a `*.vercel.app` URL

All four are genuinely free for a static page like this — no credit card
required for any of them at this scale.

## Using your own domain (optional, also free-to-cheap)
Any of the hosts above let you attach a custom domain for free — you only
pay for the domain itself (roughly $10–15/year from a registrar like
Namecheap or Cloudflare Registrar). Once you own the domain, go to your
chosen host's "Custom domain" settings and follow their DNS instructions.

## Local preview
Open `index.html` directly in a browser, or run a local server:
```
python3 -m http.server 8080
```
then visit `http://localhost:8080`.
