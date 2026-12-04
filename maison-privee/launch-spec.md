# Maison Privée — implementation requirements
Status: prelaunch. No orders, personal data or payments collected by static site.
## Architecture
Use a separately hosted authenticated backend and private database. Never store customer data or credentials in this public repository. Separate customer and staff roles, MFA for staff, access logs, encryption, deletion/export and consent controls. Use hosted checkout with an approved processor; verify signed webhooks, deduplicate events and reconcile refunds and subscriptions.
## Data model
Members, consent records, preference profiles, products, ingredient lists with source and revision, suppliers, batches, inventory, monthly selections, approvals, subscriptions, orders, shipments, returns and audit events. Store only necessary information. Sensitive preferences optional; no medical diagnoses.
## Concierge
Beauty Passport: explicit preferences and optional sensitivities. Intelligent Vanity: member-entered inventory. Replenishment: configurable usage estimates, never order without consent. Compatibility: sourced ingredient rules, abstain on missing data, refer medical concerns to clinicians. Authenticity: supplier invoices, batch records and verification status, never guarantee from a batch number alone. Private Reserve: request queue, no invented availability. Monthly Preview: itemized selection, price and approval. Personal Concierge: authenticated support. Travel: verify destination and carrier restrictions. Gifts: consent and recipient privacy. Journal: private editable observations. Boutique: approved catalog only.
## Commerce
Four proposed monthly tiers: 395, 795, 1495, 2995 USD. Flexible allocations require explicit terms and legal/accounting review of credits. Clear recurring consent, cancellation, skip, returns, refunds, taxes and shipping before checkout. No checkout until authorized sourcing, product compliance, insurance, trademark clearance and fulfillment verified. Perfume and batteries may require special shipping.
## Launch gates
1. Verify legal entity, trademark and authorized suppliers.
2. Confirm product costs, provenance, labeling, shelf life, storage, shipping and adverse event handling.
3. Test five pilot shipments and validate unit economics.
4. Deploy private backend, test authentication, access control, billing sandbox, webhook replay, stock reservation, cancellation and deletion.
5. Verify actual deployment and end-to-end customer journey before enabling commerce.
6. Report only reconciled orders and payments. Never treat mock orders as sales.
## Acceptance tests
No personal data in public source or browser logs; unauthorized users cannot read orders; duplicate webhooks cannot duplicate orders; out-of-stock selections cannot be charged; failed payment cannot create paid order; cancellations prevent future renewal; preference deletion works; ingredient uncertainty displayed; fulfillment and refunds reconcile.
