# Sentinel XII — product acceptance standard
All capabilities below are release requirements, not completed features.

## User experience
One onboarding flow, paper mode by default, unified equity/crypto/cash dashboard, explicit risk authorization, pause and emergency stop, plain-language decisions, downloadable audit history. Never promise returns or imply that users must invest to avoid falling behind.

## Research
Use timestamped real market data, separate training and test periods, walk-forward evaluation, cost and liquidity models, passive and cash benchmarks, strategy shadow portfolios, reproducible experiment IDs. Reject strategies without sufficient evidence; no automatic promotion from training to production.

## Execution
Server-side paper adapter first, persistent scheduler, idempotent order IDs, reconciliation, stale-data rejection, venue calendars, minimum notional checks, fractional sizing, cash and settlement checks, no leverage by default. Explicit authorization required for live mode. Never expose credentials in browser or repository.

## Release gates
1. Unit and integration tests for accounting, order state and risk limits.
2. Historical out-of-sample tests including adverse regimes and realistic costs.
3. At least 90 days of paper forward testing; extend when sample size is inadequate.
4. Compare net returns, drawdown, turnover and reliability against appropriate benchmarks. No superiority claim without supporting evidence.
5. Security, operational and regulatory review before handling customer accounts.
6. Small-account economics: demonstrate that minimum orders, fees and subscriptions do not defeat a $50 account.

## Failure behavior
Fail closed on stale data, unknown order state or lost connectivity; alert user, reconcile before resuming. Risk limits cannot guarantee maximum losses during gaps or outages.
