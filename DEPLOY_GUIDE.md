# Saffron Court Demo — How to Get It Live

The whole site is **one file** (`index.html`). No database, no server, no monthly cost. Two ways to get a link you can send to prospects:

## Option 1 — Netlify Drop (5 minutes, free, recommended)

1. Go to **https://app.netlify.com/drop** (create a free account if asked)
2. Drag the `Demo Site` folder (or just `index.html` inside a folder) onto the page
3. You instantly get a URL like `https://saffron-court-demo.netlify.app`
4. In Site settings → Domain management, click "Options → Edit site name" and set it to something clean, e.g. `saffroncourt-demo` → `https://saffroncourt-demo.netlify.app`

## Option 2 — Your own subdomain (looks best in outreach emails)

`https://demo.integratingsolutions.org` beats any free URL for credibility.

1. Do Option 1 first
2. In Netlify: Domain management → Add a domain → enter `demo.integratingsolutions.org`
3. In your DNS (wherever integratingsolutions.org is registered), add a **CNAME** record:
   - Name/Host: `demo`
   - Value: your-site-name.netlify.app
4. Wait ~15 minutes. HTTPS is automatic.

## Using it in outreach

Suggested email line (restaurant/takeaway prospects):

> "We built a working demo of what your website could do — the chat books real tables, and you can hear how it answers the phone. Have a 2-minute play: [link]. If you'd like the same for [Business], the audit that starts it is free."

For non-restaurant prospects, send them straight to the explainer with `#` link → tell them to click **"How this site works"** in the top-right.

## Notes

- Every "order", "booking" and chat conversation is simulated in the page — nothing is stored, nothing sends, and the checkout says so in small print.
- The phone number (0151 496 0872) is an Ofcom-reserved fictional number — it can't reach a real person.
- The **Book a free audit** buttons open an email to stephenmallettlfc@gmail.com with a pre-filled subject, so you can track which leads came from the demo.
- To reuse the logo elsewhere, `is-logo.svg` is the full lockup (mark + wordmark).
