# Submission map: Toggle Wars (WeMakeDevs x Flagsmith)

The field list below is the real form at https://www.wemakedevs.org/hackathons/flagsmith/submit, pasted by the owner on Fri 27 Nov 2026 (about 23:30 EST). Every field has a source or an owner. The draft answers further down were written by Claude (Codex was out of usage); the owner edits them into their own voice. Phase D filled the results (Sun 29 Nov, after the 23:06 EST snapshot).

Deadline: Sun 29 Nov 2026, 09:30 EST (8:00 PM IST). Our target: Sun 08:00 EST. Submitting is gate G7: the owner clicks Submit and saves the confirmation. The form can be edited until the deadline.

## Fields

| # | Field (form wording) | Required | Source | Owner | Ready? |
|---|---|---|---|---|---|
| 1 | Project title | yes | README.md title | owner confirms | yes |
| 2 | Which tracks are you entering? | yes | Track 1, Test Something Real, only. The form allows several, but the hackathon rules (plan section 1, checked 2026-11-26) say one track per team. | owner | yes |
| 3 | Demo video (under 3 minutes, YouTube or Loom, public or unlisted; "Show the problem, what you built, and how Flagsmith fits in") | yes | docs/VIDEO_SCRIPT.md. The owner recorded the narration; Claude captured the screen and edited the cut (2:53.8, 1080p, file `ReadSharp-Tell-vs-Feel-demo.mp4` in the owner's OneDrive Videos folder, made Sun 29 Nov 01:00 EST). See "Final cut" in docs/VIDEO_SCRIPT.md for what is on screen. | owner uploads (YouTube unlisted or Loom) | video made; link pending: the owner uploads, then Claude checks it opens logged out |
| 4 | GitHub repository (public, README with setup steps and how you used Flagsmith) | yes | https://github.com/ovevayrus/readsharp-tell-vs-feel (MIT) | owner pushes the final state (gate G6) | yes: Results and Decision filled (Phase D); final push at G6 |
| 5 | Live demo or deployment | no | https://readsharp.app/reading-speed-test (the live page under test) | owner | yes |
| 6 | What did you build, and what problem does it solve? ("Who would use it, and how does it work?") | yes | Draft A below; README summary, The problem, The hypothesis | owner edits | draft ready |
| 7 | Which parts of Flagsmith did you use? | yes | Draft B below; README "How Flagsmith is used" | owner edits | draft ready |
| 8 | [Track 1] Walk us through your experiment (hypothesis, variants, split, metric and events, what the results showed) | optional, answer it | Draft C below; EXPERIMENT.md; results from docs/results/analysis.md | owner edits | yes: Draft C results filled from docs/results/analysis.md |
| 9 | [Track 1] Experiment results: screenshots of results in Flagsmith (JPG/PNG/WebP/GIF/AVIF, 5 MB each, up to 3) | optional, answer it | 1. Production "Tell vs Feel" (1512) results page at the final snapshot (Phase D, after 23:06 EST Sat). 2. The A/A check (965) page, already taken (results as of 00:20 UTC Sat). 3. The Planted effect check (1514) page, completed with b. | saved by Claude, read-only, Sun 29 Nov 00:45 EST | ready: 1. docs/results/flagsmith-1512-results-as-of-2026-11-29T0406Z.png (shows "As of 29 Nov 2026, 04:06 UTC", the final snapshot; 9 enrolled, still collecting data, no P or interval). 2. docs/aa/flagsmith-965-aa-check.png. 3. docs/effect/flagsmith-1514-completed.png. Each is a PNG under 200 KB |
| 10 | [Track 2] How does your agent work with Flagsmith? | no | not entered | n/a | skip |
| 11 | [Track 3] How did you build on self-hosted Flagsmith? | no | not entered | n/a | skip |
| 12 | [Track 4] What does your skill do? | no | not entered | n/a | skip |
| 13 | [Track 4] Token count for your demo run | no | not entered | n/a | skip |
| 14 | What did you like about Flagsmith, and what would you improve? | yes | Draft D below; .omc/progress.txt (A1, A2, C logs) | owner edits (it is their feedback) | draft ready |

The form counts 7 required answers: fields 1, 2, 3, 4, 6, 7 and 14.

## Final answers to paste (Sun 29 Nov 2026, 02:30 EST)

Written by Claude from the repo's own records (Codex was out of usage). Every number is checked against README.md, EXPERIMENT.md, docs/RUNBOOK.md, docs/results/analysis.md and docs/proof/. If a form box has a character limit, cut from the end of a section, never the numbers in "What the results showed". Drafts A to D further down are the earlier versions.

### 1. Project title

Tell vs Feel: a pre-registered Flagsmith A/B test on a real paid app

### 2. Which tracks are you entering?

Track 1: Test Something Real (only this track)

### 3. Demo video

[YouTube link, unlisted, 2:54. Paste it after the upload.]

### 4. GitHub repository

https://github.com/ovevayrus/readsharp-tell-vs-feel

### 5. Live demo or deployment

https://readsharp.app/reading-speed-test

### 6. What did you build, and what problem does it solve?

ReadSharp is my speed reader for Windows. It's paid (US$2.99 a month) and has no free trial, so its free reading speed test is where a curious visitor decides whether the app is for them. Until now the result ended with a number: your practice pace. I wanted to know whether telling people that number sells the app as well as letting them feel it.

So I ran a real, pre-registered A/B test on the live page, with Flagsmith deciding who sees what:
- **tell** (control): the result and the practice-pace sentence, as before.
- **feel** (variant): the same, plus a small reader that plays the rest of the passage the visitor just read, one word at a time, at their own practice pace. They try the product on their own text before deciding.

The primary metric is clicks on Get ReadSharp, a button identical in both versions. The guardrail is successful shares of the result, so feel can't win by annoying people.

Who would use it: product teams that want to test a change on real users without fooling themselves or breaking a privacy promise. The public MIT repo is a reusable kit:
- **Setup as code.** One idempotent script creates the flag, metrics and experiment through the Flagsmith CLI. It refuses to launch in Production unless the pre-registration commit is already pushed.
- **A privacy-gated browser module.** Nothing is sent before the visitor presses Start and nothing is stored in the browser. Global Privacy Control, `?optout`, and European or UTC time zones are excluded.
- **Validation before launch.** Scripted A/A and planted-effect runs, an end-to-end suite whose session counts matched Flagsmith's exposure counts exactly, and a launch canary seen end to end.
- **An analysis script.** It reads Flagsmith's results and applies the registered decision rule, validity gates first. 198 automated tests cover the code.

How it works: when the result renders, the page calls `getExperimentFlag`, which assigns the version and records the exposure, then flushes at once. Clicks go out with `trackEvent` under the same random per-view ID. Flagsmith computes the Bayesian results, and ending the experiment with a rollout decision ships the winner through the same flag, with no redeploy.

To see both versions without touching the live experiment, use the Development preview: https://flagsmith-dev-preview.readfast-site.pages.dev/reading-speed-test

Flagsmith parts used: a multivariate flag whose string value (`tell` or `feel`) is the remote config the page reads; Experimentation with three metrics on the managed warehouse and Bayesian results; the JavaScript SDK (transient identities, `getExperimentFlag`, `trackEvent`, `flushEvents`); the Node SDK for validation traffic and rollout checks; CLI v2 and the Admin API for setup as code and for ending an experiment with a rollout decision. All on Flagsmith Cloud.

### 7. Which parts of Flagsmith did you use?

**The real form shows checkboxes here (seen Sun 29 Nov, 02:40 EST).** Tick: Feature flags, Experimentation (A/B tests), Remote config (the page reads the flag's string value, `tell` or `feel`), Flagsmith CLI, Flagsmith API, Flagsmith Cloud. Leave unticked: Segments (the project creates and targets none; Flagsmith's experiment uses an internal rollout segment of its own), Flagsmith MCP server (used once, before the build, only to list organisations; nothing in the project uses it), Self-hosted Flagsmith.

Since this field has no text box, the paragraph "Flagsmith parts used" at the end of answer 6 carries the detail. The text below is kept for reference.

Flagsmith runs the whole loop. Take it out and there's no assignment, no exposure, no conversion data, no result and no rollout.

**Feature flags**
- One multivariate flag, `speed_test_next_step`, with control value `tell` and variation `feel` (weight 0 outside the experiment), in a Development and a Production environment.
- Two validation flags in Development, `aa_check` and `effect_check`.

**Experimentation**
- Production experiment "Tell vs Feel" (1512): 100% of eligible result views, split 50/50, created and started back to back after the pre-registration push.
- Three metrics on the managed warehouse: `get_readsharp` (primary, should increase), `result_shared` (guardrail, should not decrease) and `installer_download` (informational).
- Results: chance to be best, 95% credible intervals, exposures and rates per arm. I read them in the dashboard and through the results API with my own analysis script.
- Ending an experiment with a rollout decision. In Development I ended the planted-effect experiment with `b` as the winner, and the flag then served `b` to 20 of 20 fresh identities with no redeploy.

**JavaScript SDK (browser)**
- `identify()` with a transient identity: a random ID per result view, held in memory, which Flagsmith doesn't store.
- `getExperimentFlag()` at the moment the result renders, which assigns the arm and records the `$flag_exposure`.
- `trackEvent()` for the three metric events, sent only after an exposure, then `flushEvents()` at once. A keepalive fetch covers clicks that leave the page.
- An in-memory storage adapter and `cacheFlags: false`, so nothing touches localStorage.

**Node SDK**
- Scripted A/A and planted-effect traffic, 1,000 identities per run.
- A check of which value a flag serves to fresh identities (remote evaluation), used to prove the rollout.

**CLI v2 and the Admin API**
- `setup-flagsmith.mjs` drives `flagsmith init`, `feature` and `api` to create the flags, variations, metrics and experiments idempotently: a second run creates nothing.
- `complete-experiment.mjs` ends a Development experiment with a rollout decision and reads it back.
- Warehouse status, experiment status and the single final results refresh, for monitoring and the snapshot.

### 8. [Track 1] Walk us through your experiment

**Hypothesis.** ReadSharp has no free trial, so the speed-test result is the moment a visitor decides. Letting them feel their practice pace will get more of them to click Get ReadSharp than telling them the number, without lowering successful shares. Feel means continuing the passage they just read, in the real reader.

**Versions behind one flag.** `speed_test_next_step`:
- `tell` (control) shows the result and the practice-pace sentence.
- `feel` adds a mini reader that plays the ~50-word continuation of the passage at the visitor's practice pace. It ends with "That was N words per minute, X% faster than you just read".

The split is 50/50 over 100% of eligible result views. The unit is one result page view, identified by a random UUID held in memory.

**Metrics and events, from real clicks.**
- Exposure: `getExperimentFlag` at the moment the result renders, flushed at once.
- Primary: `get_readsharp`, a click on a button identical in both arms.
- Guardrail: `result_shared`, successful shares or copies only.
- Informational: `installer_download`.

Events are sent only after an exposure, under the same ID.

**Decided before any data.**
- **Pre-registration.** EXPERIMENT.md was pushed as REGISTERED at 22:08:43 UTC on 27 Nov, and the Production experiment was created 3 minutes later. The hypothesis, metrics, guardrail and decision rule were fixed before a single visitor.
- **Validity gates first.** No sample ratio mismatch; at least 50 exposures and 5 conversions per arm; wiring checks pass; launch canary seen.
- **Then the decision.** Ship `feel` only if P(feel beats tell) ≥ 95% and the guardrail isn't harmed. Keep `tell` if P ≤ 5%. Otherwise keep running and report the interval first.
- **Power, stated up front.** At about 300 per arm, an observed +4.3 points is needed to reach 95%, so only large effects are detectable.
- **One registered snapshot.** Sat 23:00 EST plus the measured ingestion lag, with one results refresh.

**Wiring checked before it counted.**
- **A/A run in Development** (1,000 scripted visitors): 52/500 against 45/500. The interval runs from −5.1 to +2.3 points and crosses zero, so the rule says keep running. Flagsmith's own banner called "Control is the winner" at 79% on these identical arms. The registered rule reads the interval and needs 95%, so it doesn't fall for that.
- **Planted +5-point run:** 43/498 against 78/502. The interval runs from +2.9 to +10.9, P is 99.96% and the guardrail held, so the rule says ship. Ending the experiment with `b` moved 20 of 20 fresh identities to `b` with no redeploy.
- **End-to-end suite on the Development preview:** 17 control and 12 feel sessions with 13 and 10 clicks. Flagsmith's counts grew by exactly those numbers.
- **Launch canary in Production:** seen end to end, with a 6-minute ingestion lag.

**What the results showed.**
- **Sample.** At the registered snapshot (Sat 28 Nov, 23:06 EST), only 9 eligible result views had reached Flagsmith: `tell` 3 with 1 click, `feel` 6 with 1 click (that click is my own launch check).
- **Decision.** The sample gate fails, so the rule stops at its first step: no decision, keep running. Nothing in Flagsmith or on the site was changed.
- **For the record only.** The 95% interval for feel minus tell runs from −63.3 to +32.5 points, and P(feel beats tell) is 0.28. Flagsmith itself shows "Collecting data", with no probability.
- **Guardrail.** No shares in either arm, so it's inconclusive.
- **Still needed.** Passing the gate alone takes 47 more visitors in `tell` and 44 in `feel`.
- **Why so few.** The LinkedIn post reached 364 members (687 impressions), but this was a holiday weekend and the privacy rules exclude some visitors.

**What I learned.** The pipeline works and is honest by construction: it finds and ships a planted effect, it doesn't call identical arms a winner, and on thin live traffic it says "not enough data" instead of telling a story. The constraint is traffic, not tooling. The experiment keeps running at 100%. Once each arm passes the gates, the same script and rule decide, and the same flag ships the result.

### 9. Screenshots (up to 3)

1. `docs/results/flagsmith-1512-results-as-of-2026-11-29T0406Z.png`: the live Production experiment at the registered snapshot (9 enrolled, collecting data).
2. `docs/aa/flagsmith-965-aa-check.png`: the A/A check on identical arms.
3. `docs/effect/flagsmith-1514-completed.png`: the planted-effect run, completed with `b` rolled out to everyone.

### 14. What did you like about Flagsmith, and what would you improve?

**What I liked**
- **Everything is scriptable.** The CLI and the API covered every step, so my whole setup is one script that a second run leaves unchanged. That made the launch repeatable and reviewable.
- **One flag from test to rollout.** Ending an experiment with a rollout decision means the flag that ran the test also ships the winner. I watched 20 of 20 fresh identities move to `b` the moment the experiment ended.
- **Transient identities.** They fit a privacy-first test: a random ID per view, nothing stored. Results in Development showed up within minutes.
- **Good defaults.** Bayesian results with a credible interval are the right default for product teams.

**What I'd improve**
1. **A created experiment serves the split before it starts.** It does so without recording exposures. Our Production experiment had a 26-second gap between create and start, and visitors in that window are missing from the results. Either don't serve until start, or offer create-and-start as one call.
2. **The sample-ratio check came back null.** `srm_p_value` was null even at 1,000 identities in Development, so I added my own chi-square check.
3. **The winner banner fired on noise.** On two identical arms, the dashboard said "Control is the winner" at 79% and suggested rolling it out. The docs say the banner appears at 95%. A banner on noise invites exactly the wrong decision.
4. **Privacy-first setup is undocumented.** The browser SDK uses localStorage by default and flushes events every 10 seconds. A privacy-first site needs an in-memory adapter and an immediate flush, and documented settings for that case would save a day.
5. **Results are aggregate only.** A single launch check (our canary) can't be looked up by identity. A per-identity event lookup would make launch checks easy.
6. **The CLI can leak the environment key.** It prints the request path, which contains the key, when a call fails (for example a 429 on an early refresh). I had to wrap it to redact the key.
7. **Retention isn't stated.** There's no stated retention period for transient identities and experiment events, and a privacy notice needs that number.

## Draft A: What did you build, and what problem does it solve?

ReadSharp is a paid speed reader for Windows with no free trial. Its free reading speed test is where a curious visitor decides whether the app is for them, and before this test the result only told them a practice pace as a number. I ran a real, pre-registered A/B test on that page with Flagsmith. In `tell` (control) the visitor gets the number. In `feel` they also read the rest of the passage they just finished, one word at a time, at that pace. The question is whether feeling the pace gets more people to click Get ReadSharp, without fewer of them sharing their result.

Visitors who take the test see one of the two versions, decided by one multivariate flag; the same flag ships the winner when the experiment ends. The repo is a kit other teams can reuse: setup as code for the flag, metrics and experiment, a privacy-gated browser module, scripted A/A and planted-effect validation runs, and an analysis script that applies the registered decision rule.

## Draft B: Which parts of Flagsmith did you use?

- A multivariate flag (`speed_test_next_step`: control `tell`, variation `feel` at weight 0 outside the experiment) in a Development and a Production environment, with v2 feature versioning.
- Experimentation: an experiment at 100% rollout and 50/50, a primary metric (`get_readsharp`, occurrence, increase), a guardrail (`result_shared`, should not decrease) and an informational metric, all on the managed warehouse.
- The JavaScript SDK in the browser: transient identities, `getExperimentFlag` at the moment the result renders (the exposure), `trackEvent` for conversions, and an immediate flush.
- The Node SDK for scripted validation traffic and for checking which value a flag serves.
- Flagsmith CLI v2 (`flagsmith init`, `feature`, `api`) to create everything idempotently, start the experiment only after the pre-registration was pushed, and read counts while it runs.
- The results API and dashboard: Bayesian chance to win, credible intervals and the sample-ratio check, read by our own analysis script too.
- Ending an experiment with a rollout decision, so the flag that ran the test serves the winner with no redeploy (shown on the planted-effect run in Development).

## Draft C: [Track 1] Walk us through your experiment

Hypothesis: letting visitors feel their practice pace on the passage they just read, in the real reader, will get more of them to click Get ReadSharp than telling them the pace, without lowering successful shares.

Variants and split: `tell` (control) and `feel` behind `speed_test_next_step`, 100% of eligible result page views, 50/50, with a random per-view identity held in memory. Visitors with GPC on, `?optout`, or a European, UTC or unknown time zone are excluded and send nothing.

Metric and events: the primary metric is `get_readsharp`, a click on a button that is identical in both arms. The guardrail is `result_shared` (successful shares only). `installer_download` is informational. The exposure is recorded with `getExperimentFlag` at the render moment and flushed at once, and events are sent only after an exposure. EXPERIMENT.md was pushed as REGISTERED (with the decision rule) before the Production experiment existed.

Power, stated up front: at 300 per arm an observed +4.3 points is needed to reach 95%, so only very large effects are detectable.

Validation (Development, scripted, never results): an A/A run gave 45/500 against 52/500, P 0.23, interval −5.1 to +2.3 points, so keep running. A planted +5-point run gave 78/502 against 43/498, P 0.9996, interval +2.9 to +10.9 points, so ship, and ending that experiment rolled the winner out with no redeploy.

Results: the rule could not decide yet. At the registered final snapshot (Sat 28 Nov 23:06 EST), only 3 views in `tell` and 6 in `feel` had reached a result, with 1 Get ReadSharp click in each (feel's one view and click are my own launch check; without it feel is 0 of 5). The rule's sample gate needs 50 exposures and 5 clicks per arm, so it stops at step 1: no decision, keep running, and nothing in Flagsmith or on the site was changed. For the record only, since the gates failed: the 95% interval for the difference runs from -63.3 to +32.5 points, which covers a big loss and a big gain; P(feel beats tell) is 0.28 (Flagsmith returns no probability below 50 identities and 5 conversions per arm); there were no shares in either arm, so the guardrail is inconclusive, not harmed; and the sample gate alone needs 47 more visitors in `tell` and 44 more in `feel`. Traffic was thin: about 30 hours over a holiday weekend. The planted-effect run in Development shows what the same pipeline does when an effect is real: P 0.9996, ship, and ending the experiment rolled the winner out with no redeploy. Full readout: docs/results/analysis.md and docs/DECISION.md in the repo.

## Draft D: What did you like about Flagsmith, and what would you improve?

Liked:
- The CLI and the API covered everything, so the whole setup is a script that a second run leaves unchanged.
- Ending an experiment with a rollout decision means the flag that ran the test also ships the winner.
- Transient identities fit a privacy-first test, and results in Development showed up within minutes.
- Bayesian results with a credible interval and a sample-ratio check are the right defaults.

Would improve:
- A created but not started experiment already serves the split without recording exposures. Our Production experiment had a 26-second gap between creation and start. Create should not serve until start, or create-and-start should be one call.
- `srm_p_value` came back null even at 1,000 identities in Development, so we added our own check.
- On two identical arms, the dashboard said "Control is the winner" at 79% and suggested rolling it out. The docs say the banner appears at 95% ("When a variation reaches a 95% chance of beating control, a recommendation banner suggests rolling it out", docs.flagsmith.com/experimentation/analyse-an-experiment, read 28 Nov 2026).
- The browser SDK uses localStorage by default and flushes events every 10 seconds. A privacy-first site needs an in-memory adapter and an immediate flush; documented defaults for that case would help.
- Results are aggregate only, so a single launch check (our canary) can't be looked up by identity.
- The CLI prints the request path, which holds the environment key, when a call fails (for example a 429 on an early refresh).
- No stated retention period for transient identities and experiment events.

## Final check (Phase D, Sat 28 Nov 2026, from 23:06 EST)

Plan section 8, item by item, with the evidence. Re-run the starred checks right before G7 if anything changes.

| Item | Status | Evidence |
|---|---|---|
| Public repo, MIT | done | `gh repo view ovevayrus/readsharp-tell-vs-feel`: visibility PUBLIC, license MIT |
| Clean secret scan* | done | Count-only scan of every tracked and untracked non-ignored file (98 files, 8 key values from the environment plus 6 key patterns): 0 matches at 23:09 EST. Re-run on the final push diff at G6 |
| README: problem and hypothesis | done | README "The problem", "The hypothesis" |
| README: how Flagsmith is used (flag, exposure snippet, events, metrics, results, rollout, CLI setup script) | done | README "How Flagsmith is used": `getExperimentFlag` snippet, Metrics, Results, Setup as code (`scripts/setup-flagsmith.mjs`) |
| README: setup on a clean clone | done | Phase C fresh clone of HEAD: `npm ci` 0, `npm test` 193/193, analysis and demo ran (.omc/progress.txt, C-05) |
| README: validation (A/A, planted effect, identity proof) | done | README "Validation"; docs/aa/, docs/effect/, docs/proof/ |
| README: results with the interval first | done | README "Results": opens with why there is no decision (required for a failed gate), then the interval, P, guardrail, expected loss, visitors needed, limitations |
| README: the decision under the rule | done | README "Decision"; docs/DECISION.md |
| README: limitations | done | README "Limitations" and the snapshot limitations under Results |
| README: the video link | **open** | waits for the owner's upload (D-06) |
| EXPERIMENT.md REGISTERED push predates the Production experiment | done | commit `cd7ede6`, pushed 22:08:43Z on 27 Nov; experiment 1512 `created_at` 22:12:00.842861Z (docs/results/experiment-status-2026-11-28T2308-EST.txt) |
| Validity gates reported honestly; README opens results with why | done | README top and "Results"; docs/results/analysis.md Gates block (Sample: FAIL) |
| Data: final-*.json holds the raw data | done | docs/results/final-2026-11-28T2306-EST.json (experiment details, exposures time series, all three metrics per arm; as_of 04:06:19Z) |
| Data: analysis.md agrees with Flagsmith's P within 2 points, or explains | done (explained) | Flagsmith's inference is `null` for every metric (below its 50-identity, 5-conversion threshold), so there is no Flagsmith P; stated in docs/results/analysis.md. Validation runs agreed within 1.8 and 0.6 points |
| Data: guardrail, expected loss, visitors needed stated | done | docs/results/analysis.md "Reading it" |
| DECISION.md follows the rule literally | done | docs/DECISION.md: branch 1 only, with the gate counts |
| Any flag change shown live, no redeploy | n/a (no change) | Branch 1 changes nothing. Experiment 1512 read back at 23:08:58 EST: running, rollout 100, split 50 (docs/results/experiment-status-2026-11-28T2308-EST.txt) |
| Video: 2:30-3:00, product in 10 s, one identifier, noise vs planted effect, 30 s on the interval, opens logged out | **upload open** | Made: 2:53.8 (ffprobe), the product on screen from 0:00, one identifier on the exposure and the click (1:03-1:11), noise vs planted effect with the interval explained (1:42-2:17, 35 s). Opens-logged-out check waits for the owner's upload |
| Admin: every member registered | owner confirms | Claude cannot see the registration list; the owner confirms every team member is registered |
| Admin: Flagsmith starred | done | `gh api user/starred/Flagsmith/flagsmith` returned HTTP 204 for the signed-in GitHub account |
| Admin: submitted by Sun 08:00 EST, confirmation saved | **open** | G7: the owner clicks Submit; save the confirmation to docs/submission-confirmation.png (or .txt) |

### Final form values

| # | Field | Final value |
|---|---|---|
| 1 | Project title | Tell vs Feel: a pre-registered Flagsmith A/B test on a real paid app |
| 2 | Tracks | Track 1: Test Something Real |
| 3 | Demo video | [owner's YouTube or Loom link, under 3:00, public or unlisted] |
| 4 | GitHub repository | https://github.com/ovevayrus/readsharp-tell-vs-feel |
| 5 | Live demo | https://readsharp.app/reading-speed-test |
| 6 | What did you build | "Final answers to paste", 6 |
| 7 | Which parts of Flagsmith | checkboxes: Feature flags, Experimentation, Remote config, Flagsmith CLI, Flagsmith API, Flagsmith Cloud |
| 8 | Walk us through your experiment | "Final answers to paste", 8 |
| 9 | Screenshots (up to 3) | 1. docs/results/flagsmith-1512-results-as-of-2026-11-29T0406Z.png 2. docs/aa/flagsmith-965-aa-check.png 3. docs/effect/flagsmith-1514-completed.png |
| 14 | Liked / would improve | "Final answers to paste", 14 |
