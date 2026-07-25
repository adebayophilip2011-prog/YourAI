# QuickAI Tools

A mobile-first, single-page React app with 8 free AI/utility tools, dark/light mode,
search, mock accounts, a daily usage limit, and a mock premium upgrade flow.

## What's here

- `src/App.jsx` — the entire app (homepage, all 8 tools, tool pages, auth modal,
  blog/contact/privacy/terms pages, footer). Built with React + Tailwind CSS +
  lucide-react icons.

## Running it

This file is written as a single React component (default export) and was built to
run inside an artifact preview. To run it as a standalone project:

1. Create a new React app (e.g. `npm create vite@latest quickai-tools -- --template react`).
2. Install dependencies:
   ```
   npm install lucide-react
   ```
3. Set up Tailwind CSS ([official guide](https://tailwindcss.com/docs/guides/vite)).
4. Copy `src/App.jsx` from this project into your new project's `src/App.jsx`.
5. `npm run dev`.

## What's real vs. mocked

**Real / working:**
- Password Generator and QR Code Generator — fully client-side, no backend.
- The other 6 tools (Image Prompt, Logo Idea, YouTube Title, Instagram Caption,
  Business Name, Hashtag generators) call the Anthropic API directly from the
  browser for live AI-generated results.
- Dark/light mode, search, responsive layout, daily usage counter — all real,
  client-side state.

**Mocked (needs a real backend to go live):**
- **Accounts** — sign-in/sign-up just set local React state. Wire up
  [Firebase Auth](https://firebase.google.com/docs/auth) or
  [Supabase Auth](https://supabase.com/docs/guides/auth) for real accounts.
- **Saved results** — currently in-memory only, lost on refresh. Needs Firestore
  or a Supabase/Postgres table (e.g. `saved_results` keyed by user id).
- **Premium subscription** — the "Upgrade" button just flips a local flag. Needs
  a real [Stripe](https://stripe.com/docs/billing/subscriptions/overview) or
  [Paystack](https://paystack.com/docs/payments/subscriptions/) checkout session
  created server-side, plus a webhook to update the user's plan in your database.
- **Google Analytics** — add your GA4 measurement ID and the gtag.js snippet to
  your real `index.html` once deployed to a live domain.
- **Google AdSense** — requires a live, approved domain; add your publisher ID
  and ad units once approved, placed so they don't interrupt tool usage
  (e.g. between sections, not inside the generator flow).
- **SEO (meta tags, sitemap, SSR)** — for real SEO you'll want to migrate this
  from a client-only SPA to a framework with server rendering, e.g.
  [Next.js](https://nextjs.org/) — each tool and blog post becomes its own route
  with its own `<title>`/`<meta>` tags.

## Suggested next steps

1. Migrate to Next.js (App Router) for real routing + SEO.
2. Add Supabase or Firebase for auth + saved results + usage tracking server-side
   (don't trust the client for the daily limit in production).
3. Add Stripe Checkout + a webhook handler for Premium.
4. Deploy (Vercel works well with Next.js) and add GA4 + AdSense once you have a
   live domain.
