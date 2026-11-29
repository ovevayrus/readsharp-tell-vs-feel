# Final analysis: Tell vs Feel (Production experiment 1512)

**Outcome: branch 1 of the rule, no decision. The validity gates fail on sample size, so the experiment keeps running.** Both runs below land on the same branch.

## Where these numbers come from

- **The one refresh:** requested at 2026-11-29 04:06:19Z (`refresh_requested_at` in the JSON; Sat 28 Nov 23:06:19 EST), the first moment the registered rule allows (23:00 EST plus the measured 6-minute lag; [docs/RUNBOOK.md](../RUNBOOK.md)). Flagsmith recomputed the results as of **04:06:19Z (23:06:19 EST)**. Production results were not refreshed again.
- **Raw data:** [final-2026-11-28T2306-EST.json](final-2026-11-28T2306-EST.json), the experiment's details plus Flagsmith's raw results (exposures time series and all three metrics per arm), saved by `analysis/results.mjs --save`. The live run's output is in [run-2026-11-28T2306-EST.log](run-2026-11-28T2306-EST.log).
- **Warehouse at the snapshot:** connected, 15 events received, the last at 2026-11-28 10:38:45Z ([warehouse-2026-11-28T2306-EST.txt](warehouse-2026-11-28T2306-EST.txt)). Nothing had arrived for more than 17 hours before the refresh, far longer than the 6-minute lag, so the runbook's late-event caveat doesn't apply.
- **This file** comes from the saved JSON, never from a second fetch:
  - `node analysis/results.mjs --file docs/results/final-2026-11-28T2306-EST.json --wiring pass --canary seen` (unadjusted: **this run decides**, as the owner set on Sat 28 Nov at 02:09 EST, before the snapshot)
  - the same command with `--subtract-canary feel` (reported next to it)
- **Gate flags:** `--wiring pass` rests on the end-to-end suite against the Development preview and the proof gate that matched it exactly ([docs/proof/e2e-counts.json](../proof/e2e-counts.json), [before.json](../proof/before.json), [before.after.json](../proof/before.after.json)) and on the Production smoke test ([docs/proof/smoke.json](../proof/smoke.json)). `--canary seen` rests on [docs/proof/canary.json](../proof/canary.json) and [canary-polls.jsonl](../proof/canary-polls.jsonl).

## Run 1: unadjusted (decides)

**RESULT (Production, experiment 1512 "Tell vs Feel", as of 2026-11-29T04:06:19.171084Z)**

Primary get_readsharp: control 1/3 (33.3%), feel 1/6 (16.7%). Prior Beta(1,1) uniform.
- Interval (95%): relative lift -39.5% (-91.7% to +318.9%); difference -14.52 points (-63.26 to +32.46)
- P(feel beats control) = 0.2788 (exact)
- Guardrail result_shared: control 0/3, feel 0/6: inconclusive (sparse)
  Note: the guardrail is inconclusive; per EXPERIMENT.md only "harmed" blocks shipping.
- Expected loss (context only): choose feel 19.105 points, choose control 4.080 points
- Visitors needed: more than 20,000 per arm (cap hit)
- Flagsmith: no inference for the primary metric

Gates:
1. SRM: pass (Flagsmith returned null; chi-square on exposures here p = 0.317)
2. Sample: FAIL (control has 3 exposures (< 50); feel has 6 exposures (< 50); control has 1 get_readsharp conversions (< 5); feel has 1 get_readsharp conversions (< 5))
3. Wiring: pass (pass)
4. Canary: pass (seen)

Branch 1: No decision: Sample: control has 3 exposures (< 50); feel has 6 exposures (< 50); control has 1 get_readsharp conversions (< 5); feel has 1 get_readsharp conversions (< 5). Keep running.

```json
{
  "environment": "Production",
  "experiment_id": 1512,
  "as_of": "2026-11-29T04:06:19.171084Z",
  "is_final": false,
  "canary_subtracted": null,
  "prior": "Beta(1,1)",
  "variant_key": "feel",
  "primary": {
    "metric": "get_readsharp",
    "control": {
      "c": 1,
      "n": 3
    },
    "variant": {
      "c": 1,
      "n": 6
    },
    "p_variant_beats_control": 0.27879,
    "relative_lift": {
      "median": -0.39528,
      "low": -0.91688,
      "high": 3.18889
    },
    "absolute_diff_points": {
      "median": -14.519,
      "low": -63.263,
      "high": 32.456
    },
    "expected_loss_points": {
      "choose_variant": 19.1054,
      "choose_control": 4.0802
    },
    "p_monte_carlo": 0.27784,
    "seed": 20261128,
    "draws": 200000,
    "flagsmith": null,
    "p_minus_flagsmith_points": null,
    "p_minus_flagsmith_basis": "same counts"
  },
  "guardrail": {
    "metric": "result_shared",
    "control": {
      "c": 0,
      "n": 3
    },
    "variant": {
      "c": 0,
      "n": 6
    },
    "verdict": "inconclusive (sparse)",
    "p_harm": null,
    "flagsmith": null
  },
  "visitors_needed": {
    "status": "cap_hit",
    "cap": 20000,
    "power_at_cap": 0.2775
  },
  "exposures": {
    "control": 3,
    "variant": 6
  },
  "gates": [
    {
      "name": "SRM",
      "pass": true,
      "detail": "Flagsmith returned null; chi-square on exposures here p = 0.317"
    },
    {
      "name": "Sample",
      "pass": false,
      "detail": "control has 3 exposures (< 50); feel has 6 exposures (< 50); control has 1 get_readsharp conversions (< 5); feel has 1 get_readsharp conversions (< 5)"
    },
    {
      "name": "Wiring",
      "pass": true,
      "detail": "pass"
    },
    {
      "name": "Canary",
      "pass": true,
      "detail": "seen"
    }
  ],
  "branch": 1,
  "decision": "No decision: Sample: control has 3 exposures (< 50); feel has 6 exposures (< 50); control has 1 get_readsharp conversions (< 5); feel has 1 get_readsharp conversions (< 5). Keep running."
}
```

## Run 2: launch canary subtracted (feel exposures -1, feel get_readsharp -1)

**RESULT (Production, experiment 1512 "Tell vs Feel", as of 2026-11-29T04:06:19.171084Z)** with the launch canary subtracted

Primary get_readsharp: control 1/3 (33.3%), feel 0/5 (0.0%). Prior Beta(1,1) uniform.
- Interval (95%): relative lift -70.5% (-98.9% to +168.1%); difference -25.25 points (-71.45 to +19.72)
- P(feel beats control) = 0.1333 (exact)
- Guardrail result_shared: control 0/3, feel 0/5: inconclusive (sparse)
  Note: the guardrail is inconclusive; per EXPERIMENT.md only "harmed" blocks shipping.
- Expected loss (context only): choose feel 27.372 points, choose control 1.541 points
- Visitors needed: more than 20,000 per arm (cap hit)
- Flagsmith: no inference for the primary metric

Gates:
1. SRM: pass (Flagsmith returned null; chi-square on exposures here p = 0.480)
2. Sample: FAIL (control has 3 exposures (< 50); feel has 5 exposures (< 50); control has 1 get_readsharp conversions (< 5); feel has 0 get_readsharp conversions (< 5))
3. Wiring: pass (pass)
4. Canary: pass (seen)

Branch 1: No decision: Sample: control has 3 exposures (< 50); feel has 5 exposures (< 50); control has 1 get_readsharp conversions (< 5); feel has 0 get_readsharp conversions (< 5). Keep running.

```json
{
  "environment": "Production",
  "experiment_id": 1512,
  "as_of": "2026-11-29T04:06:19.171084Z",
  "is_final": false,
  "canary_subtracted": "feel",
  "prior": "Beta(1,1)",
  "variant_key": "feel",
  "primary": {
    "metric": "get_readsharp",
    "control": {
      "c": 1,
      "n": 3
    },
    "variant": {
      "c": 0,
      "n": 5
    },
    "p_variant_beats_control": 0.13333,
    "relative_lift": {
      "median": -0.70528,
      "low": -0.98938,
      "high": 1.68068
    },
    "absolute_diff_points": {
      "median": -25.255,
      "low": -71.446,
      "high": 19.721
    },
    "expected_loss_points": {
      "choose_variant": 27.3717,
      "choose_control": 1.5411
    },
    "p_monte_carlo": 0.13211,
    "seed": 20261128,
    "draws": 200000,
    "flagsmith": null,
    "p_minus_flagsmith_points": null,
    "p_minus_flagsmith_basis": "ours with the canary subtracted vs Flagsmith unadjusted"
  },
  "guardrail": {
    "metric": "result_shared",
    "control": {
      "c": 0,
      "n": 3
    },
    "variant": {
      "c": 0,
      "n": 5
    },
    "verdict": "inconclusive (sparse)",
    "p_harm": null,
    "flagsmith": null
  },
  "visitors_needed": {
    "status": "cap_hit",
    "cap": 20000,
    "power_at_cap": 0.1345
  },
  "exposures": {
    "control": 3,
    "variant": 5
  },
  "gates": [
    {
      "name": "SRM",
      "pass": true,
      "detail": "Flagsmith returned null; chi-square on exposures here p = 0.480"
    },
    {
      "name": "Sample",
      "pass": false,
      "detail": "control has 3 exposures (< 50); feel has 5 exposures (< 50); control has 1 get_readsharp conversions (< 5); feel has 0 get_readsharp conversions (< 5)"
    },
    {
      "name": "Wiring",
      "pass": true,
      "detail": "pass"
    },
    {
      "name": "Canary",
      "pass": true,
      "detail": "seen"
    }
  ],
  "branch": 1,
  "decision": "No decision: Sample: control has 3 exposures (< 50); feel has 5 exposures (< 50); control has 1 get_readsharp conversions (< 5); feel has 0 get_readsharp conversions (< 5). Keep running."
}
```

## Reading it

- **Interval first.** With 3 visitors in tell and 6 in feel, the 95% interval for the difference in Get ReadSharp clicks runs from -63.3 to +32.5 points. It covers everything from a large loss to a large gain, so the data say almost nothing yet about which version works better.
- **P against Flagsmith's P.** Ours is 0.2788. Flagsmith published no probability for this experiment: every metric's inference is `null` in the raw JSON. Flagsmith's dashboard shows a variation as "collecting data" until it has 50 identities and 5 conversions ([docs/RUNBOOK.md](../RUNBOOK.md)), and neither arm is near that. So there is no Flagsmith P to compare against within 2 points. On the Development validation runs, where Flagsmith did publish one, ours agreed within 1.8 and 0.6 points ([docs/aa/analysis.md](../aa/analysis.md), [docs/effect/analysis.md](../effect/analysis.md)).
- **Guardrail.** No shares in either arm (0/3 and 0/6), so `result_shared` is inconclusive (fewer than 5 shares per arm). It isn't harmed.
- **Expected loss** (context only, never a decision input): 19.1 points if feel were chosen, 4.1 points if tell were chosen, at these tiny counts.
- **Visitors still needed.** First, just to pass the sample gate: **47 more exposures in tell and 44 more in feel, and 4 more Get ReadSharp clicks in each arm.** The script's sample-size search asks for an 80% chance of eventually reaching 95%, drawing the true rates from the posterior. From 9 views that chance tops out near 28% at any sample size (`power_at_cap` 0.2775, about today's P of 0.2788), so the search hits its 20,000 cap. It is not a usable estimate yet. The pre-registered planning figure still stands: at about 300 per arm, an observed gain of +4.3 points is needed to reach 95% ([EXPERIMENT.md](../../EXPERIMENT.md)).
- **SRM.** Flagsmith returned `srm_p_value: null` (it checks only from 100 identities). Our chi-square test on the exposures gives p = 0.317, far from the one-in-a-thousand warning level.
- **The canary.** The launch canary (one owner visit, 1 feel exposure and 1 feel `get_readsharp`) stays in Flagsmith's aggregate data. Taking it out leaves feel at 0/5, P = 0.1333, and the gates still fail the same way. Same branch.
