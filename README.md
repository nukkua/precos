# PRE-COS — Pre-military service management system

> Web platform built for **Bolivia's Ministry of Defense** to manage pre-military service registration: citizens check whether they've been invited using their ID number, and staff distribute enrollment quotas across divisions, recruitment centers and schools, and generate official invitation letters as PDFs.

[![PRE-COS demo](doc/demo.gif)](doc/demo.mp4)

*Watch the 75-second demo: citizen lookup, staff quota allocation, and invitation PDF export.*

### Admin walkthrough

[![PRE-COS administrator quota allocation walkthrough](doc/admin-demo.gif)](doc/admin-demo.mp4)

*Follow an administrator from opening an enrollment cycle to saving school quotas and checking the results.*

## The problem

Every year, the Ministry assigns a limited number of pre-military service spots (*cupos*) across the country. Distributing those quotas, from the national total down to each school, and notifying selected students used to involve a lot of manual work. PRE-COS gives staff one place to do the distribution and lets citizens check their own status online.

## Features

### Public: citizen lookup (`/premilitares`)
- Citizens enter their ID number (CI) to check whether they were invited to pre-military service.

### Staff dashboard (`/admin`, authenticated)
Quotas flow down a hierarchy, one step per screen:

1. **Opening (*Apertura*):** open a new enrollment year (*gestión*) with its total quota.
2. **Divisions:** split the national quota across military divisions, with progress indicators.
3. **Recruitment centers:** assign each division's quota to its recruitment centers.
4. **Schools (*Unidades Educativas*, part 1):** link schools to recruitment centers.
5. **Schools (*Unidades Educativas*, part 2):** confirm and submit school quotas, and request invitation reference numbers.

### Staff reports (`/reportes`, authenticated)
- Select a recruitment center and **export PDFs**: a batch of invitation letters (one page per student, with a reference number), a roster of invited students, and a summary of accepted students by school.

### UX details
- Search and filters on selected screens, loading indicators, and empty and error states
- Toast notifications and success/error modals
- Custom 404 page

## Tech stack

| Area | Tools |
|---|---|
| Framework | **Next.js 15** (App Router, Server Actions), **React 19** |
| Language | **TypeScript 5** |
| State | **Zustand 5**, with domain stores behind React context providers |
| Styling | **Tailwind CSS 3** |
| PDF generation | jsPDF + jspdf-autotable |
| UI extras | Sonner (toasts), GSAP (animations) |
| Package manager | Bun |

## Architecture highlights

- **Auth with Server Actions:** the login form posts to a Server Action that validates input, calls the API and stores the access token in an **`httpOnly`, `secure`, `sameSite=lax` cookie** that expires after two days. Some admin components receive the token as a prop to make API calls from the browser.
- **Data Access Layer (`auth/dal.ts`):** protected routes check for the session cookie on the server and redirect to `/auth/login` when it's missing.
- **Per-domain stores:** opening, divisions, recruitment centers and schools have their own Zustand stores. Reports reuse those stores.
- **API layer:** backend calls live in `services/`, with shared types in `interfaces/`.

## Project structure

```
app/            # Routes: /premilitares, /auth/login, /admin/*, /reportes
actions/        # Server Actions (login, logout)
auth/           # Session cookie handling + data access layer
components/     # UI, grouped by feature (admin/*, reportes/*)
services/       # REST API calls
store/          # Zustand stores
providers/      # Store providers
interfaces/     # TypeScript types
pages/          # Page-level views and shared empty/error states
icons/          # SVG icon components
public/         # Static assets
```

## Running locally

Install Bun and run the PRE-COS REST API separately (not included in this repo). Set the `ip` value in `services/ip.ts` to your API hostname or IP address. `services/url.ts` builds the base URL as `http://<host>:8000/api`; the API must be reachable from both Next.js and your browser.

```bash
bun install
bun dev
```

Open `http://localhost:3000/premilitares` for citizen lookup or `http://localhost:3000/auth/login` to sign in with a staff account from the API.

- `bun dev` — start the development server with Turbopack
- `bun run build` — build for production
- `bun run start` — serve the production build
- `bun run lint` — run Next.js lint checks

## My role

**Sole developer.** I designed and built PRE-COS from scratch:

- Architecture and project setup (Next.js App Router, TypeScript, Zustand, Tailwind)
- Public citizen lookup by ID number
- The full staff dashboard: quota distribution across divisions, recruitment centers and schools, plus confirmation
- Authentication with Server Actions and `httpOnly` session cookies
- Reports module with PDF invitation letters, invited-student rosters and school summaries
- The REST API that powers it (kept in a separate repository)

## Author

**Marco Antonio Justiniano** · [GitHub](https://github.com/nukkua)
