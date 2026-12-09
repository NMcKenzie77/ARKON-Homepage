# ARKON Homepage

Standalone public homepage for ARKON Systems.

## Purpose

This repo is for the public-facing ARKON homepage only. It is intentionally separate from the future ARKON app/backend/dashboard services.

## Direction

- Public marketing homepage first.
- Railway-ready deployment.
- Hostinger can stay as the domain/DNS manager and point the domain to Railway.
- Built around role-specific operational clarity, not AI-agent marketplace positioning.
- Dynamic feel comes from product-story motion: after-hours flow, role views, coverage lanes, dashboard proof, and scroll reveals.
- The real ARKON app, auth, customer data, dashboards, APIs, and database should remain separate services.

## File structure

```txt
ARKON-Homepage/
  index.html
  package.json
  railway.json
  server.js
  vite.config.js
  src/
    App.jsx
    data.js
    main.jsx
    styles.css
```

## Local setup

```bash
npm install
npm run dev
```

Open the local URL Vite prints in the terminal.

## Production build

```bash
npm run build
npm start
```

`npm start` serves the generated `dist/` folder using the included Node server.

## Railway deployment

Use these commands in Railway:

```txt
Build command: npm run build
Start command: npm start
```

The server reads Railway's `PORT` environment variable automatically.

## DNS plan

Hostinger should control DNS only:

```txt
arkonsystems.com      -> Railway homepage service
www.arkonsystems.com  -> Railway homepage service
app.arkonsystems.com  -> future ARKON app/dashboard service
```

## Current homepage concept

The homepage presents ARKON as the operating clarity layer for the business day:

> Your business runs better when everyone knows what needs their attention.

It avoids leading with AI/bot language and keeps the focus on customer memory, warm handoffs, role-specific views, and owner visibility.

## Native real-estate demo intake

The campaign hostname `demo.arkonsysai.com` is served by this ARKON-owned app. The root route renders `public/demo-landing.html`; `/sign-up-page` renders `public/demo-sign-up.html`. The page offers a free real-estate opportunity report covering quiet leads, unanswered calls, and appointment coordination. The form captures role and, for owners/managers, agent count, then forwards answers server-to-server to ARKON Sales CRM. It never calls Resend directly.

Configure these server-side Railway variables on the homepage service:

- `ARKON_SALESCRM_INTAKE_URL`: the HTTPS URL for the Sales CRM `/api/internal/demo-intake` endpoint.
- `ARKON_DEMO_INTAKE_SECRET`: a unique high-entropy secret shared with the Sales CRM service. Never put it in browser code or source control.

The Sales CRM service must have the same `ARKON_DEMO_INTAKE_SECRET`. Requests create or update a real-estate company lead and primary contact, preserve the prospect role, agency size, quiet-lead estimates, missed-call range, coordination time, and consent record in CRM activity notes, and send the internal alert through the ARKON Platform email service. The Sales CRM endpoint sends the prospect report and an internal action-plan brief through the ARKON Platform email service. The hostname must be attached to the production Railway homepage service and its DNS pointed to Railway before the native form is live.


The report form ends with an explicit completion screen. When the Sales CRM calendar is connected, the screen offers an optional 30-minute report-review booking, and the report email contains the same private, one-time booking link. Prospects can still receive and review the report without booking.
