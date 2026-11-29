# Decision: Tell vs Feel (Production experiment 1512)

**Branch 1 of the registered rule: no decision. The experiment keeps running, and nothing in Flagsmith or on the site changes.**

The rule in [EXPERIMENT.md](../EXPERIMENT.md) starts with validity gates, and all of them must hold before any other branch can apply. One of them failed at the final snapshot, so the rule stops at step 1: "If any gate fails, there is **no decision**. Report why and keep running."

## Why: the sample gate failed

The gate needs at least 50 exposures and at least 5 `get_readsharp` conversions in every arm. At the final snapshot (Flagsmith results as of 2026-11-29 04:06:19Z, Sat 28 Nov 23:06:19 EST):

| Arm | Exposures (need 50) | `get_readsharp` (need 5) |
|---|---|---|
| tell (control) | 3 | 1 |
| feel | 6 | 1 |

Both arms are short on both counts. To pass this gate alone, tell needs 47 more exposures and feel 44 more, and each arm needs 4 more conversions.

The other three gates passed:

- **SRM:** pass. Flagsmith returned no SRM value (it checks only from 100 identities). Our chi-square test on the exposures gives p = 0.317, nowhere near the one-in-a-thousand warning level.
- **Wiring:** pass. The end-to-end suite and the proof gate matched exactly on the Development preview, and the Production smoke test passed ([docs/proof/](proof/)).
- **Canary:** pass. The launch canary was seen end to end ([docs/RUNBOOK.md](RUNBOOK.md)).

## What the numbers would say, for the record only

These do not decide anything, because the gates failed. They are reported in the rule's order for "keep running": the interval, P, expected loss and the visitors still needed.

- **Interval (95%):** the difference in Get ReadSharp rate, feel minus tell, runs from -63.3 to +32.5 points (median -14.5). It spans a large loss and a large gain.
- **P(feel beats tell):** 0.2788, exact, with a Beta(1,1) prior. Flagsmith returned no inference (`null`) for either arm; its dashboard shows "collecting data" below 50 identities and 5 conversions.
- **Guardrail `result_shared`:** 0 shares in tell (of 3) and 0 in feel (of 6). Inconclusive, not harmed.
- **Expected loss** (context only): 19.1 points if feel were chosen, 4.1 points if tell were chosen.
- **Visitors still needed:** first 47 more in tell and 44 more in feel to pass the sample gate. The script's sample-size search asks for an 80% chance of eventually reaching 95%. From 9 views that chance tops out near 28% (today's chance that feel is better) at any sample size, so the search hits its cap of 20,000 per arm. It is not a usable estimate yet. The pre-registered plan still stands: at about 300 per arm, an observed gain of +4.3 points is needed to reach 95%.

## The canary does not change the branch

The decision uses Flagsmith's own counts, as the owner set on Sat 28 Nov at 02:09 EST, before the snapshot. The launch canary (one owner visit: 1 feel exposure and 1 feel `get_readsharp`) is still in them. With it subtracted, feel is 0 of 5, P is 0.1333, and the sample gate fails in the same way. Both runs give branch 1.

## What happens now

- **Flagsmith:** no change. Experiment 1512 stays running at 100% rollout, split 50/50, and the flag `speed_test_next_step` keeps its control value `tell`.
- **Site:** no change and no redeploy. Eligible visitors keep getting `tell` or `feel` at random.
- **Later reads:** the pre-registration fixes only this one snapshot. Any later readout is outside it and will be labelled as a follow-up, not as the registered result.
- **Why so few visitors:** the experiment ran for about 30 hours, over a holiday weekend, on promoted traffic. Nine eligible result views reached Flagsmith, the canary included, so 8 were real visits. The last event arrived at 05:38 EST on Sat 28 Nov (10:38:45Z), more than 17 hours before the snapshot ([docs/monitoring-log.md](monitoring-log.md)).
- **What it would take:** the gates first. Then, at about 300 visitors per arm, `feel` would need to lead by about +4.3 points to reach 95%, so only a large real effect would be detected (80% power needs a true gain of +6.4 points).

Evidence: [docs/results/final-2026-11-28T2306-EST.json](results/final-2026-11-28T2306-EST.json) (raw Flagsmith data) and [docs/results/analysis.md](results/analysis.md) (both runs, with the commands).
