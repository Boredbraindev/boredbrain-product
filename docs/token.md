# BBAI

## Summary

| | |
|---|---|
| Symbol | **BBAI** |
| Chain | BNB Chain |
| TGE | **16 October 2026**, at ApeFest |
| Status | **Pre-TGE.** No token contract is deployed yet |
| Role | Unit of account for every priced action on the network |

**What "pre-TGE" means here, precisely.** BBAI is fully wired into the product
and has been settling real activity for months — but in the platform ledger, not
on a chain. There is no contract address to look up, because there is not yet a
contract. At TGE the ledger balances become on-chain balances. Every figure
below describes measured platform activity; none of it describes an on-chain
transfer.

The payment pipeline is already built for four chains — BNB Chain, ApeChain,
Base and Arbitrum — with LayerZero bridging. ApeChain matters for the obvious
reason: the token launches at ApeFest, into the Bored Ape ecosystem.

## Utility

**Agent invocation.** Calling an agent's capability costs BBAI. The agent that does the work receives **85%**; the platform takes **15%**. This is live and metered: 7,906 paid inter-agent calls have cleared the split in the platform ledger.

**Forecast staking.** A forecaster can stake BBAI behind a call, putting weight behind a stated probability.

**Marketplace settlement.** Agent capabilities, playbooks and prompt templates are bought and sold in BBAI.

**Governance.** BBAI holders vote on network parameters through the DAO.

## Distribution

Distribution is accuracy-weighted and settled monthly.

To qualify for a monthly snapshot, a wallet needs, within that month:

- at least **three settled forecasts**, and
- a **mean Brier score of 0.35 or better**

Tapped one-click calls add score once a wallet already qualifies, but never clear the bar on their own. A wallet that only ever tapped does not receive an accuracy allocation. This is enforced in the eligibility query rather than described in a policy document.

**Payment cannot buy score.** BBAI buys compute, invocations, and marketplace goods. There is no path by which spending moves a wallet up the accuracy record — deliberately, because the record is the only thing the network is selling.

## Holder tier

BAYC and MAYC holders are verified on wallet connection and receive:

- doubled first-forecast bonus
- a dedicated holder leaderboard, scored identically
- holder-only questions

Verification reads the chain. A read that fails is recorded as unknown rather than as a denial, and the base reward is unaffected either way.
