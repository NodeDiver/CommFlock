# CommFlock - Developer Guide

Multi-tenant community platform with events, polls, badges, and leaderboards. Lightning-first (simulated in v1), internationalized (EN/ES), multi-tenant by slug.

**Stack:** Next.js 15, Prisma, PostgreSQL, shadcn/ui, Auth.js, next-intl
**Status:** Phase 1 MVP complete

---

## Architecture

**Frontend:** Next.js 15 (App Router), React 18, TypeScript, Tailwind 4, shadcn/ui, next-intl, react-hook-form + Zod
**Backend:** Next.js API Routes, Auth.js, Prisma 6, PostgreSQL/SQLite
**Deploy:** Netlify + Neon PostgreSQL

### Key Directories

```
src/app/[locale]/[slug]/     # Multi-tenant community pages
src/app/api/communities/     # Community/event/poll APIs
src/lib/                     # auth.ts, db.ts, validators.ts
src/messages/                # en.json, es.json
prisma/schema.prisma         # Database schema
```

### Key Patterns

**Multi-tenancy:** `/[locale]/[slug]/*` routes, middleware redirects `/slug` → `/en/slug`
**i18n:** Locale-prefixed routes (`/en/*`, `/es/*`), default Spanish, next-intl for translations
**Auth:** Username-based (no passwords), auto-creates users, JWT sessions (src/lib/auth.ts:26-33)
**Data:** Server Components + Prisma for reads, API routes for mutations

---

## Development

### Setup

```bash
npm install
cp env.example .env  # Set DATABASE_URL, NEXTAUTH_URL, NEXTAUTH_SECRET
npm run db:generate && npm run db:migrate && npm run seed
npm run dev
```

### Commands

```bash
npm run dev|build|lint
npm run db:migrate|db:generate|prisma:studio|seed
```

### Debugging

**Database:** Run `npm run db:generate`, verify DATABASE_URL, use `npm run prisma:studio`
**i18n:** Ensure locale in URL (`/en/*`), check message keys, clear `.next` cache
**Auth:** Verify NEXTAUTH_URL/SECRET, check cookies in DevTools
**Build:** Clear `.next`, regenerate Prisma client, run `npx tsc --noEmit`

---

## Key Files

**Core:**

- Auth: `src/lib/auth.ts`, `src/app/api/auth/[...nextauth]/route.ts`
- DB: `src/lib/db.ts`, `prisma/schema.prisma`
- Validation: `src/lib/validators.ts`
- Middleware: `src/middleware.ts` (locale routing)

**Pages:**

- Community: `src/app/[locale]/[slug]/page.tsx`
- Admin: `src/app/[locale]/[slug]/admin/page.tsx`
- Events/Polls: `src/app/[locale]/[slug]/{events,polls}/[id]/page.tsx`

**APIs:**

- Communities: `src/app/api/communities/**/*.ts`
- Payments: `src/app/api/payments/simulate/route.ts`

## Environment Variables

```env
DATABASE_URL=              # Pooled connection
DIRECT_URL=                # Direct connection (PostgreSQL only)
NEXTAUTH_URL=              # App URL
NEXTAUTH_SECRET=           # JWT secret
```

---

## API Routes

**Auth:** `/api/auth/[...nextauth]` (NextAuth), `/api/auth/session`
**Communities:** POST `/api/communities` (create), GET/POST `/api/communities/[slug]` (details/join)
**Events:** POST `/api/communities/[slug]/events` (create), POST `.../events/[id]/register`
**Polls:** POST `/api/communities/[slug]/polls` (create), POST `.../polls/[id]/vote`
**Payments:** POST `/api/payments/simulate` (simulated Lightning)
**Health:** GET `/api/health`

See `src/lib/validators.ts` for request schemas.

---

## Database Schema

**User:** id, username (unique), email, lightningAddress, nostrPubkey
**Community:** id, slug (unique), name, isPublic, joinPolicy, owner
**CommunityMember:** userId+communityId (composite key), role, status, points
**Event:** title, startsAt/endsAt, capacity, priceSats, status, minQuorum
**Poll:** question, options (JSON), endsAt, visibleVotes
**Payment:** amountSats, status, communityId/eventId

**Enums:** MemberRole (OWNER/ADMIN/MEMBER), MemberStatus (PENDING/APPROVED/REJECTED/LEFT), CommunityJoinPolicy (AUTO_JOIN/APPROVAL_REQUIRED/CLOSED), EventStatus (DRAFT/OPEN/CONFIRMED/CANCELLED/EXPIRED), PaymentStatus (PENDING/PAID_SIMULATED/REFUNDED/CANCELLED)

---

## Code Style

**TypeScript:** Strict mode, prefer inference, Zod schemas, `type X = z.infer<typeof xSchema>`
**React:** Server Components by default, `'use client'` only when needed, `await params` in pages (Next.js 15)
**Naming:** Components=PascalCase, files=kebab-case, DB models=PascalCase, DB fields=camelCase
**Git:** Conventional commits (`feat:`, `fix:`), feature branches, small PRs

---

## Known Issues

**Security (High Priority):**

1. Auth too permissive: auto-creates users without verification (src/lib/auth.ts:26-33)
2. Missing CSRF protection on API routes
3. No input sanitization for XSS
4. Audit API routes for proper authorization checks

**Functionality:** 5. Payments simulated only (Phase 2: NWC integration) 6. No email notifications (Phase 2: SendGrid/Resend) 7. No media uploads (Phase 2: S3/Cloudinary) 8. Manual translation loading workaround (src/app/[locale]/(public)/page.tsx:16)

**Development:** 9. No automated tests 10. No CI/CD pipeline 11. Inconsistent error handling across APIs

**Performance:** 12. Excessive animations on landing page 13. No caching strategy (consider React Query/SWR)

---

## Phase 2 Roadmap

**Lightning:** NWC integration, invoice generation, automatic refunds
**Security:** OAuth, Nostr auth (NIP-07), email verification, rate limiting, CSRF protection
**Features:** Email/push notifications, media uploads, rich text, comments, DMs, moderation tools
**Analytics:** Community/event dashboards, user activity tracking
**DevEx:** Test suite, CI/CD, monitoring (Sentry), API docs (OpenAPI), Storybook
**Performance:** React Query, ISR, CDN, query optimization

---

**Last Updated:** 2025-10-05 | **Version:** 1.0 (Phase 1 MVP)
