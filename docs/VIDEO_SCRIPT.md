# Demo video script: ReadSharp "Tell vs Feel" (Toggle Wars, Track 01)

Spoken words: 409 (every blockquote line, which is exactly the path you read). At 150 words per minute that is about 2:43, plus a few seconds for the spoken reach numbers. If the cut runs long, drop the last sentence of the close (the proxy line) first. Target length 2:45, and the form requires under 3:00.

How to use this: read only the lines that start with ">". Everything else is a note to you. Bracketed text is a fill-in you supply.

The story: what Flagsmith did for a small paid app, the real reach of your post, a full readout on 1,000 simulated visitors (always called simulated), and one line on the live test.

## Fill-ins, and when to record

| Fill-in | Where it comes from | When |
|---|---|---|
| [impressions], [clicks] | LinkedIn's analytics for your wave 1 post (and wave 2, if you can count it). Real numbers only, no rounding up. If you don't have one, drop that clause. | Now |
| [N] | docs/results/analysis.md after the final snapshot: tell exposures plus feel exposures, minus 1 for your own canary visit. **Final: 9 result views (tell 3, feel 6), one of them your own launch check**, so the line below says nine and names the check (snapshot as of Sat 28 Nov 23:06:19 EST). | Filled |

- **Record now:** everything except the one live-test line in 1:30-2:10.
- **Record after the final snapshot:** the live-test line. The final snapshot is the first results refresh at or after Sat 28 Nov 23:06 EST (Phase D). The submission target is Sun 08:00 EST.
- **Until then, don't open the Production experiment's results page** in Flagsmith, or any P value or interval for Tell vs Feel. Every Flagsmith shot you record now (the flag, the metrics, the experiment page with the exposure count going up) is in the **Development** environment.

---

## Script, row by row

### 0:00-0:12 Test result, both arms side by side

Shot: the live result page on the Development preview, `tell` and `feel` in two windows. The product (the ReadSharp speed test) is on screen from the first second.

> Same result, two next steps: tell the reader their pace, or let them feel it on the passage they were just reading.

### 0:12-0:22 readsharp.app and the paywall line

Shot: readsharp.app, then scroll to the line that says there is no free trial.

> A paid speed reader, no free trial. The test is where curious visitors decide.

### 0:22-0:35 Reach

Shot: your LinkedIn post, then its analytics (impressions and clicks visible).

> I shared the test on LinkedIn. The post got [impressions] impressions, and [clicks] clicks through to the test. Flagsmith split every eligible visitor who reached a result fifty-fifty.

### 0:35-0:52 EXPERIMENT.md and its GitHub timestamp

Shot: EXPERIMENT.md on GitHub, then the commit time. Point at the hypothesis, the metric, the guardrail, the decision rule, then the power row.

> Before launch I wrote down the hypothesis, the metric, the guardrail and the decision rule. The commit was pushed at 22:08 UTC. The experiment was created at 22:12. Honest power: at 300 per arm, I need an observed gain of 4.3 points to reach 95 percent.

### 0:52-1:20 Flagsmith flag, metrics, experiment, render snippet, DevTools

Shot: the flag `speed_test_next_step`, then the metrics and the experiment page (Development environment), then `web/experiment.js` at the `getExperimentFlag` line, then DevTools on the Development preview. Take the identifier from the live page. Point at it with the cursor each time.

> Flagsmith assigns each visitor, records what they saw and what they clicked, and computes the results. One flag, two values: tell is the control, feel is the variant. The primary metric is get_readsharp. The guardrail is result_shared. At render, the page calls getExperimentFlag, then flushEvents. This ID is on the flag exposure event. And here is the same ID on the get_readsharp event. Back on the experiment page, the exposure count goes up.

### 1:20-1:30 Network panel with GPC on

Shot: DevTools Network, filter "flagsmith", GPC on, press Start. The list stays empty.

> Nothing is sent until you start, nothing is stored, and GPC is respected.

### 1:30-2:10 A full readout on simulated traffic, then the live test

Shot: docs/aa/analysis.md and docs/effect/analysis.md side by side, then the Flagsmith Development experiment pages for the two runs. Put a caption on screen for the whole stretch: "Simulated: 1,000 scripted visitors per run, Development environment". Second caption: "Identical arms: 52/500 vs 45/500" and "Planted +5: 43/498 vs 78/502".

> To show a full readout, I ran two simulated experiments through Flagsmith, a thousand scripted visitors each. First, two identical arms. A credible interval is the range where the true difference most likely sits. Here it runs from minus 5.1 to plus 2.3 points. It crosses zero, so the rule says keep running: that's noise. Then I planted a real 5-point lift. The variant converted 15.5 percent against 8.6. The interval is plus 2.9 to plus 10.9, clear of zero. P is 99.96 percent, the guardrail held, and the rule says ship.

Live-test line (record after the final snapshot). Shot: the counts line in docs/results/analysis.md. Don't show the Production P or interval on screen: the live test hasn't met the rule's gates, so they aren't a result.

> On the live site, only nine test results have reached Flagsmith so far, and one of those was my own launch check. The rule needs fifty per arm before it decides, so there's no decision yet, and the experiment keeps running.

The final snapshot (Sat 28 Nov 23:06 EST) failed the sample gate, so this line stands as written.

### 2:10-2:35 The rule applied: shipping with the flag

Shot: terminal or file view of docs/effect/rollout.md, then the Flagsmith experiment 1514 page showing it completed with `b`.

> On the planted-effect run, the rule said ship. I ended experiment 1514 with b as the winner. Before, the SDK served 9 a and 11 b. After, it served b to 20 of 20 fresh identities. No redeploy. The flag is both the experiment and the rollout.

### 2:35-2:55 Repo and close

Shot: the GitHub repo root, README top, then the `scripts` folder.

> For a paid app with no free trial, Flagsmith gave me the split, the tracking, the results and the rollout in one place. The repo is a kit anyone can reuse: setup script, analysis script and the pre-registration. Next is a first-party proxy, so Flagsmith no longer sees visitors' IP addresses.

---

## Final segment shot list (Phase D, after the snapshot)

The final snapshot gave branch 1 of the rule: no decision, keep running (sample gate failed: tell 3 exposures and 1 click, feel 6 and 1; each arm needs 50 and 5). So the last part of the video stays as scripted above. Nothing new needs filming in Production.

| Time | On screen | What to click | Line |
|---|---|---|---|
| inside 1:30-2:10, after the simulated readout | docs/results/analysis.md on GitHub (or in the editor), scrolled to the Run 1 counts line "control 1/3, feel 1/6" and the "Gates" block | Highlight "2. Sample: FAIL" and the branch line. Keep the P and interval lines off screen or out of focus | the live-test line above (nine results, one is the launch check, no decision yet) |
| optional 2-3 s cut-in, same stretch | docs/DECISION.md, top line "Branch 1 of the registered rule: no decision" | Scroll to the gate table (3/1 and 6/1 against 50/5) | no new words; the line above covers it |
| 2:10-2:35 (Round 4) | docs/effect/rollout.md, then Flagsmith Development experiment 1514 completed with `b` | Show the before (9 a / 11 b) and after (20 of 20 b) lines, then the completed status and rollout decision | the 2:10-2:35 lines as scripted |

Do not show the Production results page, its P or its interval as a result: the gates failed, so they aren't one. The dashboard screenshot for the submission form (field 9, image 1) is separate from the video.

## Shot list

| Time | On screen | What to click |
|---|---|---|
| 0:00-0:12 | Development preview result page, two windows (tell, feel) | Take the test in each window. Reload until each arm appears. |
| 0:12-0:22 | readsharp.app home, paywall line | Scroll to the no-free-trial line. |
| 0:22-0:35 | LinkedIn post and its analytics | Open the post, then its analytics, so impressions and clicks are readable. |
| 0:35-0:52 | EXPERIMENT.md on GitHub, commit time | Open the file, hover the commit time, scroll to the Design table power row. |
| 0:52-1:20 | Flagsmith flag, metrics, experiment page (Development) | Open the flag, then Experiments, then metrics. |
| 0:52-1:20 | web/experiment.js | Jump to `getExperimentFlag` and `flushEvents`. |
| 0:52-1:20 | Development preview, DevTools Network filtered "flagsmith" | Press Start reading, read, press Done reading, answer, press Check my answers. Click the `$flag_exposure` request, point at the ID. Click Get ReadSharp. Click the `get_readsharp` request, point at the same ID. Switch to the experiment page, refresh, show the exposure count up. |
| 1:20-1:30 | DevTools Network, GPC on | Reload with GPC on, press Start. Show the empty list. |
| 1:30-2:10 | docs/aa/analysis.md and docs/effect/analysis.md, then the two Development experiment pages; "Simulated" caption throughout | Highlight the two interval lines, then the P line of the planted run. After the snapshot: the counts line in docs/results/analysis.md for the live-test line. |
| 2:10-2:35 | docs/effect/rollout.md and experiment 1514 | Show the completed status and rollout decision `b`. |
| 2:35-2:55 | GitHub repo | Show README, scripts folder. |

## Recording checklist

- [ ] Film both arms on the Development PREVIEW (https://flagsmith-dev-preview.readfast-site.pages.dev). Production with `?optout` always shows tell, so it cannot show `feel`.
- [ ] Product on screen in the first 10 seconds (the speed test result page, then readsharp.app).
- [ ] 1080p recording.
- [ ] Browser zoom 125%.
- [ ] DevTools open, Network tab filtered to "flagsmith".
- [ ] GPC demo ready: Network panel with GPC on, press Start, nothing sent.
- [ ] Tabs open: LinkedIn post analytics, the Flagsmith Development experiment pages, docs/aa/analysis.md, docs/effect/analysis.md, docs/effect/rollout.md, EXPERIMENT.md on GitHub with its commit time visible. After the snapshot: docs/results/analysis.md.
- [ ] The identifier is generated live. Do a dry run first so you know where `$flag_exposure` and `get_readsharp` appear in the Network list.
- [ ] The "Simulated" caption is on screen for the whole 1:30-2:10 stretch, and the word "simulated" is spoken.
- [ ] Reach numbers are copied from LinkedIn's analytics as shown, not rounded up.
- [ ] Nothing from Production's results page, P or interval recorded or shown.
- [ ] Time the read-aloud and the final cut. Aim for 2:30 to 2:55, target 2:45: the submission form requires under 3 minutes.
- [ ] Upload to YouTube or Loom, public or unlisted (the form's options). The link must open logged out: test it in a private window before submitting.

## Changes from plan section 11

1. 1:25-1:35: "at 1,000 per arm" became "at about 500 per arm". Each validation run had 1,000 identities in total (A/A: 500 and 500; planted effect: 498 and 502).
2. 0:27-0:45: the plan has no quote, so I wrote narration from EXPERIMENT.md and docs/RUNBOOK.md: the commit pushed at 22:08:43Z, the experiment created at 22:12:00Z, and the power line (at 300 per arm, an observed 4.3 points needed; the "to reach 95 percent" tail was cut for length).
3. 0:45-1:15: the plan has no quote, so I wrote narration for the flag, metrics, the render snippet and the one-identifier walk-through.
4. 1:25-1:35: added a spoken line, "Both are Development validation runs", so the numbers are not mistaken for results, plus the two P values (0.23 and 99.96 percent). The plan quote itself is unchanged apart from the number fix.
5. 1:35-2:15: the plan has no quote, so I wrote narration with Phase D fill-ins, one version for keep running and one for ship.
6. 2:15-2:40: the plan quote "The flag is both the experiment and the rollout." is kept word for word, moved to the end of the narration. Added narration from docs/effect/rollout.md and a shorter ship alternative.
7. 2:40-2:55: the plan has no quote, so I wrote narration from the plan row and the Transport row in EXPERIMENT.md (direct to Flagsmith, so Flagsmith receives the IP; the first-party proxy is the next step).
8. 0:00-0:12 and 0:12-0:27: quotes used word for word, with the italic markers dropped.
9. 1:15-1:25: quote used word for word.
10. Fact fixes after review: the power line keeps "to reach 95 percent"; the live site's buttons are Start reading, Done reading and Check my answers (Show my result is the demo's); shipping feel in Production means ending the experiment with feel (gate G5), not flipping a flag; the proxy line says Flagsmith would no longer see visitors' IP addresses.
11. Sat 28 Nov rewrite (Claude; Codex was at its usage limit), at the owner's request to lead with reach and with what Flagsmith did. Production traffic is far below the rule's gates (tell 3 / feel 6 exposures at 12:47 EST), so the Production readout section is gone. In its place: a reach segment with real LinkedIn numbers as fill-ins (0:22-0:35); an opening line in the Flagsmith segment on what Flagsmith does; the old 10 s noise-vs-planted segment expanded into a full readout of the two Development runs, called simulated in speech and on screen (1:30-2:10); one live-test line with the final count; and a closing line on Flagsmith. Dropped: "Only very large effects are detectable" and the Production P, interval and ship alternates. Timings shifted to fit. No new numbers: every figure is from EXPERIMENT.md, docs/aa/analysis.md, docs/effect/analysis.md or docs/effect/rollout.md, or is a fill-in.
