# iSchoolie — full product brief

> Demo mode was removed on 21 December 2026 ([NO_DEMO.md](NO_DEMO.md)): everyone signs in with WorkOS. Where this page mentions demo mode, it is history.

*Written 8 December 2026 from the code in this repository. Give this file to anyone (or any AI
agent) who needs to understand, extend or rebuild the product. Items marked **(proposed)** are
suggestions, not decisions the owner has made.*

---

## 1. The product in one paragraph

**iSchoolie** ("Learn. Teach. Connect. Grow.") is a social network for education. Students,
teachers, guardians and education institutions all use **one iSchoolie account**. The product
has two layers:

1. **The campus network** — an open, short-post social network (posts, replies, reposts, quote
   posts, polls, media, messages, lists, search) where people and institutions talk.
2. **Verified institutions** — schools, colleges, universities, coaching and training centres
   apply, get verified by the iSchoolie team, earn a verified badge and run a **private
   workspace** for their staff, academic structure, classes, students and guardians.

It runs on the web (responsive website) and as an Expo app for Android, iPhone and the browser.
The first market context is India (the code anticipates Aadhaar-based checks, kept switched off).

---

## 2. Problems it solves

| For | Problem today | What iSchoolie gives them |
|---|---|---|
| Students | Class news, school notices and friends are spread over WhatsApp groups, notice boards and general social apps | One place for campus conversation plus their school's official announcements and class resources |
| Teachers | No simple, school-approved channel to share resources with exactly their class | Classes assigned to them, resources and announcements scoped to those classes |
| Guardians | Hear about school life second-hand; no controlled view of their child's school information | A verified link to each child, showing only the categories they were granted |
| Institutions | Fake pages and impersonation; scattered tools for staff, rosters and communication | A verified identity and badge, and a workspace with roles, roster and communication |
| Everyone | General social networks aren't built for minors and schools | Consent records, guardian rules, audit trail, strict access checks |

---

## 3. Who uses it

| Person | Can do |
|---|---|
| **Visitor (not signed in)** | Read the feed, posts, profiles, search and explore. Every action asks them to sign up. |
| **Member** | Everything in the campus network. Apply to create an institution, join one as staff, student or guardian. |
| **Student** | Join an institution by roster match, enrollment code or request (staff confirm). See their class, teachers, announcements and resources. Must agree to guardian links once 18 or older. |
| **Teacher** | Gets classes by **assignment**, not by role. Shares class resources and announcements. |
| **Institution staff** | One or more of 18 role templates (below). Permissions come only from roles. |
| **Guardian** | Linked to one or more children. Sees only the granted categories: class and teachers, announcements, learning resources. |
| **iSchoolie reviewer / admin** | Reviews institution applications in the verification center. Admins can suspend, reinstate and revoke institutions. Granted only from the command line (`npm run platform:grant`). |

### Institution role templates (18)

Owner, Principal / head of institution, Academic director, Department head, Registrar,
Admissions officer, Student welfare officer, Class teacher, Subject teacher, Examination officer,
Attendance coordinator, Timetable coordinator, Finance officer, Accounts clerk, Librarian,
Transport coordinator, Hostel administrator, Support staff.

Roles for modules that don't exist yet (exams, attendance, timetable, finance, library,
transport, hostel) carry **no permissions** until those modules are built.

### Institution permissions

`profile.update`, `members.read`, `members.invite`, `members.approve`, `members.revoke`,
`roles.manage`, `structure.manage`, `classes.read`, `classes.create`, `classes.update`,
`classes.assign_teacher`, `students.read`, `students.manage`, `students.verify_enrollment`,
`guardians.review`, `announcements.publish`, `audit.read` (all prefixed `institution.`).

Rules: only owners grant roles with institution-wide access; nobody changes their own
membership; one owner always remains; a suspended institution is read-only for staff and paused
for students and guardians; a revoked one is closed.

### Institution types

School, College, University, Coaching, Training, Other.

---

## 4. Feature set — campus network

### Posting
- Posts up to 280 weighted characters (twitter-text rules), threads, replies, quote posts, reposts.
- Reply audience chosen by the author and enforced on the server.
- Photos and videos with alt text, upload progress, cancel and retry; video poster frames.
- Polls (one vote per person, closed polls, author can't vote).
- GIF picker (bundled, labelled set) and full emoji picker with search and recents.
- Link preview cards (fetched safely; can't reach internal addresses).
- Drafts with autosave and reload recovery; scheduled posts with time zones, reschedule, cancel.
- Pin a post to the profile, delete own posts.

### Reading and discovery
- Home feed with **For you** and **Latest**.
- Explore, topics (follow a topic), who to follow.
- Search and advanced search (indexed, trigram), saved and recent searches.
- Lists (create, members, followers, pin), moments (curated collections), bookmarks.
- Photo and video viewers; post pages with likes, reposts, quotes and hidden replies.

### People
- Profiles with Posts, Replies, Media and Likes tabs; followers and following.
- Follow and unfollow; **protected accounts** with follow requests (accept, reject, cancel).
- Post alerts (bell) for people you follow.
- Verified badge on official institution accounts and in search.

### Messages
- Direct and group conversations, message requests, reactions, read state, delete for me.
- Share a post into a conversation; shared media per conversation.
- Live delivery and unread badges (Ably in production; database notifications locally;
  polling fallback). Events carry ids only, never content.

### Notifications
- In-app notifications and mentions, live badges.
- **Not built:** push and email delivery (needs a provider).

### Safety and control
- Block, mute, muted words with scope and duration.
- Hide replies to your posts, mute a conversation.
- Report with category and details (stored; no staffed moderation workflow yet).
- Choose who can message you.

### Settings
- Profile, account, password and linked sign-in methods.
- Display (theme), accessibility, media autoplay, content, notifications, privacy and safety,
  your data, blocked and muted accounts, muted words, keyboard shortcuts.

### Demo mode
- No sign-in. Every visitor gets a private copy of a fictional campus (people, posts, media),
  kept 7 days by default. Everything works and nothing touches real data.

---

## 5. Feature set — verified institutions

### Journey
1. **Apply** — details and evidence; duplicate checks; ownership requests for existing pages;
   correct and resubmit when changes are requested.
2. **Verify** — iSchoolie reviewers decide in the verification center (approve, request
   changes, reject). Suspend, reinstate, revoke. Every decision is recorded.
3. **Set up** — academic years, terms, departments, programs, subjects, class sections
   (e.g. "Grade 10 – A"), teacher assignments.
4. **Staff** — invitations (by username or code), join requests, roles, expiry, suspension,
   removal; workspace switching for people in several institutions.
5. **Students** — roster records, import, transfers, enrollment codes, enrollment requests and
   claims. A student account is linked to a roster record only after staff confirm, and the
   method of verification is recorded.
6. **Guardians** — a link needs an account, a confirmed contact, a relationship checked by staff
   and consent. Data categories are chosen per link. Several children per guardian. Consent
   given and withdrawn is logged and can't be edited.
7. **Communicate** — announcements, class resources (private files), alerts, activity log.

### Status

| Feature | Status |
|---|---|
| Directory, search, filters, public pages, verified badge | Built |
| Applications, evidence, verification center, suspension, reinstatement, revocation | Built |
| Workspace navigation and switching; staff invitations, roles, expiry, removal | Built |
| Academic structure, classes, teacher assignments | Built |
| Roster, import, transfers, enrollment codes and review | Built |
| Student and guardian workspaces, several children, consent | Built |
| Announcements, class resources, alerts, activity log | Built |
| Guardian contact check | Partial — confirmed sign-in email or staff call-back; no SMS codes |
| Invitations | Partial — by username or code; no email delivery |
| Appeals | Partial — correct and resubmit; no separate appeal reviewer |
| Department heads limited to their department | Partial — they see all classes |
| Professional credential checks, public staff directory, public events | Not built |
| Second reviewer for high-risk decisions; automatic deletion of old evidence | Not built (needs policy) |
| Aadhaar Secure QR | Off, no code (needs UIDAI, legal and privacy approval) |
| Admissions, attendance, timetable, exams, fees, library, transport, hostel | Not built, not shown |

---

## 6. Accounts and sign-in

- **WorkOS AuthKit** owns identity: email + password (with emailed verification code), Google,
  GitHub, forgot / reset / change password. WorkOS proves who someone is and nothing more;
  memberships and roles live only in iSchoolie's database.
- **Onboarding**: new accounts choose a @username (4–15 letters, numbers, underscores; app page
  names are reserved) before using the network.
- **Apps** (phone and Expo web) sign in through the website: the app opens `/auth/app` with a
  PKCE challenge, the person confirms the account, the app gets a one-time code (5 minutes) and
  swaps it for a session token. Only token hashes are stored.
- **Session lifetimes**: website — WorkOS session cookie; phones — 60 days unused; browsers
  (Expo web) — 7 days unused, 30 days at most. Ending: sign-out, password reset or WorkOS
  logout, suspended profile.
- **Today**: sign-in runs on the WorkOS **staging** environment. Production keys are a launch item.

---

## 7. Data, privacy and safety rules (must keep)

1. One database (PostgreSQL) is the only source of truth for memberships, roles and school data.
2. Access is worked out from current rows on **every request**; suspending, revoking or
   expiring takes effect on the next request. Private school data isn't kept in the browser
   after leaving a screen.
3. The database enforces key rules too: no records attached across institutions; an approved
   enrollment must say how the student was verified; a guardian link can't be active without
   account, confirmed contact, validated relationship and consent.
4. Audit events, consent events and verification history are **append-only** (a trigger rejects
   edits).
5. Guardians see only the linked child and granted categories; students 18+ (or with no birth
   date recorded) must agree.
6. Private files (verification evidence, class resources) are served only by a permission-checked
   route, never public URLs.
7. Uploaded images are re-encoded (metadata such as location removed) and content-sniffed.
8. Every write is CSRF-protected (or bearer-token only); inputs validated with zod; rate limits
   on sign-in, posting, uploads and institution actions; idempotent posting and messaging.
9. Content-Security-Policy on the website and the Expo web app.
10. Realtime events carry ids only; clients re-fetch through the authorized API.

---

## 8. Where it runs today

| Surface | Address | Code | Hosting |
|---|---|---|---|
| Website + server (API, sign-in, jobs) | https://ischooliev21.vercel.app | `web/` (Next.js) | Vercel (Root Directory `web`) |
| Expo web app | https://ischoolie.expo.app | `mobile/` | EAS Hosting |
| Phone app | Android / iPhone builds | `mobile/` | EAS Build + EAS Update (channels `preview`, `production`) |
| Database | Neon PostgreSQL | `web/prisma` (72 tables) | Neon, created through Vercel's integration |
| Accounts | WorkOS (staging) | `web/src/server/auth` | WorkOS |
| Live updates | Ably | `web/src/server/realtime.ts` | Ably |
| Code | `riyasstack/iSchoolie_v1.1` | — | GitHub, CI on every push |

All surfaces share one server and database, so data is always in sync.

---

## 9. Technology

- **Website and server**: Next.js 16 (App Router), React 19, TypeScript 6, Tailwind CSS 4, Radix
  UI, TanStack Query, zod, Prisma 7 with the pg adapter, sharp, twitter-text, Ably, WorkOS
  (`@workos-inc/authkit-nextjs`, `@workos-inc/node`).
- **Apps**: Expo SDK 58, React Native 0.88, React Native Web, Expo Router, TanStack Query,
  expo-secure-store, expo-image, expo-image-picker, expo-updates.
- **Data**: PostgreSQL 17 locally (embedded), Neon in production, `pg_trgm` search index; files
  stored in the database (`STORAGE_DRIVER=db`), S3 adapter available.
- **Testing**: Vitest (169 unit + integration tests), Testing Library, Playwright end-to-end;
  GitHub Actions runs lint, typecheck, tests against Postgres, Expo build, npm audit.
- **Size**: 88 website pages, 7 app screens, 161 API routes, 72 tables.

### Known platform limits
- EAS Hosting (Cloudflare Workers) **can't run the server**: it blocks WebAssembly, which Prisma
  needs, and can't run sharp. The server needs a Node host (Vercel today; `render.yaml` is ready
  for Render).
- The Expo web app calls the server on another address, so the server allows it by CORS
  (`APP_WEB_ORIGINS`) and the web app uses a bearer token.

---

## 10. Status and gaps

### Website: feature-complete for the campus network and institutions (see sections 4–5).

### Expo apps: 7 screens
Built: sign-in, feed (For you / Latest), post page with replies, compose (photos, replies,
polls), profile with follow, own profile with log out.
Missing in the apps (website has them): messages, notifications, search and explore, lists,
moments, topics, bookmarks page, drafts and scheduled posts, followers lists and profile tabs,
settings (17 pages), sign-up and onboarding screens, institutions and workspaces (11 pages).

### Launch blockers
1. WorkOS production environment (keys, redirect URIs, Google/GitHub credentials).
2. Own the database: copy it out of Vercel's Neon organization into iSchoolie's own Neon
   account; turn on point-in-time recovery and test a restore. Never uninstall the Neon
   integration in Vercel (that deletes the database).
3. Make the GitHub repository private; protect `main` (require the CI check).
4. Move Supabase-era accounts and data (rehearsed; see `docs/MIGRATION_RUNBOOK.md`).
5. Push and email delivery provider.
6. A staffed moderation workflow for reports.
7. Data processing agreements and a data-residency decision for student data (Neon, WorkOS,
   Ably, Vercel/Render, Expo); child-privacy compliance for the target countries.
8. App store listings and production builds.

---

## 11. Roadmap

**(proposed)** order, by what people use most:

| Phase | Goal | Contents |
|---|---|---|
| 0 | Launch-ready | Launch blockers 1–3 and 7; nonce-based CSP on the website |
| 1 | Accounts in the apps | Sign-up, onboarding (username), edit profile, account settings in Expo |
| 2 | Daily features in the apps | Notifications (with push), search and explore, messages with live updates, followers lists and profile tabs |
| 3 | Social parity | Bookmarks, lists, moments, topics, drafts, scheduled posts, remaining settings, desktop layout for the Expo web app |
| 4 | Institutions in the apps | Student, guardian, teacher and staff workspaces; institution admin screens |
| 5 | One frontend | Retire the Next.js pages; keep `web/` as the API server on a Node host (or move the API into Expo server routes self-hosted on Node) |
| 6 | School modules | Attendance, timetable, exams, fees, library, transport, hostel — each turning on its existing role template |

**(proposed)** success measures: verified institutions, weekly active students per institution,
share of guardians linked per enrolled student, posts and messages per active member, time from
application to verification.

---

## 12. Notes for an AI agent working on this repository

- **Layout**: `web/` = Next.js website and the only server (API in `web/src/server`, routes in
  `web/src/server/api/routes.ts` and `web/src/server/institutions/routes.ts`, screens in
  `web/src/features`, schema in `web/prisma/schema.prisma`). `mobile/` = Expo app (screens in
  `mobile/src/app`, API client in `mobile/src/lib/api.ts`, sign-in in `mobile/src/lib/session.tsx`).
  Shared types and text rules: `web/src/shared` (imported by the app as `@shared/*`).
- **Read first**: `README.md`, `web/README.md`, `mobile/README.md`, `docs/ARCHITECTURE.md`,
  `docs/INSTITUTIONS.md`, `docs/AUTH_INTEGRATION.md`, `docs/CHECKLIST.md`.
- **This Next.js version differs from older ones**: read
  `web/node_modules/next/dist/docs/` before changing Next.js code (see `web/AGENTS.md`).
- **Run locally**: `npm run db:start` and `npm run dev` in `web/`; `npm --prefix mobile start`
  (phone) or `npm --prefix mobile run web` (browser). Tests: `npm test` in `web/`.
- **Every change must keep**: the data and privacy rules in section 7; server-side permission
  checks (never trust the client); migrations that only add or are reversible; tests passing in CI.
- **New app screens** call the existing API with the bearer token; add server routes in `web/`
  when one is missing, with an integration test.
- **Publishing**: push to `main` deploys the server (Vercel applies migrations first). The Expo
  web app: `npm --prefix mobile run deploy:web`. Phone updates: `npm --prefix mobile run
  update:production -- --message "…"`; native changes need `npx eas-cli build`.
- **The custom Expo HTML shell** (`mobile/src/app/+html.tsx`) must keep rendering
  `useServerDocumentContext()` head and body nodes, and its CSP hash must match Expo Router's
  hydration line after upgrades.
- **The owner** prefers plain language, few top-level folders, and being asked before anything
  that deletes data or changes production accounts.

---

## 13. Glossary

| Term | Meaning |
|---|---|
| Workspace | The private area of a verified institution, or a member's student/guardian view of it |
| Demo workspace | A private, temporary copy of the fictional campus for one visitor |
| Live mode | The real shared network with WorkOS sign-in (`APP_MODE=live`) |
| Enrollment claim | A student asking to be linked to a roster record |
| Guardian link | A verified, consented connection between a guardian and one student |
| Scope (guardian) | A data category a guardian may see: class and teachers, announcements, learning resources |
| Platform grant | iSchoolie staff access (reviewer or admin) |
