# Wine & Strawberry — launch operations

Status: prelaunch; no live checkout or confirmed orders. Public documentation only; never store customer data or credentials here.

## Order lifecycle
Interest → eligibility and availability confirmed → approved licensed merchant checkout → verified payment → allocation → shipment → delivery. Refunds, cancellations and failed renewals must be tracked separately. Demo orders never count toward sales or the 25-member cap.

## Payment integration requirements
Use a licensed wine fulfillment partner and a payment processor that explicitly approves the business model. Keep checkout disabled until approval and fruit supply/import eligibility are verified. A private server must verify webhook signatures, deduplicate event IDs, reconcile payments with provider records, and atomically enforce the membership cap. Never trust browser redirects as proof of payment. Track paid invoices, failed payments, refunds and subscription cancellations. Send owner notifications only after verified events. Do not expose customer data in public GitHub Pages.

## Owner dashboard
Use authenticated private hosting. Show paid orders, active memberships, recurring revenue, refunds, delivery exceptions and supplier costs. Distinguish unknown data from zero. Use least privilege and secret storage. Test duplicate events, invalid signatures, failed renewals, refunds, concurrent last-slot purchases and notification failures before launch.

## Launch gates
Supplier contracts; alcohol shipping permissions and age verification; fruit import and cold-chain validation; processor approval; privacy and cancellation terms; private backend; end-to-end test; owner approval. Proposed tiers: $895, $1595, $2995 monthly, subject to final terms.
