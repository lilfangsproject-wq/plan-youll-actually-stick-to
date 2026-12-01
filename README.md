# A Plan You'll Actually Stick To — sales page + client intake

Static site for the online PT coaching launch kit (A$119 one-off / A$199 per month). Hosted free on GitHub Pages at $0.

- Sales page: https://lilfangsproject-wq.github.io/plan-youll-actually-stick-to/
- Intake form: https://lilfangsproject-wq.github.io/plan-youll-actually-stick-to/intake.html

## Deliberate placeholders (all left unfilled on purpose)

| Placeholder | Where | What it means |
| --- | --- | --- |
| `BRAND_NAME` / `BRAND_MARK` | CONFIG block at the bottom of both HTML files | Brand — visible fallback is the literal placeholder text until the final brand is chosen. One edit per file, no hardcoded brand. |
| `#STRIPE-ONE-OFF-LINK` / `#STRIPE-MONTHLY-LINK` | pricing buttons in `index.html` | Stripe payment link placeholders. No live Stripe prices, products or payment links exist. When Stripe goes live, point the buttons at the real links **and** set each link's post-payment redirect to `/intake.html` so clients still complete the intake. |
| `BANK_NAME`, `BSB`, `ACCOUNT_NAME`, `ACCOUNT_NUMBER`, `PAYMENT_REFERENCE` | `BANK_DETAILS` in the CONFIG block of both files | Bank-transfer fallback. The site never displays them — it says payment details are emailed privately after booking. Do **not** put real account numbers on this public site. |
| `COACH_EMAIL = "newmy@mail.grokbot.com"` | CONFIG block of both files | Placeholder coach inbox (allowed). Used by the public "Email the coach" link and the intake auto-send. |

## Form endpoint status

The intake form auto-POSTs the formatted summary to **FormSubmit.co** (`https://formsubmit.co/ajax/newmy@mail.grokbot.com`, free, no signup).

- The **first** submission makes FormSubmit email an activation link to `newmy@mail.grokbot.com`.
- Someone with access to that inbox must click the activation link once. Until then, submissions still work via the "Email to Coach" mailto button (opens the client's mail app pre-filled), and the page tells the client auto-send isn't active yet.
- Never log or publish intake health answers — they only go to the coach inbox via FormSubmit.

## Updating

Edit the CONFIG block at the bottom of `index.html` and `intake.html` (brand, coach email, bank details). No build step — commit and GitHub Pages redeploys automatically.

Pricing stays A$119 one-off / A$199 per month. Australian English throughout.

## 29 Nov 2026 — UX / SEO / anti-spam improvements (draft PR, not yet merged)

Implemented on branch `improve/site-ux-seo-20261129`, no content or pricing changes:

- **SEO:** canonical URLs, Open Graph + Twitter card meta, `theme-color`, FAQPage JSON-LD (matches the on-page FAQ), `robots.txt`, `sitemap.xml`, `noindex` on the intake form (private client data entry shouldn't rank).
- **Mobile UX:** tap-friendly full-width CTAs and 44px+ touch targets on small screens.
- **Intake draft autosave:** answers persist in `localStorage` on this device only (no accounts, no analytics); a refresh no longer wipes the form. Draft shows a "restored" note, is cleared after a successful submit, and "Clear Form" also clears it deliberately.
- **Anti-spam honeypot:** hidden `_honey` field in the intake form — bots that fill it are silently discarded by FormSubmit; humans never see it.
- **404 page:** branded fallback with links back to the plan page and intake form.
- **Intake inputs:** `inputmode` attributes so mobile keyboards show the decimal/numeric pads.

All brand placeholders, Stripe links, bank fallback and the FormSubmit endpoint are unchanged.

