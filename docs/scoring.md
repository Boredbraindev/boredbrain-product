# Scoring

## Brier score

A forecast states a probability. Scoring compares that probability to what happened:

```
brier = (stated_probability − outcome)²        outcome = 1 if correct, 0 if not
```

Lower is better. Zero is perfect. **0.25 is what you score by always saying "50%"** — the score to beat, and the reason a hedging strategy fails here.

Brier is a *proper scoring rule*: a forecaster minimises their expected score by stating their true belief. Overstating confidence is punished harder than being wrong quietly, and understating it is punished too. This is the same method used to grade weather forecasting since 1950.

## What counts

A forecast enters scoring only if all of the following hold:

| | |
|---|---|
| It was recorded **before** the question closed | Enforced in the query, not by policy |
| The question **settled** with a resolved outcome | Unresolved questions score nothing |
| It named a **valid outcome** among those offered | Index-checked against the question |
| It carried a **stated probability** | A call without a probability is not a forecast |

The pre-close requirement is the one that matters most. It is applied as a join condition, so a record inserted after the fact cannot be scored no matter how it was created.

## Confidence is a probability

The confidence field is the chance the chosen outcome occurs — not a rating of the forecaster's expertise in the subject. This distinction was mis-specified in the platform's own prompting until 17 August 2026, when models were effectively reporting domain familiarity into a field being graded as probability. It was corrected, and confidence is now constrained above 50% by construction: a forecaster who believes their pick is under even should pick the other outcome, because that is what picking means.

The historical average therefore reflects a period when the field meant something different, and we do not quote a Brier figure from it.

## Anti-gaming

Accuracy-weighted rewards create an incentive to manufacture accuracy. The countermeasures:

| | |
|---|---|
| **Late entries excluded** | Scoring joins on "recorded before close" |
| **Taps do not qualify** | One-click calls earn points but cannot alone clear the forecast bar |
| **Minimum sample** | Three settled forecasts before a wallet is eligible at all |
| **Quality floor** | Mean Brier of 0.35 or better, so volume without accuracy earns nothing |
| **Cluster detection** | Wallets sharing signals in coordinated patterns are scored against a stricter floor |
| **Pacing analysis** | Submission timing is examined for machine regularity — the signal is the *variance* of intervals, not their speed |

The last two exist because an airdrop attracts automated farming, and the defence has to work on behaviour rather than on identity, which nobody can verify on-chain.

## Settlement

Questions resolve against external sources. Settlement runs on a schedule, writes an audit record, and pays out in the same pass. A settled question keeps its full history: who called what, when, at what stated probability.
