# GenZe CRM — Mini CRM (Phase 1: Frontend)

A premium, lightweight CRM built for parlours, boutiques, schools, marts and
any small-to-medium service business. Phase 1 (this delivery) is a complete,
fully clickable frontend that runs entirely in the browser — no server
needed yet.

## Quick Start

1. Unzip the project.
2. Open `index.html` directly in your browser (or serve the folder with any
   static file server / Live Server extension).
3. Log in with the seeded Super Admin account:
   - **Email:** `genze.ai@outlook.com`
   - **Password:** `superadmin10`
4. Explore Dashboard → Customers → Employees → Roles & Permissions →
   Reports → Audit Logs → Settings.

All data is stored locally in your browser (`localStorage`) so you can add
customers, create employee accounts, change roles, generate reports, etc.,
and everything persists between visits — until Phase 2 connects it to a
real MSSQL database.

## What's included

| Area | Details |
|---|---|
| **Design** | Soft, premium, light theme — plum/violet primary, warm gold accent, Fraunces + Inter type pairing |
| **Auth** | Login page, session handling, logout |
| **Dashboard** | KPIs, recent customers, status breakdown, recent activity |
| **Customers** | Full CRUD, search, status filters, notes, spend tracking |
| **Employees** | Full CRUD (Admin/Super Admin only), role & department assignment, password reset |
| **Roles & Permissions** | Create/edit/delete roles, full permission matrix, department management |
| **Reports** | Customers / Revenue / Employees / Audit Logs reports, CSV download |
| **Audit Logs** | Every create/update/delete/login action is automatically logged and searchable |
| **Settings** | Profile editing, password change, business info (Super Admin) |
| **Footer** | "Powered by GenZe AI Solution" on every page |

## Project structure

```
mini-crm/
├── index.html              Login
├── dashboard.html
├── customers.html
├── employees.html
├── roles.html
├── reports.html
├── audit-logs.html
├── settings.html
├── assets/
│   ├── css/style.css       Design system
│   └── js/
│       ├── bridge.js       Data layer — swap this for real API calls in Phase 2
│       └── app.js          Shared sidebar/topbar/footer, toasts, modals
├── db/
│   ├── schema.sql          MSSQL schema
│   └── seed.sql            Default roles/permissions/departments + Super Admin
└── docs/
    └── BACKEND_INSTRUCTIONS.md   Full Phase 2 (Node.js backend) build guide
```

## Roles included out of the box

- **Super Admin** — full unrestricted access, including creating other admins
- **Admin** — full operational access
- **Manager** — day-to-day operations for a branch/department
- **Agent** — front-line staff, handles customers
- **Viewer** — read-only, for auditors/trainees

Super Admin (and Admin) can create new roles, edit permissions per role, and
assign any employee to any role/department from the **Employees** and
**Roles & Permissions** pages.

## Next steps

- **Phase 2:** Build the Node.js + Express backend and connect it to the
  MSSQL database (`db/schema.sql`, `db/seed.sql`). Full instructions in
  `docs/BACKEND_INSTRUCTIONS.md`.
- **Phase 3:** Optional — bookings/calendar, invoicing, multi-branch, mobile app.

---
Powered by **GenZe AI Solution**
