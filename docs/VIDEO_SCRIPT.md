# Demo video script: ReadSharp "Tell vs Feel" (Toggle Wars, Track 01)

Spoken words: 364 (every blockquote line, which is exactly the path you read). With the marked pauses (15 s in all, see "Read-aloud with pauses" below) the read takes about 2:49 at a normal 150 words per minute, and about 3:00 read slowly, so keep a normal conversational pace. If a timed take runs past 2:55, drop "That's just noise." and cut the 2 s pause to 1 s. The form requires under 3:00.

How to use this: read only the lines that start with ">". Everything else is a note to you. Bracketed text is a fill-in you supply.

The story: what Flagsmith did for a small paid app, the real reach of your post, a full readout on 1,000 simulated visitors (always called simulated), and one line on the live test.

## Fill-ins, and when to record

| Fill-in | Where it comes from | When |
|---|---|---|
| Reach (not spoken) | LinkedIn's analytics for your wave 1 post, on screen in the 0:19-0:30 shot. The line says "you can see the post's reach right here", so the real numbers show on screen and nothing is read out or rounded. | Filled |
| [N] | docs/results/analysis.md after the final snapshot: tell exposures plus feel exposures, minus 1 for your own canary visit. **Final: 9 result views (tell 3, feel 6), one of them your own launch check**, so the line below says nine and names the check (snapshot as of Sat 28 Nov 23:06:19 EST). | Filled |

- **Record now:** everything except the one live-test line in 1:20-2:15.
- **Record after the final snapshot:** the live-test line. The final snapshot is the first results refresh at or after Sat 28 Nov 23:06 EST (Phase D). The submission target is Sun 08:00 EST.
- **Until then, don't open the Production experiment's results page** in Flagsmith, or any P value or interval for Tell vs Feel. Every Flagsmith shot you record now (the flag, the metrics, the experiment page with the exposure count going up) is in the **Development** environment.

---

## Read-aloud with pauses

Read this one while recording. Each [pause] is a silent hold: use it to click, switch tabs or let a number sit on screen. Times are where each paragraph starts at 150 words per minute; the read ends at about 2:49.

Pauses and what they are for: 2 s after "right here" so the LinkedIn numbers can be read; 1 s holds at the end of a segment for the cut to the next shot; 1 s after "flushEvents", "exposure event" and "Get ReadSharp" to click the next request in DevTools; 1.5 s after the privacy line so the empty Network list is seen; 1 s after "That's just noise" between the two runs; 1 s before "The flag is both the experiment and the rollout" so the key line lands.

**0:00** Same result, two next steps. One tells readers their practice pace. The other lets them feel it, on the passage they just read. [pause 1s]

**0:10** That matters because ReadSharp is a paid speed reader with no free trial, so this test is where visitors decide. [pause 1s]

**0:19** I shared it on LinkedIn, and you can see the post's reach right here. [pause 2s] From there, Flagsmith split every eligible visitor fifty-fifty. [pause 0.5s]

**0:30** Before launch, I pushed the hypothesis, the metric, the guardrail and the decision rule to GitHub, minutes before I created the experiment. [pause 1s]

**0:40** So where does Flagsmith fit in? It assigns each visitor, records what they saw and clicked, and works out the results. One flag, two values: tell is the control, feel is the variant. At render, the page calls getExperimentFlag, then flushEvents. [pause 1s] Here's the ID on the exposure event, [pause 1s] and here's the same ID on the click that counts, Get ReadSharp. [pause 1s]

**1:09** And on privacy: nothing is sent before you press Start, nothing is stored, and with GPC on, nothing goes out at all. [pause 1.5s]

**1:20** On the live site, only nine results have reached Flagsmith so far, and one of them was my own launch check. The rule needs fifty per arm, so there's no decision yet, and the test keeps running. [pause 1s]

**1:36** So to show a full readout, I ran two simulated experiments through Flagsmith, a thousand scripted visitors each. First, two identical arms. The credible interval, where the true difference most likely sits, runs from minus 5.1 to plus 2.3 points. It crosses zero, so the rule says keep running. That's just noise. [pause 1s] Then I planted a real 5-point lift. Now the interval is plus 2.9 to plus 10.9, P is 99.96 percent, and the guardrail held, so the rule says ship. [pause 1s]

**2:15** And shipping is just ending the experiment. I picked b as the winner. Before that, the SDK served 9 a and 11 b. Right after, all 20 fresh identities got b, with no redeploy. [pause 1s] The flag is both the experiment and the rollout.

**2:34** For a small paid app, Flagsmith gave me the whole loop in one place: the split, the tracking, the results and the rollout. And it's all in the repo, ready for anyone to reuse. [pause 1s]

---

## Final cut (Sun 29 Nov 2026, 01:00 EST)

Made from the owner's narration (recorded 00:01 EST, read from "Read-aloud with pauses" above). Claude captured the screen and edited it. Pauses longer than 0.62 s were shortened; no words were cut or reordered. Length 2:53.8, 1920x1080, 30 fps, H.264 and AAC.

- **Face:** the owner's webcam recording runs as a round bubble in the bottom-right corner (top-right over the chart and the rollout panel, so it covers no numbers). It has the same pause cuts as the audio, frame by frame, so the lips stay in sync. It fades out before the end card.
- **Captions:** the narration is burned in as subtitles at the bottom centre: 39 cues, timed to the pauses in the edited voice, with numbers shown as digits. The same cues are in docs/video-captions.srt, for YouTube's subtitle upload or for reading. The shot labels moved to the top-left. The graphics keep their numbers above the subtitle area, and on-screen text is not doubled: the "flag is both" card has no subtitle.
- **Voice (01:40 EST revision):** the recording was very muffled (2-5 kHz about 25-33 dB below the low end, roughly 10 dB under normal speech) and quiet (-31 LUFS). A corrective EQ restores 1-8 kHz to a typical speech balance, within about 2 dB per band, with a small lift at 2-3.5 kHz for clarity. The chain then de-esses, compresses gently, and sets loudness to -14 LUFS (two-pass, true peak -1.5 dBFS). There was no background noise to remove: the camera app had already gated it.

What is on screen, in order:

| Time | Shot |
|---|---|
| 0:00 | Both arms side by side on the Development preview, after a real run of the test (308 words in about a minute, 3 of 3 right). Feel replays its reader |
| 0:10 | readsharp.app, "No free trial" highlighted |
| 0:20 | LinkedIn post analytics (the owner's post, numbers as live on 29 Nov) |
| 0:25 | Flagsmith, Production, Tell vs Feel: 100% rollout, 50/50 |
| 0:30 | EXPERIMENT.md on GitHub: REGISTERED, hypothesis, primary metric, guardrail, decision rule |
| 0:41 | Flagsmith: the flags, the metrics, the Production exposures table, then the flag's control `tell` and variant `feel` |
| 0:57 | web/experiment.js: `getExperimentFlag` and the flush |
| 1:03 | The Development preview with a panel of the requests it sent to Flagsmith, captured live: the same identifier on `$flag_exposure` and on `get_readsharp` |
| 1:12 | Global Privacy Control on: a whole run, 0 requests, nothing stored |
| 1:22 | Flagsmith, Production, as of 04:06 UTC (the final snapshot): 9 enrolled, still collecting data; then docs/DECISION.md (branch 1) |
| 1:36 | Flagsmith, Development: the two validation experiments |
| 1:42 | A chart of the two simulated runs' intervals (-5.1 to +2.3, then +2.9 to +10.9; P 99.96%), labelled simulated throughout |
| 2:17 | Flagsmith, experiment 1514 completed with b; then what the SDK served to 20 fresh identities before (9 a, 11 b) and after (20 b) |
| 2:34 | "The flag is both the experiment and the rollout." |
| 2:38 | The repo: README "How Flagsmith is used", then the file list |
| 2:51 | End card with the repo and the live page |

The Production results page appears only as Flagsmith showed it: no win probability or interval, because there was not enough data. Nothing in Flagsmith or on LinkedIn was changed to make the video.

---

## Script, row by row

### 0:00-0:10 Test result, both arms side by side

Shot: the live result page on the Development preview, `tell` and `feel` in two windows. The product (the ReadSharp speed test) is on screen from the first second.

> Same result, two next steps. One tells readers their practice pace. The other lets them feel it, on the passage they just read.

### 0:10-0:19 readsharp.app and the paywall line

Shot: readsharp.app, then scroll to the line that says there is no free trial.

> That matters because ReadSharp is a paid speed reader with no free trial, so this test is where visitors decide.

### 0:19-0:30 Reach

Shot: your LinkedIn post, then its analytics (impressions and clicks visible).

> I shared it on LinkedIn, and you can see the post's reach right here. From there, Flagsmith split every eligible visitor fifty-fifty.

### 0:30-0:40 EXPERIMENT.md and its GitHub timestamp

Shot: EXPERIMENT.md on GitHub, then the commit time. Point at the hypothesis, the metric, the guardrail, the decision rule, then the power row.

> Before launch, I pushed the hypothesis, the metric, the guardrail and the decision rule to GitHub, minutes before I created the experiment.

### 0:40-1:09 Flagsmith flag, metrics, experiment, render snippet, DevTools

Shot: the flag `speed_test_next_step`, then the metrics and the experiment page (Development environment), then `web/experiment.js` at the `getExperimentFlag` line, then DevTools on the Development preview. Take the identifier from the live page. Point at it with the cursor each time.

> So where does Flagsmith fit in? It assigns each visitor, records what they saw and clicked, and works out the results. One flag, two values: tell is the control, feel is the variant. At render, the page calls getExperimentFlag, then flushEvents. Here's the ID on the exposure event, and here's the same ID on the click that counts, Get ReadSharp.

### 1:09-1:20 Network panel with GPC on

Shot: DevTools Network, filter "flagsmith", GPC on, press Start. The list stays empty.

> And on privacy: nothing is sent before you press Start, nothing is stored, and with GPC on, nothing goes out at all.

### 1:20-2:15 The live test, then a full readout on simulated traffic

Live-test line first. Shot: the counts line in docs/results/analysis.md. Don't show the Production P or interval on screen: the live test hasn't met the rule's gates, so they aren't a result. The final snapshot (Sat 28 Nov 23:06 EST) failed the sample gate, so this line stands as written.

> On the live site, only nine results have reached Flagsmith so far, and one of them was my own launch check. The rule needs fifty per arm, so there's no decision yet, and the test keeps running.

Then the simulated readout. Shot: docs/aa/analysis.md and docs/effect/analysis.md side by side, then the Flagsmith Development experiment pages for the two runs. Put a caption on screen for the whole stretch: "Simulated: 1,000 scripted visitors per run, Development environment". Second caption: "Identical arms: 52/500 vs 45/500" and "Planted +5: 43/498 vs 78/502".

> So to show a full readout, I ran two simulated experiments through Flagsmith, a thousand scripted visitors each. First, two identical arms. The credible interval, where the true difference most likely sits, runs from minus 5.1 to plus 2.3 points. It crosses zero, so the rule says keep running. That's just noise. Then I planted a real 5-point lift. Now the interval is plus 2.9 to plus 10.9, P is 99.96 percent, and the guardrail held, so the rule says ship.

### 2:15-2:34 The rule applied: shipping with the flag

Shot: terminal or file view of docs/effect/rollout.md, then the Flagsmith experiment 1514 page showing it completed with `b`.

> And shipping is just ending the experiment. I picked b as the winner. Before that, the SDK served 9 a and 11 b. Right after, all 20 fresh identities got b, with no redeploy. The flag is both the experiment and the rollout.

### 2:34-2:49 Repo and close

Shot: the GitHub repo root, README top, then the `scripts` folder.

> For a small paid app, Flagsmith gave me the whole loop in one place: the split, the tracking, the results and the rollout. And it's all in the repo, ready for anyone to reuse.

---

## Final segment shot list (Phase D, after the snapshot)

The final snapshot gave branch 1 of the rule: no decision, keep running (sample gate failed: tell 3 exposures and 1 click, feel 6 and 1; each arm needs 50 and 5). So the last part of the video stays as scripted above. Nothing new needs filming in Production.

| Time | On screen | What to click | Line |
|---|---|---|---|
| start of 1:20-2:15, before the simulated readout | docs/results/analysis.md on GitHub (or in the editor), scrolled to the Run 1 counts line "control 1/3, feel 1/6" and the "Gates" block | Highlight "2. Sample: FAIL" and the branch line. Keep the P and interval lines off screen or out of focus | the live-test line above (nine results, one is the launch check, no decision yet) |
| optional 2-3 s cut-in, same stretch | docs/DECISION.md, top line "Branch 1 of the registered rule: no decision" | Scroll to the gate table (3/1 and 6/1 against 50/5) | no new words; the line above covers it |
| 2:15-2:34 (Round 4) | docs/effect/rollout.md, then Flagsmith Development experiment 1514 completed with `b` | Show the before (9 a / 11 b) and after (20 of 20 b) lines, then the completed status and rollout decision | the 2:15-2:34 lines as scripted |

Do not show the Production results page, its P or its interval as a result: the gates failed, so they aren't one. The dashboard screenshot for the submission form (field 9, image 1) is separate from the video.

## Shot list

| Time | On screen | What to click |
|---|---|---|
| 0:00-0:10 | Development preview result page, two windows (tell, feel) | Take the test in each window. Reload until each arm appears. |
| 0:10-0:19 | readsharp.app home, paywall line | Scroll to the no-free-trial line. |
| 0:19-0:30 | LinkedIn post and its analytics | Open the post, then its analytics, so impressions and clicks are readable. |
| 0:30-0:40 | EXPERIMENT.md on GitHub, commit time | Open the file, hover the commit time, scroll to the Design table power row. |
| 0:40-1:09 | Flagsmith flag, metrics, experiment page (Development) | Open the flag, then Experiments, then metrics. |
| 0:40-1:09 | web/experiment.js | Jump to `getExperimentFlag` and `flushEvents`. |
| 0:40-1:09 | Development preview, DevTools Network filtered "flagsmith" | Press Start reading, read, press Done reading, answer, press Check my answers. Click the `$flag_exposure` request, point at the ID. Click Get ReadSharp. Click the `get_readsharp` request, point at the same ID. |
| 1:09-1:20 | DevTools Network, GPC on | Reload with GPC on, press Start. Show the empty list. |
| 1:20-2:15 | docs/aa/analysis.md and docs/effect/analysis.md, then the two Development experiment pages; "Simulated" caption throughout | Highlight the two interval lines, then the P line of the planted run. After the snapshot: the counts line in docs/results/analysis.md for the live-test line. |
| 2:15-2:34 | docs/effect/rollout.md and experiment 1514 | Show the completed status and rollout decision `b`. |
| 2:34-2:49 | GitHub repo | Show README, scripts folder. |

## Recording checklist

- [ ] Film both arms on the Development PREVIEW (https://flagsmith-dev-preview.readfast-site.pages.dev). Production with `?optout` always shows tell, so it cannot show `feel`.
- [ ] Product on screen in the first 10 seconds (the speed test result page, then readsharp.app).
- [ ] 1080p recording.
- [ ] Browser zoom 125%.
- [ ] DevTools open, Network tab filtered to "flagsmith".
- [ ] GPC demo ready: Network panel with GPC on, press Start, nothing sent.
- [ ] Tabs open: LinkedIn post analytics, the Flagsmith Development experiment pages, docs/aa/analysis.md, docs/effect/analysis.md, docs/effect/rollout.md, EXPERIMENT.md on GitHub with its commit time visible. After the snapshot: docs/results/analysis.md.
- [ ] The identifier is generated live. Do a dry run first so you know where `$flag_exposure` and `get_readsharp` appear in the Network list.
- [ ] The "Simulated" caption is on screen for the whole 1:20-2:15 stretch, and the word "simulated" is spoken.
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
12. Sat 28 Nov, 23:50 EST rewrite of the spoken lines only (Claude; Codex was at its usage limit), at the owner's request to sound more natural and stay under 3:00. Added spoken connectors ("That matters because", "So where does Flagsmith fit in?", "And on privacy", "So to show a full readout", "And shipping is just ending the experiment"). The live-test line now comes before the simulated readout, so the story runs: live test too small, simulated readout, the rule says ship, ship with the flag. Cut for time: the spoken 22:08 UTC timestamp (the commit time stays on screen), the power line, the metric and guardrail names in the Flagsmith segment (the click on Get ReadSharp is named as the click that counts), the planted run's conversion rates (the interval and P stay), and the proxy line in the close. No new numbers.
13. Sat 28 Nov, about 23:55 EST: the reach line no longer reads out numbers. LinkedIn's analytics weren't available to Claude (sign-in page), and numbers aren't invented, so the line points at the analytics on screen instead. No fill-ins remain.
14. Sat 28 Nov, about 00:05 EST Sun: pauses marked at the owner's request (15 s in all), in a new "Read-aloud with pauses" section, and every time range re-timed to the read at 150 words per minute (ends about 2:49). Cut "Back in Flagsmith, the exposure count goes up." and its shot: Flagsmith shows new exposures minutes late, so the count would not visibly rise during the take, and the line pushed a slow read past 3:00.
