# Project memory

## Product intent & audience

- **Shadowmarket** — Vite + React consumer marketplace with India context (GSTIN, Indian couriers: Delhivery, Blue Dart, DTDC, India Post, Shiprocket); production-ready and fully featured.
- Core entities: products, orders, disputes, brand tokens (+ settings), wallet transactions, seller profiles, waves (tiered cashback bounties), buyer intents, VIP brand pitches (`pitches` table).
- Multi-role: buyers, sellers, brands, admins, Superadmin (seller verification approvals).
- Consumer surfaces: full-screen product detail, Amazon-style My Purchases (+ Tax Invoice), buyer bag, Live Waves (tiered cashback), Intents tab, dedicated VIP Pitches full-screen window, Activity Center popover.

## Brand personality & voice

- Sleek, edgy/underground marketplace aesthetic implied by name; voice not further defined beyond `.bolt/prompt` directive.

## Visual design & UX direction

- JSX + Tailwind; icons from `lucide-react` only; no other UI/theme/icon packages. Light-first with Dark theme toggle; mobile-app-style tap-first buyer UI, not modal-heavy.
- **Product detail (full page):** sticky top bar (back, title, share/bag); full-width square image stage + thumbnails; brand row with "Official Brand"/"Authorized Store" badge; price card with escrow callout (cashback + whole-rupee 1.25x store credit); size/color pills with stock indicator; 3-point Escrow Protection strip; verified-buyer reviews.
- **Action bar:** outlined "Add to Bag" (flips to "Added ✓" ~1.5s) + primary emerald "Buy Now • Escrow"; product page renders its own toast with clickable "View Bag".
- **Header bag button:** icon + visible "Bag" label + bright green count badge — labels required on primary actions.
- **Cashback badge convention:** single total bounty per order; qty > 1 shows "Cashback: ₹2,000 (₹1,000 × 2)" — never double-multiplied (same rule in Tax Invoice).
- **VipPitchesView (new, full-screen):** `fixed inset-0 z-50` overlay mounted at app root, highest render priority — Product Menu/Feed/Market Results can never render over it. Sticky header: `← Back`, bold "⚡ VIP Brand Pitches", pitch count badge; "Filtered to: <Intent>" pill with "Show All Pitches" clear when intent-scoped; pitch cards: brand + verified badge, product image (fallback icon) + title + price, VIP Offer pills ("₹X Cashback" + "₹Y with 1.25x Store Credit", whole rupees), pitch message + timestamp, emerald "View & Claim Offer" CTA (closes window, opens product detail with pitched offer). Clean empty state when zero pitches. Replaces the older in-tab Intents routing for pitches.
- **Activity Center popover:** centered near top on mobile, anchored dropdown on desktop; human-readable action labels ("View VIP Pitch →"), never raw URLs; tap → mark read, close, open VipPitchesView for that intent.
- **Wave copy:** unit-accurate ("1 unit joined"), tier tiles "2+ units", upgrade messages "Only 1 more unit to upgrade everyone to ₹1,000", Indian-format rupees.
- **Live Waves pill:** `🔥 Live Waves (N)` counts only wave products in current filtered view; peeking strip matches 1-to-1.
- **My Purchases:** expandable "(i)" info bar; horizontal 4-step tracker (Ordered → Shipped → Delivered → Bounty Unlocked); Track Live ↗ / copy-AWB / Confirm Delivery / Report Issue; Wave badge only when order references a pre-existing wave.
- **Bag:** per-item cashback pill, tier ladder, "Max Tier Unlocked!", Order Summary "Total Cash Back Bounty" live-synced from wave data; image placeholder fallback.
- Established patterns: multi-step publish wizard; dashboard status banners; verification queue with type badges; one-tap copy-AWB; D2C vs Authorized Store toggles; graceful empty/error states.

## Decisions, constraints & rationale

- **Hard preservation rules (explicit):** NEVER run DB migrations, NEVER modify `src/lib/supabase.ts`, `.env`, `boost_bounty_to_brand_tokens` RPC, wallet math, `src/utils/courierTracking.ts`, `src/utils/waveMath.ts`, Seller Verification Gate, or RLS policies. External production Supabase via `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` (no `/rest/v1/` in URL).
- **Backend security & financial logic in Supabase Postgres:** RLS hardened across all 16 public tables; wallet conversion only via RPC with whole-rupee 1.25x math; DB trigger updates wave unit counts/tiers on order insert (client never bumps manually).
- **Multi-unit checkout:** all paths persist exact `quantity`, `unit_price`, `total_price`; app re-fetches waves/orders after save so trigger-updated tiers appear immediately.
- **Stored-total read pattern:** My Purchases / Tax Invoice read stored order bounty, never re-multiply per unit.
- **Cashback resolution:** one shared helper reads English + DB-style field names, resolves price via fallback chain (price → retail → sale → base → MRP), never-fall ratchet, whole rupees.
- **VIP pitches (rebuilt):** table is **`pitches`** — written by `launchVIPPitch` (Brand Radar/BrandDashboard) with `intent_id, brand_id, brand_name, product_id, product_title, product_image, offer_price, original_price, bounty_amount, baseline_bounty, message, status, consumer_email, created_at`. `VipPitchesView.tsx` queries it directly, filtered by `consumer_email` and `status='active'`, matched on `intent_id` when scoped.
- **Routing decision:** pitches must never route via `navigate('/consumer/intent/...')` or `<Link>` — all entry points (Intents VIP Pitches tab, intent-card ⚡ pill, Activity Center + Inbox pitch notifications) call shared `openVipPitches(intentId?)` helper which closes Activity Center and sets top-level `{ open, intentId }` state with `preventDefault/stopPropagation` (intent-card pill must never trigger Explore Results). Bottom nav audit: Feed → Product Catalog, Intents → My Intents, clean tab highlighting.
- **Verified badge** keyed by normalized brand name; `BrandStatus` = `'verified' | 'pending' | 'suspended'`.
- **2-track seller verification** on `profiles` (`seller_type`, `gstin`, `verification_status`): brand_owner (D2C) vs authorized_store; listings hidden until Superadmin approves. Store-scoped credits for resellers (1.25x under storefront name).
- Bag checkout attaches live wave + correct bounty per order; bag display reads live wave data, not cached tiers.
- Schema treated as fixed; production build passes. Type check has **5 pre-existing errors** (brand dashboard + courier utility) — untouched files, not regressions. Watch for unused imports when editing components — they break the build.

## Open questions & assumptions

- Full scope of `brand_tokens` vs `brand_token_settings` distinction still unclear.
- Roles beyond admin/brand/seller/Superadmin assumed; buyer auth model unconfirmed.
- Live-browser tests pending: Delhivery AWB dispatch, verification submission, DB trigger tier-unlock in a live wave, VIP pitch notification tap-through, VipPitchesView end-to-end (intent filtering, claim-offer → product detail handoff).
- Add-to-bag persistence model (local state vs DB) and "View Bag" route not verified end-to-end.
- Whether the 5 pre-existing type errors should be fixed in a dedicated pass.
- Responsive breakpoints, palette, typography specifics still to be defined per design requests.