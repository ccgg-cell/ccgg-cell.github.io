# Sentinel multi-asset requirements
Status: specification, not implemented.
- Separate equity and spot crypto adapters; normalize quotes, balances, orders and fills. Crypto 24/7; equity exchange calendar and settlement rules.
- Initial research universe BTC/USD and ETH/USD plus eligible equity ETFs. Verify venue eligibility, fractional increments, minimum notional and fees dynamically.
- Compare net risk-adjusted returns against cash, passive equity and crypto benchmarks, with synchronized timestamps and out-of-sample testing.
- Shared cash ledger, correlation-aware allocation, configurable exposure caps, no leverage, derivatives or transfers by default.
- Reject stale quotes, excessive spreads, insufficient liquidity, duplicate orders and unknown order states. Reconcile fills and balances before retrying.
- Paper execution first; no real-money activation without explicit authorization, broker eligibility, secure server-side credentials and validation.
- Crypto fee, spread, slippage, tax-lot and venue outage models. No assumed instant availability of equity sale proceeds.
- Persistent server scheduler, heartbeat, emergency stop and audit log. Never store secrets in public GitHub or browser code.
- Test $50 accounts with realistic minimums and costs; hold cash when no eligible trade exists. No performance guarantees.
