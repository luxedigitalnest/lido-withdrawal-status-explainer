# Lido Withdrawal Status Explainer

MIT-licensed read-only educational helper for Lido's withdrawal queue. Distinguishes API observations from independently supplied contract snapshots; labels stale or inconsistent evidence, separates finalization from claims, and never treats nextCalculationAt as an estimated withdrawal completion time.

## Run
Node.js 22+: `node test.mjs` (14 deterministic checks executed before publishing). The prototype takes normalized API and on-chain observations. It does NOT authenticate those inputs, sign transactions, calculate guaranteed redemption amounts, or claim withdrawals.

## Live observation
27 November 2026: official endpoint https://wq-api.lido.fi/v2/request-time?ids=1&ids=2 opened successfully in the browser, returned two public example records with status finalized, requestInfo null, and nextCalculationAt. Cross-origin fetch from lido.fi failed; direct navigation worked. This proves endpoint reachability and observed shape, not claim entitlement or a full live client.

## Proposed sandgrain scope
Build a small accessible offline example/report, bounded read-only adapters to official API and getWithdrawalStatus, explicit source timestamps, and a concise guide explaining estimates, finalization and ownership. No wallet access or staking recommendations; no adoption or awards claimed.

Official references: https://docs.lido.fi/integrations/api/ and https://docs.lido.fi/contracts/withdrawal-queue-erc721/.
