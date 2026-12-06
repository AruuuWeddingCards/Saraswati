# SARASWATI Master Admin Panel

Standalone frontend prototype for the SARASWATI multi-school management SaaS.

## Open

Open `index.html` in a modern browser or use the project preview. No build step or backend is required.

## Prototype scope

- Master Admin interface only.
- Demo data is clearly labelled throughout the interface.
- Changes persist in browser `localStorage` under `saraswati-master-admin-demo-v1`.
- No authentication, database, payment processor, file upload, or WhatsApp connection is present.
- WhatsApp records are mock records only. A future integration should use the official Meta WhatsApp Business Platform API.

## Main interactions

- Sidebar routing for every Master Admin section.
- Add and edit school flow with validation and local persistence.
- Search, status filters, sortable school table, pagination, and horizontal table scrolling.
- School detail view and activate/pause/resume confirmation flow.
- Principal profiles with exactly one assigned school, activation, deactivation, and reset-request simulation.
- Plans and local demo pricing edits.
- Subscription due and expiring views, seven-day grace-period settings, and principal-only reminder simulation.
- Payment history with explicit manual demo verification; records are never treated as successful automatically.
- WhatsApp usage, logs, failed-message view, status detail modal, and estimated cost summary.
- Notifications, issue tracker, monitoring, local audit log, settings, reset, and JSON snapshot export.
- Responsive mobile sidebar and table overflow handling.

## Files

- `index.html` — document shell.
- `styles.css` — responsive visual system and components.
- `app.js` — routes, mock data, rendering, forms, and interactions.
