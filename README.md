# Contractor Estimator — Onsite Bill Website

A fast, responsive, offline-capable billing, measurement, and A4 PDF estimation tool for POP, gypsum false ceiling, and interior contractors — with **free-for-life hosting (GitHub Pages)** and **free-for-life live cloud sync (Supabase Mumbai `ap-south-1`)**.

## Live App
Once GitHub Pages is enabled, your app is served at:
`https://krishna-i6174.github.io/Onsite---Bill-Website-/`

## Features
- **Exact Feet-Inch Calculator**: Enter `27 4 x 9 0`, `27'4" × 9'0"`, `24+20+10`, or negative Repeat deductions; auto-formats dimensions and detects materials from the Particular master.
- **Room Pivot Summary & Final Bill**: Automatic material set sub-totals, custom rate tables per project (edits to Setup never alter past bills), extra charge lines, discount %, and grand total in ₹.
- **A4 Print / PDF Sheets**: Bill, Summary, Measurement sheet, and Rate Quotation with crisp `@media print` A4 formatting.
- **Mobile-First & Local UX**: Touch-friendly numeric keypad (`'` `"` `×` `+` `↵`), collapsible sidebar drawer on phones, project search, light/dark theme toggle, CSV export for Excel, WhatsApp bill share, and PWA home-screen install support.
- **Offline-Safe**: Local `localStorage` caching + dirty-edit queue so work done offline syncs automatically once internet returns.
- **JSON Backup & Restore**: Export/import all visible data anytime (great for keeping extra backups on Google Drive or your phone).

## Access Control & Privacy
Enforced server-side by **Supabase Auth + Postgres Row-Level Security (RLS)** and **bcrypt-hashed Secret PIN** verification:

1. **First User = Admin**:
   - The very first person to complete **First-Time Admin Setup** becomes the permanent **Admin** and receives a **Secret PIN** (4–8 digits, auto-generated or custom).
   - Only the Admin can edit business details, Particular master, and rate tables, rotate the Secret PIN, or toggle projects between **Private** and **Shared**.
   - Projects marked **Private** are strictly hidden from all other users at the database level.
2. **Other Users (Secret PIN)**:
   - Anyone joining with the **Secret PIN** (+ their Name, or optional Email & Password for multi-device login) gets a `member` account.
   - **Shared** past/ongoing projects are **view-only** for members.
   - Members can **create new projects** and **edit/delete their own** projects.
   - The Admin can view and edit **all** projects (including member-created projects).

## Free-For-Life Architecture
- **Hosting**: GitHub Pages (free forever for public repositories).
- **Cloud Database, Auth & Realtime**: Supabase Free Tier (`ap-south-1` Mumbai).
- **Anti-Pause Keep-Alive**: `.github/workflows/keepalive.yml` pings the lightweight health check endpoint every 5 days so the database stays active automatically.
- **Security**: Only the public `sb_publishable_` key is included in `index.html`. No secret or service-role key is ever exposed to the browser. The Secret PIN is stored strictly as a one-way bcrypt hash in an unexposed `private` schema, with IP rate-limiting on PIN attempts.
