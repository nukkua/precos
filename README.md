# PRE-COS — Pre-military service management system

> Web platform built for **Bolivia's Ministry of Defense** to manage pre-military service registration: citizens check whether they've been invited using their ID number, and staff distribute enrollment quotas across divisions, recruitment centers and schools, and generate official invitation letters as PDFs.


## The problem

Every year, the Ministry assigns a limited number of pre-military service spots (*cupos*) across the country. Distributing those quotas, from the national total down to each school, and notifying selected students used to involve a lot of manual work. PRE-COS gives staff one place to do the distribution and lets citizens check their own status online.

## Features

### Public: citizen lookup (`/premilitares`)
- Citizens enter their ID number (CI) and instantly see whether they were invited to pre-military service.

### Staff dashboard (`/admin`, authenticated)
Quotas flow down a hierarchy, one step per screen:

1. **Opening (*Apertura*):** open a new enrollment year (*gestión*) with its total quota.
2. **Divisions:** split the national quota across military divisions, with progress indicators.
3. **Recruitment centers:** assign each division's quota to its recruitment centers.
4. **Schools (*Unidades Educativas*):** assign quotas to schools, then confirm the final allocation per center.
5. **Reports:** filter and search invited students by recruitment center and **export official PDF documents**: individual invitation letters with official reference numbers, and per-school summary tables.

### UX details
- Search and filters on every list, loading skeletons, and empty and error states
- Toast notifications and success/error modals
- Custom 404 page

## Tech stack

| Area | Tools |
|---|---|
| Framework | **Next.js 15** (App Router, Server Actions), **React 19** |
| Language | **TypeScript** |
| State | **Zustand**, with one store per domain behind React context providers |
| Styling | **Tailwind CSS** |
| PDF generation | jsPDF + jspdf-autotable |
| UI extras | Sonner (toasts), GSAP (animations) |
| Runtime | Bun |

## Architecture highlights

- **Auth with Server Actions:** the login form posts to a Server Action that validates input, calls the API and stores the access token in an **`httpOnly`, `secure`, `sameSite=lax` cookie**. The token is never exposed to client-side JavaScript.
- **Data Access Layer (`auth/dal.ts`):** protected routes check the session on the server and redirect to `/auth/login` when there isn't one.
- **Per-domain stores:** each admin section (opening, divisions, centers, schools, reports) has its own Zustand store, so state stays local and predictable.
- **Typed API layer:** every backend call lives in `services/`, with shared types in `interfaces/`.

## Project structure

```
app/            # Routes: /premilitares, /auth/login, /admin/*, /reportes
actions/        # Server Actions (login, logout)
auth/           # Session cookie handling + data access layer
components/     # UI, grouped by feature (admin/*, reportes/*)
services/       # REST API calls
store/          # Zustand stores per domain
providers/      # Store providers
interfaces/     # TypeScript types
pages/          # Page-level view components (skeleton, empty, error states)
```

## Running locally

Needs the PRE-COS REST API running (not included in this repo).

```bash
bun install
# point services/ip.ts to your API host (API is served at http://<host>:8000/api)
bun dev
```

## My role

**Sole developer.** I designed and built PRE-COS from scratch:

- Architecture and project setup (Next.js App Router, TypeScript, Zustand, Tailwind)
- Public citizen lookup by ID number
- The full staff dashboard: quota distribution across divisions, recruitment centers and schools, plus confirmation
- Authentication with Server Actions and `httpOnly` session cookies
- Reports module with official PDF invitation letters and summary tables
- The REST API that powers it (kept in a separate repository)

## Author

**Marco Antonio Justiniano** · [GitHub](https://github.com/nukkua)
