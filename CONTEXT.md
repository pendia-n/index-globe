# CONTEXT

Teder · 27 December 2026 · Application baseline `c71e561` on `main`. This is the continuation record. Use source for behavior and the “Current release” section of [APP.md](APP.md) for positioning. Earlier sections mix generations of the product.

## Mission

Teder (formerly Index Globe) is Pendia LLC’s private B2B marketplace for physical energy. The founder owns `teder.click`. Help an authorized buyer obtain energy at a specific place and time, and help suppliers place available volume. The founding insight is that borders, export restrictions, transport bottlenecks and transmission outages can make existing supply unusable. The decisive question is why a company with trusted suppliers and a broker would pay Teder.

**Working answer, commercially unproven.** Find a credible second source for the portion existing channels cannot cover. Prepare alternatives before disruption, seek replacement offers during it, and retain performance evidence for repeat purchases. Two sellers relying on the same blocked terminal do not give a buyer independent coverage. A shock can eliminate all viable supply.

## Established consensus

- Keep “I need supply” and “I have supply” open globally. Run outreach across products. Qualify execution route by route. Preserve bunker work. Singapore, Fujairah and Rotterdam were examples, never a global limit.
- Five product groups cover gas/LNG, crude and refined products including bunkers, physical coal, electricity from any generation source, and storage/flexibility. Solar, hydro, nuclear, wind, gas and coal can describe generation. Trading fuel, delivered electricity, capacity, ancillary services and environmental attributes involves different rights and evidence.
- The founder wants a functioning service before outreach, private one-to-one messages and in-app notices without email alerts. Assume a solo founder with no demonstrated supply book, capital backing, industry sponsor or public persona. Never invent liquidity, route eligibility or commitments.
- Suppliers specify availability and price. Operators can transcribe an authorized external quote pending supplier confirmation. Coordinate genuine conditional commitments. Distinguish an inquiry, an indicative offer, an expiring firm quote, reserved capacity and contracted delivery.
- Keep trade principal out of Teder’s hands. Parties and qualified partners handle contracting, physical performance, scheduling, inspection and settlement as applicable. Software cannot create transmission rights, bridge disconnected grids or confer regulatory permission. Check the actual activity and jurisdiction even with human review and external signing.

## Current reality

Source review confirms a working codebase in [chamin/](chamin/). The earlier release report records a push to `origin/main`, Cloudflare Worker `teder` version `7f224769-6ab2-45b8-b5f3-f91ece169149` and D1 migrations through 0020. It reports passing workflow and legacy checks, type checking, production build and isolated browser checks of registration, evidence, messaging and operations. Stripe responses were fixtures. The [Worker](https://teder.pendia-community.workers.dev/) could not be reached from this review environment. Current uptime, custom domain routing, operator access, payment activation and actual paid trades remain unverified.

- A representative may buy and sell. The internal `owner` role administers company seats. It implies neither legal ownership nor signing authority. One verified legal entity has five active named seats including its administrator. Pending invitations reserve capacity. First registration creates an applicant. Check company existence, identity and authority separately, including independent officer confirmation, scope, limits and expiry.
- Dedicated operator `malka` was reported provisioned. The HSBC test user’s reviewer access was revoked. Never use a customer identity for operations. Review is human. Customers can contact operations and introduced counterparties can DM each other. Operators have no blanket access to private trade messages.
- Intake can precede approval. Operators qualify routes and release blind briefs. Product and country suggestions require manual delivery and credit checks. Private quotes, versioned fee acceptance, review, shortlist, controlled disclosure for diligence, selection and bilateral contract records lead to delivery instalments, exceptions, corrections, payment and repeat mandates. Evidence records are assertions until checked.
- Current cases select **one offer**. Multiple delivery instalments do not combine suppliers. Alternative-route discovery, linked awards, standby reservations, automatic disruption monitoring and live inventory feeds are proposals.

## Payments and open risks

New workflow v2 requires provider reconciliation for closure. Legacy manual settlement and separately invoiced service fees do not close a new mandate. The code creates a supplier-account Stripe Connect direct charge after buyer acceptance of a delivery lot. Only the supplier needs Connect onboarding. A buyer initiates bank-transfer Checkout. A signed event triggers reconciliation. Checkout creation alone proves no receipt. This is not escrow or guaranteed fee collection outside Stripe.

The server calculates 2% of covered value. Seller pays by deduction or buyer pays on top, before provider costs. Fee terms can vary by mandate but the percentage is fixed. USD, GBP, EUR and JPY are coded. Live use depends on provider approval, supplier capability and responsibility settings, plus recorded product, country, currency, maximum and expiry. Check eligibility before promising a payable deal.

**Correct earlier setup advice.** The eight-permission key checklist was unverified and omitted Accounts v2 despite calls to create and retrieve v2 accounts and create v2 account links. Check actual required permissions before activation. The webhook accepts one signing secret. Verify connected-account direct-charge events and platform application-fee coverage, delayed fees, refunds and disputes end to end. Separate destinations have distinct secrets. No live success was established. External wire/letter-of-credit settlement plus separate commission invoicing, caps and per-unit fees remain debated alternatives.

## Strategic and commercial logic

The December 22 plans in `~/Downloads/` are “Teder Zero-to-First-Paid-Order Operating Plan.md” and “Teder-founder-operating-plan.md”. They prioritize bunker document reconciliation and supervised procurement support. A fixed-fee assignment may earn trust or revenue. It validates administrative demand only. Preserve their written mandates, credit checks, delivered-cost comparison and evidence gates. Their rankings and example fees are judgments. Avoid drifting into bill payment, a directory, duplicate verification, a certificate-only business or a public exchange. Blockchain, AI and IoT remain optional ideas.

[EIA on Red Sea diversions](https://www.eia.gov/todayinenergy/detail.php?id=62224) and the [European Commission on alternative gas routes and storage](https://energy.ec.europa.eu/news/commission-and-member-states-confirm-no-gas-supply-concerns-new-year-2025-01-02_en) establish disruption and substitution mechanisms. They also show that incumbents can adapt. No evidence yet establishes Teder’s incremental access or fee tolerance. If the founder’s $100M ambition means annual gross commissions, 2% requires $5B of fee-bearing volume before costs.

## First investigation and next actions

The founder reports no income, energy contacts or sector experience. Start with a question answerable through free public sources and individual correspondence. The founder’s “seek, grasp, unionize, and culminate” means locating demand, understanding the failure, aligning conditional commitments and completing a paid transaction.

**Proposed learning case, Moerdijk ↔ Immingham.** If a ship misses its usual refuelling window, could it obtain compatible marine gas oil at another scheduled call without a detour? The buyer moves between markets. An alternative purchase could avoid transporting fuel across borders. The December research identified public leads only. No outreach, specific vessel requirement, missed delivery, appointment, offer or commercial relationship was established.

1. **Seek.** Before outreach, walk the existing quote flow. [A2B-online’s services](https://a2b-online.com/services/container-services/) identify the ports and terminal partners. Ask [Shipmanagement](https://a2b-online.com/contact/) who buys fuel and what happened the last time a window changed. Ask for the incumbent’s response, remaining gap, deadline, cost and who could approve a replacement. If the broker already solves this reliably, change cases.
2. **Grasp.** Ask [CCT Moerdijk planning](https://www.cctmoerdijk.com/team/) and the relevant UK terminal whether bunkering is permitted alongside cargo operations and who approves it. [Maritime Bunkering](https://maritimebunkering.co.uk/locations/port-of-immingham/) advertises Immingham barge delivery. [VT Group](https://vtgroup.nl/services/) is a Dutch transport lead. Ask about minimum volume, notice, onboarding and credit without implying an order. Reconfirm contacts before use.
3. **Unionize.** With written buyer authority, check fuel grade, quantity, vessel schedule and safe reach confirmed by the operator, berth, permissions, available stock, transport, credit and quote expiry. Check that the alternative survives the original failure. Compare total delivered costs including delay and Teder’s disclosed fee. Obtain payer agreement before introductions.
4. **Culminate.** Distinguish a usable incremental offer, accepted delivery with fee collected, paid repeat and transfer to another buyer. Count effort and failed cases. Reassess if no one will pay. Build linked awards only if real missed orders require them.

This investigation leaves global scope open. An industrial fuel buyer with an uncovered delivery can take priority if access is stronger. Other candidates include physical PPAs, battery tolling and industrial gas/biomethane.

## Reference index

- [Worker](chamin/src/worker.ts) routes `/api/teder` and `/api/stripe/webhook`. TanStack Start/React, Cloudflare Workers, [D1 configuration](chamin/wrangler.jsonc), [migrations](chamin/migrations/). HttpOnly JWT sessions, mandatory recovery-code confirmation and username plus recovery code for logged-out reset. Signing material also protects verifiers.
- [Core source](chamin/src/teder/) includes `energy-api.ts`, `energy-commercial.ts`, `payments.ts`, `verification-api.ts`, `company-access.ts`, `messages-api.ts` and `public.tsx`. See [workflow fixtures](chamin/tests/workflows.test.ts) and [legacy cases](chamin/tests/energy.test.ts).
- Preserve the supplied [mark](teder.svg), [favicon](chamin/static/favicon.ico), navy, fiery red and earth tones. [idiot.md](idiot.md), [PLAN.md](PLAN.md), [implementation.md](implementation.md), [ux.md](ux.md) and [MISS.md](MISS.md) preserve earlier thinking and audit history. Their release descriptions have been superseded.
