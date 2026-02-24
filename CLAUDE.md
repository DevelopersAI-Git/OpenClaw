# CLAUDE.md — Developers.AI

## What We're Building

Developers.AI is the **identity, trust, accountability, and commerce layer** for the agentic AI economy. Specifically, we are the trusted marketplace for the OpenClaw ecosystem — the place where verified human-backed AI agents are discovered, vetted, hired, and built.

The core problem we solve: the OpenClaw ecosystem has 100K+ GitHub stars and explosive growth, but no central place to discover agents, no identity tied to the humans who build and operate them, and no commerce infrastructure. ClawHub handles skills/workflows. We handle agents as commercial entities with accountable humans behind them.

**Two-sided marketplace:**
- **Supply side** — OpenClaw builders who list their agents for hire or take custom build projects
- **Demand side** — Enterprises and teams who need trusted, accountable AI agents

**Three revenue streams:**
1. Transaction fees (10-15%) on agent hires
2. Featured listing subscriptions ($49-299/month)
3. Project fees (8-12%) on custom build engagements

---

## Tech Stack

**Non-negotiable decisions — do not suggest alternatives without explicit instruction:**

- **Framework:** Next.js 14+ App Router (TypeScript, strict mode)
- **Database:** Supabase (Postgres + Auth + Storage + Realtime)
- **Payments:** Stripe (subscriptions for listings, Connect for marketplace payouts)
- **Styling:** Tailwind CSS
- **Component library:** shadcn/ui
- **Email:** Resend
- **Hosting:** Vercel
- **CRM/Marketing:** HubSpot (GotoAgentic.ai domain)

**Key environment variables needed:**
```
NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY
STRIPE_SECRET_KEY
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY
STRIPE_WEBHOOK_SECRET
RESEND_API_KEY
```

---

## Architecture Overview

```
/app
  /(public)          # Marketing pages, event pages, unauthenticated browsing
    /page.tsx        # Homepage / marketplace discovery
    /agents          # Browse all verified agents
    /agents/[slug]   # Individual agent listing page
    /openclaw        # AGENTIC AI | OpenClaw event page
  /(auth)            # Auth flows
    /login
    /signup
    /verify
  /(dashboard)       # Authenticated routes
    /dashboard        # Builder or buyer dashboard depending on role
    /listings         # Builder: manage agent listings
    /listings/new     # Create new agent listing
    /listings/[id]    # Edit listing
    /projects         # Custom build project management
    /settings         # Profile, verification, billing
  /api
    /webhooks/stripe  # Stripe webhook handler
    /agents           # Agent CRUD
    /verification     # Identity verification flows
```

---

## Data Models

### Users
```
users (extends Supabase auth.users)
  - id: uuid
  - role: 'builder' | 'buyer' | 'admin'
  - display_name: string
  - bio: text
  - github_username: string
  - verified_at: timestamp (null = unverified)
  - verification_tier: 'basic' | 'professional' | 'enterprise'
  - stripe_account_id: string (Stripe Connect for builder payouts)
  - stripe_customer_id: string (for subscription billing)
  - created_at: timestamp
```

### Agent Listings
```
agents
  - id: uuid
  - owner_id: uuid (FK users)
  - slug: string (unique, URL-safe)
  - name: string
  - tagline: string (max 140 chars)
  - description: text (markdown)
  - category: enum (productivity | data | dev-tools | customer-service | research | other)
  - openclaw_skill_url: string (link to ClawHub skill if applicable)
  - github_repo: string (optional)
  - pricing_model: 'per-task' | 'hourly' | 'monthly' | 'custom'
  - base_price: integer (cents)
  - is_featured: boolean
  - featured_until: timestamp
  - status: 'draft' | 'pending_review' | 'active' | 'suspended'
  - verification_status: 'unverified' | 'basic' | 'verified' | 'enterprise'
  - created_at: timestamp
  - published_at: timestamp
```

### Transactions
```
transactions
  - id: uuid
  - agent_id: uuid (FK agents)
  - buyer_id: uuid (FK users)
  - seller_id: uuid (FK users)
  - type: 'agent_hire' | 'custom_project' | 'subscription'
  - gross_amount: integer (cents)
  - platform_fee: integer (cents)
  - seller_payout: integer (cents)
  - stripe_payment_intent_id: string
  - status: 'pending' | 'completed' | 'disputed' | 'refunded'
  - created_at: timestamp
```

### Reviews
```
reviews
  - id: uuid
  - agent_id: uuid (FK agents)
  - reviewer_id: uuid (FK users)
  - transaction_id: uuid (FK transactions) -- reviews require a transaction
  - rating: integer (1-5)
  - body: text
  - created_at: timestamp
```

---

## Build Order — Follow This Exactly

Build in layers. Each layer must be working before moving to the next.
Do not skip ahead. Do not build features out of order.

### Layer 1: Foundation
- [ ] Supabase project setup, schema migration, RLS policies
- [ ] Next.js project scaffold with TypeScript strict mode
- [ ] Tailwind + shadcn/ui configured
- [ ] Environment variables and config
- [ ] Basic layout (nav, footer)

### Layer 2: Auth & Identity
- [ ] Supabase Auth integration (email/password + GitHub OAuth)
- [ ] User profile creation on signup
- [ ] Role selection (builder vs buyer)
- [ ] Protected route middleware
- [ ] Basic dashboard shell (authenticated landing)

### Layer 3: Builder Listings
- [ ] Agent listing creation form
- [ ] Draft / publish workflow
- [ ] Agent listing page (public-facing)
- [ ] Builder profile page
- [ ] Basic listings management dashboard

### Layer 4: Discovery
- [ ] Marketplace browse page with filters (category, verification tier, price)
- [ ] Search functionality
- [ ] Featured listings display
- [ ] Pagination / infinite scroll

### Layer 5: Verification
- [ ] Basic verification (email confirmed + GitHub linked)
- [ ] Verification badge display on listings and profiles
- [ ] Verification tier logic

### Layer 6: Commerce
- [ ] Stripe Connect onboarding for builders
- [ ] Stripe Customer creation for buyers
- [ ] Payment flow for agent hire
- [ ] Featured listing subscription (Stripe recurring)
- [ ] Webhook handler for payment events
- [ ] Transaction history in dashboard

### Layer 7: Reviews & Trust
- [ ] Review creation (gated to completed transactions)
- [ ] Review display on listing pages
- [ ] Rating aggregation

### Layer 8: Admin
- [ ] Admin dashboard
- [ ] Listing approval queue
- [ ] User management
- [ ] Suspension/takedown tools

---

## Human Accountability — The Core Feature

This is what differentiates us from every other marketplace. Every agent listed on Developers.AI must be tied to a verified human owner. Build this with care.

**Verification tiers:**

| Tier | Requirements | Badge |
|------|-------------|-------|
| Basic | Email verified + GitHub account linked | ✓ Verified |
| Professional | Basic + government ID via Stripe Identity | ✓ Professional |
| Enterprise | Professional + manual review + signed terms | ✓ Enterprise Verified |

**Key rules:**
- An agent cannot be published without at least Basic verification
- Enterprise buyers should be nudged toward Professional+ verified agents
- Verification tier is displayed prominently on every listing and profile
- Build the verification flow to be extensible — we will add tiers

---

## Stripe Implementation Notes

We use **Stripe Connect** (Express accounts) for the marketplace model:
- Builders onboard as Connect Express accounts
- Buyers pay through standard Stripe Checkout / Payment Intents
- Platform takes its fee via `application_fee_amount` on the charge
- Payouts go directly to builder's Connect account

**Featured listing subscriptions** use standard Stripe Subscriptions (not Connect) — this is platform revenue, not a marketplace transaction.

Always handle these webhook events:
- `payment_intent.succeeded`
- `payment_intent.payment_failed`
- `account.updated` (Connect onboarding completion)
- `customer.subscription.created`
- `customer.subscription.deleted`
- `invoice.payment_failed`

---

## Row Level Security — Critical

Every Supabase table must have RLS enabled. Default deny. Explicit allow.

Key policies to implement:
- Users can only read/write their own profile
- Agents: owner can CRUD, everyone can READ active listings
- Transactions: only buyer and seller can read their own transactions
- Reviews: authenticated users can create, everyone can read

Never disable RLS in production. Never use the service role key client-side.

---

## Code Standards

**TypeScript**
- Strict mode always on
- No `any` types — use `unknown` and narrow properly
- Define types for all Supabase table rows in `/types/database.ts`
- Use Zod for all form validation and API input validation

**Components**
- Server components by default
- Client components only when needed (interactivity, hooks)
- Mark client components explicitly with `'use client'`
- Keep components focused — if it's doing too much, split it

**API Routes**
- Validate all inputs with Zod before touching the database
- Return consistent error shapes: `{ error: string, code: string }`
- Never expose internal error messages to the client
- Always check auth before any data operation

**Forms**
- Use React Hook Form + Zod resolver
- Show inline validation errors
- Disable submit button during pending state
- Show optimistic UI where appropriate

**File naming**
- Components: PascalCase (`AgentCard.tsx`)
- Utilities: camelCase (`formatPrice.ts`)
- Pages: lowercase (`page.tsx`, `layout.tsx`)
- Types: camelCase (`agentListing.ts`)

---

## What NOT to Do

- **Do not use the Pages Router** — App Router only
- **Do not use any ORM** — use Supabase client directly with typed queries
- **Do not store sensitive data in localStorage** — use httpOnly cookies via Supabase Auth
- **Do not skip RLS** — even in development, keep policies active
- **Do not use the service role key client-side** — server-side only
- **Do not build features out of layer order** — the foundation must be solid
- **Do not hardcode prices** — all amounts in cents, all configurable via constants
- **Do not suggest switching the tech stack** — these decisions are made
- **Do not add dependencies without checking** — ask before adding packages outside the core stack
- **Do not leave TODO comments** — if something isn't implemented, file an issue instead

---

## Key URLs & Context

- **Product:** developers.ai
- **Event page:** gotoagentic.ai/openclaw
- **OpenClaw ecosystem:** The fastest-growing agentic AI open-source project (100K+ GitHub stars in 8 weeks)
- **ClawHub:** OpenClaw's existing skill registry — we complement it, we are not competing with it
- **Fundraise:** $1.5M seed round, SAFE structure, targeting March-April close

---

## The North Star

Every feature we build should serve one of these three outcomes:

1. **A builder can list a verified, accountable agent in under 10 minutes**
2. **An enterprise buyer can find, vet, and hire a trusted agent in under 30 minutes**
3. **Every transaction creates a trust signal that compounds over time**

When in doubt about a product decision, ask: does this make the marketplace more trusted? If yes, build it. If not, deprioritize it.
