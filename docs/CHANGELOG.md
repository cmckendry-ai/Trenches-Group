# Changelog

Dated, newest first. One line per thing that changed in prod, in flags, or in
the repo. Write it at the end of every session.

## 2026-12-31 (partner run, 06:36 CT, first on the Monday and Thursday schedule)
- The run started on schedule, so the usage credit stop that blocked Dec 27 and 28 did not block this one.
- Website PRs collide. Connor's PC session opened trenches-hq PRs 35 (Trenches), 36 (Fenlo) and 38 (Vivid) between 01:53Z and 02:01Z on 2026-12-29, while the partner was building PR 37 for the same sites. Trial merges: 37 conflicts with 35 in 4 files and with 38 in 9. PRs 35 and 38 merge cleanly together.
- Partner error: PR 37 was built from main, and the live Vivid site matches PR 31, which is not merged. Deploying Vivid from main with only PR 37 would have restored the EverLights copy and reduced the quote form to one photo. Nothing was merged or deployed. Recommendation: use 35 and 38 (38 contains 31), close 37, redo only its leftovers on top. Waiting on Connor.
- Axe scan of Connor's branches, desktop and phone width: PR 35 leaves failures on the home, outreach, privacy, onboarding, chatbot intake, intake, proposal, portal and social intake pages (57 per width over 11 pages). PR 38 leaves 6 contrast failures on each of 5 pages scanned, plus 3 label mismatches on the light show page. The JellyFish page was not scanned.
- D1: 152 markets failed on credit, 0 reset rows, 85 jobs due (48 on Dec 29), 1,693 leads, 0 events since Dec 5, flags unchanged. Worker cron alive at 12:36Z.
- GitHub Actions: runner runs 206 to 234 all refused on billing, 29 in a row. PR 34 is still open.
- Order of operations changed: once PR 34 is merged, GitHub billing no longer has to wait for the Anthropic key, because the runner stops at the first refused call without failing campaigns. Tested locally only.
- Vivid: Smartlead 401 continues (failure mails Dec 29 and 30). Lightscout Dec 29 and 31 backfill found 0, and there is no coverage doc for Dec 30. The live light show page still shows the season that ended Dec 27.
- Practice rule added to business-partner/ROUTINE-PROMPT.md: before building a site fix, list open PRs and compare main with the live site.
- Still broken: Actions billing (also blocks deploys), API credit behind the runner key, Smartlead key, Stripe connector, Trenches chat bubble 404 (fixed in PR 35), OUTREACH_ENABLED false, HUMAN_REVIEW 1,121.

## 2026-12-29 (website fixes PR)
- Opened trenches-hq PR 37 at Connor's request: accessibility and privacy fixes for trenchesgroup.com and vividlightscapes.com. Automated scan failures went from 224 to 0 on Trenches and 92 to 0 on Vivid. Adds a Vivid privacy policy, adds Clarity and cookies to the Trenches policy, adds three security headers. Not merged, not deployed. Deploying needs GitHub billing fixed.
- Before it goes live: Connor confirms the policy promises listed in the PR, and a lawyer reads both policies. The Fenlo site is not included, its fixes go past Chap first.
- Still broken, found today: the trenchesgroup.com chat bubble script returns 404, so the chat does not load. The Trenches chatbot intake form has no destination set, so it cannot submit.

## 2026-12-29 (runner PR and website compliance check)
- Opened trenches-hq PR 34 at Connor's request: the runner exits after 5 idle minutes and stops on a Claude credit or key error without failing campaigns. Not merged. Merging makes it live, with no deploy step. PR 22 edits the same two files.
- Checked trenchesgroup.com, vividlightscapes.com and fenloservices.com for accessibility, cookies and security, from source and live. Contrast failures on all three. Google Analytics and Microsoft Clarity load on the Vivid and Fenlo sites with no privacy policy. The Trenches policy does not mention Clarity. The Fenlo review approval link publishes on a plain page load. No site was changed.
- Allowed the public website addresses in this environment's network settings, approved by Connor.

## 2026-12-29 (partner brief cut to Monday and Thursday)
- Connor said yes to weekly review 9, decision 3. The Trenches Business Partner schedule changed from daily to Monday and Thursday 06:36 CT, until the Anthropic key and GitHub billing are fixed. Next run 2026-12-31T12:36Z. That run, not Dec 29, is now the test of the usage credit warning.
- Three practice notes added to business-partner/ROUTINE-PROMPT.md: the new cadence, check Hyperagent before calling Connor quiet, never tag a future run [Certain].

## 2026-12-29 (weekly self evaluation 9, written by hand for the week ending 2026-12-27)
- Wrote `docs/reviews/2026-12-27-weekly.md`. Week: 34 markets minted and burned (152 total), 17 runner jobs refused on GitHub billing, 0 leads, 0 events, 0 commits to trenches-hq, partner 6 of 7 daily runs and the weekly run blocked by the usage credit stop. New findings: Connor was active in Hyperagent on Dec 22 while the partner reported him silent; the Dec 28 social batch aborted with no draft; the books routine holds a stale spreadsheet ID; 48 jobs due now.
- Both partner routines turned back on 2026-12-29T01:32Z at Connor's request. The scheduler repeated its usage credit warning, so the Dec 29 06:36 CT run is the test.

## 2026-12-29 (session check, 2026-12-29T01:30Z, not a scheduled run)
- The partner missed three scheduled runs: daily 2026-12-27 and 2026-12-28, and weekly self evaluation 9 (2026-12-28T00:36Z). The scheduler stopped them before start because the session's model needed usage credits on the owner's plan, then turned both routines off. Both were still off at this check. No docs/reviews/2026-12-27-weekly.md exists.
- Connor reported the Cloudflare connector signed in. Checked in the same turn: this session's connection was refused again, so D1 is still unread since 2026-12-22T12:36Z.
- Update 2026-12-29T01:33Z: Cloudflare connector reconnected by Connor and verified by D1 query. First read since Dec 22: campaigns FAILED 546, COMPLETED 78, PAUSED 2; burned on the credit error 152, reset rows 0; leads 1,693 (newest 2026-12-05T11:30Z); events since Dec 22: 0; prospector jobs due now 48; last runner heartbeat 2026-12-23T18:11Z. Flags unchanged. Stripe connector still needs reconnect.
- GitHub Actions still refuses the runner on billing: 20 refused jobs from run 206 (2026-12-23T22:59Z) to run 225 (2026-12-28T19:04Z), 0 successes.
- Smartlead 401 continues (LS-ERROR mails Dec 26, 27, 28).

## 2026-12-26 (daily partner run 66, 06:36 CT)
- GitHub Actions refused runner runs 212 to 215 (2026-12-25T13:51Z, 19:51Z, 2026-12-26T00:01Z, 05:56Z), ten refused jobs in a row since Dec 23 22:59 UTC, same billing annotation. No heartbeat since 18:11 UTC Dec 23; burned 152, refused 3,793, unchanged.
- D1 unreadable fourth day (Cloudflare connector sign-in refused). The brief's one ask is now the connector sign-in, verifiable by tomorrow's D1 query. The order-of-operations ask (key, then billing, then reset) moved to the dashboard after two briefs.
- Weekly Insights (fired 2026-12-25T22:05Z) read: it sources from the partner briefs in Sent, so it echoes them. Kept: suggestion 4 (Forge: stop loss plus billing check in the runner and briefs, alert once) and its three decisions (copy-paste fix steps; Skinny P-1004 with Q-1004 voided; drop two prospects), all already on the dashboard.
- Lightscout Dec 26 even day: 5 leads written, 4 with email (coffee and bakery, Clarksville and Cookeville), best even day since Dec 14; about 109 pending upload, no key. Smartlead 401 continues (LS-ERROR Dec 25 13:03 UTC, seventh). No Connor session since Dec 22 00:02 UTC; no reply to the Dec 22 to 25 questions; inbox nothing from a person.
- Dashboard v77 with history/2026-12-26; attention list updated (ten refused jobs, connector day 4, Lightscout result).
- Still broken: Actions billing, API credit behind the runner key, Cloudflare connector sign-in, Smartlead key, Stripe connector, Marketplace needs the PC, OUTREACH_ENABLED false, HUMAN_REVIEW backlog.

## 2026-12-25 (daily partner run 65, 06:36 CT)
- GitHub Actions refused runner runs 209 (2026-12-24T18:46Z), 210 (23:28Z) and 211 (2026-12-25T06:05Z), each in 8 seconds with the billing annotation; six refused jobs in a row since Dec 23 22:59 UTC. No runner heartbeat since 18:11 UTC Dec 23, so the orchestrator mints nothing: burned stays 152, refused 3,793. The same block covers Deploy app, Test apps and Site edit runner.
- D1 unreadable third day (Cloudflare connector sign-in refused). No database figure fresher than Dec 22.
- Order-of-operations ask repeated (second time): Anthropic key into the trenches-hq secret, then Actions billing, then the reset SQL (152 rows). Moves to the dashboard only from Dec 26.
- Smartlead 401 continues (LS-ERROR Dec 24 13:03 UTC, sixth). Lightscout Dec 25 backfill: 0 checked, 0 found, 23rd empty odd day (pool 1,041, 188 coverage docs); no Dec 24 coverage doc. Connor's client site-update email went out Dec 22 00:08 UTC, no reply on the thread. No Connor session since Dec 22 00:02 UTC; no answer to the Dec 22, 23, 24 questions. Inbox: nothing from a person.
- Dashboard v76 with history/2026-12-25.
- Still broken: Actions billing, API credit behind the runner key, Cloudflare connector sign-in, Smartlead key, Stripe connector, Marketplace needs the PC, OUTREACH_ENABLED false, HUMAN_REVIEW backlog.

## 2026-12-24 (daily partner run 64, 06:36 CT)
- GitHub Actions stopped the Prospector runner: runs 206 (2026-12-23T22:59Z), 207 (2026-12-24T03:17Z) and 208 (11:30Z) failed in 9 seconds with zero steps. Job annotation: "The job was not started because recent account payments have failed or your spending limit needs to be increased." Last good window: run 205, 17:21 to 18:11 UTC Dec 23 (idle). Same head sha bb4fb15 throughout, so no code change is involved.
- Actions minutes since 2026-11-28 (gh api runs, 74 rows): Prospector runner 70 runs, 3,224 minutes, 50.4 min per successful run. Every run since Dec 5 11:30 UTC was idle or burned markets. The workflow cron is hourly (17 past); GitHub delivered 4 to 6 windows a day, each held 50 minutes regardless of work.
- Consequence from the orchestrator code: no runner heartbeat means NO_RUNNER_ONLINE, so nothing mints and nothing burns until Actions runs again. The Dec 26 (2) and Dec 27 (20) batches are paused by GitHub, not by Connor.
- One ask in the brief: fix the Anthropic key (trenches-hq secret ANTHROPIC_API_KEY) BEFORE fixing Actions billing, then the reset SQL (152 rows). Verification: PROVIDER_SUCCESS in the first runner log after Actions resumes. Recommendation for Forge: exit the runner when nothing is READY, or dispatch it from the orchestrator, before re-funding Actions.
- D1 unreadable again (Cloudflare connector refused its sign-in); D1 figures are the Dec 22 read. Smartlead 401 continues (LS-ERROR Dec 23 13:03 UTC). Lightscout Dec 24 even-day run: no coverage doc by 12:36 UTC. No Connor session since Dec 22 00:02 UTC; no reply to the Dec 22 or Dec 23 questions. Inbox: marketing only.
- Practice rule added to business-partner/ROUTINE-PROMPT.md: price every idle loop against its budget and state the exhaustion date.
- Dashboard v75 with history/2026-12-24; attention list rewritten (runner stopped by GitHub, order of operations).
- Still broken: Actions billing, API credit behind the runner key, Cloudflare connector sign-in, Smartlead key, Stripe connector, Marketplace needs the PC, OUTREACH_ENABLED false, HUMAN_REVIEW backlog.

## 2026-12-23 (daily partner run 63, 06:36 CT)
- D1 unreadable this run: the Cloudflare Developer Platform connector refused its existing sign-in. All database figures below are log arithmetic on top of the Dec 22 D1 totals. Connor must reauthorize the connector at claude.ai/customize/connectors.
- Runner run 203 (02:24 to 03:14 UTC) claimed the 6 campaigns due at 2026-12-23T00:00Z and refused all 144 Claude calls ("Credit balance is too low"), 36 PROVIDER_FAILED, 0 PROVIDER_SUCCESS. Runs 201, 202 and 204 idle (287 lines). Burned 152 (146 + 6), refused 3,793 (3,649 + 144) since Dec 5.
- The GitHub proxy refuses the Actions secrets endpoint, so the last-updated time of ANTHROPIC_API_KEY cannot be read; the log is the only evidence that the key still had no credit at 02:24 UTC.
- Next due: 2 jobs at 2026-12-26T00:00Z, then 20, 6, 20, 17, 20, 3, 18 through Jan 2 (104 markets Dec 27 to Jan 2). Brief states the three-day lull and the cost of missing Dec 26 (2 FAILED rows).
- One ask (second time, moves to the dashboard after today): a funded org's key into the trenches-hq secret ANTHROPIC_API_KEY, verified by PROVIDER_SUCCESS in the first runner log after the Dec 26 mint.
- Smartlead 401 continues (LS-ERROR Dec 22 13:03 UTC). Lightscout Dec 23 backfill: 1 checked, 0 found, 22nd empty odd day; its note says the Dec 22 run wrote one phone-only lead and no coverage doc. No Connor session since Dec 22 00:02 UTC, no answer to the Dec 22 question, inbox empty, drafts unchanged.
- Dashboard v74 with history/2026-12-23; attention list rewritten (152 burned, D1 unreadable, Dec 26 lull).
- Still broken: API credit behind the runner key, Cloudflare connector sign-in, Smartlead key, Stripe connector, Marketplace needs the PC, OUTREACH_ENABLED false, HUMAN_REVIEW backlog.

## 2026-12-22 (daily partner run 62, 06:36 CT)
- Connor answered the Dec 21 brief through the session buttons: "Top-up done" (00:12 UTC), "Reset SQL run" (00:21), "Re-ran on prod" (00:23). Production shows none of the three: reset rows 0, burned 146. The partner verified each click by query within minutes and reported the miss each time.
- Runner runs 199 (01:28 to 02:18 UTC) and 200 (08:57 to 09:47 UTC): 212 Claude calls, all refused with "Credit balance is too low · Add funds: clau.de/add-funds", 0 PROVIDER_SUCCESS. The 8 campaigns due at 00:00 UTC minted 02:10 to 02:12 UTC and all FAILED. Refused calls 3,649 since Dec 5. Campaigns FAILED 540, COMPLETED 78, PAUSED 2. Events 0 for 17 days. Leads 1,693, 0 new.
- Runner key source confirmed from prospector-runner.yml: GitHub Actions secret ANTHROPIC_API_KEY (line 44). The brief's one ask: put a funded org's key in that secret; verification is PROVIDER_SUCCESS in the next runner log. Next due: 6 jobs at 2026-12-23T00:00Z.
- Monday Dec 21 routines read: Monday Brief sent 13:05 UTC (48 s); Books refresh stopped 13:06 UTC, Stripe connector not authorized (12th Monday); Marketplace Monitor stopped 13:50 UTC, no Chrome (13th Monday).
- Smartlead 401 continues (LS-ERROR Dec 20 and Dec 21). Lightscout Dec 22 run fired 08:21 UTC, no coverage doc by 12:37 UTC. Social batch draft unanswered. Inbox empty. Two Connor sessions from the Vivid PC (Dec 21 23:57 UTC, Dec 22 00:02 UTC), the first since Nov 29.
- Practice rule added to business-partner/ROUTINE-PROMPT.md: a reply saying a step is done is a claim, verified by query in the same turn.
- Dashboard v73 with history/2026-12-22; attention list rewritten (8 burned, reset not landed, Monday counts).
- Still broken: API credit behind the runner key, Smartlead key, Stripe connector, Marketplace needs the PC, OUTREACH_ENABLED false, HUMAN_REVIEW backlog.

## 2026-12-21 (daily partner run 61, 06:36 CT)

- Outcome C. The orchestrator minted 20 campaigns 2026-12-21T02:10:03Z to 02:10:13Z, one minute into runner run 196 (02:09 to 02:59 UTC), as the Dec 20 brief forecast (first runner window after 00:00 UTC). Run 196: 1,004 log lines, 17 campaign ids, 400 lines of `Credit balance is too low`, 100 PROVIDER_FAILED, 100 DISCOVERY_ERROR, 0 PROVIDER_SUCCESS. Run 197 (08:57 to 09:48 UTC): 459 lines, 4 campaign ids, 96 credit lines, 24 PROVIDER_FAILED. All 20 FAILED after 6 attempts each. Burned since Dec 5: 138 (was 118). Refused calls since Dec 5: 3,437 (was 2,941).
- D1 12:38 UTC: campaigns FAILED 532, COMPLETED 78, PAUSED 2, READY 0, RUNNING 0; minted since 2026-12-21T00:00Z: 20, all FAILED; prospector_jobs ran tonight 20, first 02:10:03Z; jobs due now 0 (next 8 at 2026-12-22T00:00Z, then 6, 2, 20, 6, 20, 17, 20, 3, 18 through Jan 2); reset rows 0; flags moved 0; events_1d 0, last event 2026-12-05T11:30:26Z (day 16); leads 1,693; runner last seen 2026-12-21T09:47:40Z; cron lease 12:36:03Z.
- Smartlead key still rejected (401); no new LS-ERROR mail in 24 h because the routine dedupes one per day (Dec 20 13:03 UTC was the last). Lightscout Dec 21 (odd day): email-backfill-2026-12-21, 0 of 1,040, 21st empty backfill. Drafts: Dec 21 social batch draft unanswered. No Connor session, inbox 24 h empty. 22 briefs, 0 replies.
- Container was replaced before this run; repo re-pulled at c6ebd9b, scratchpad path changed, no work lost (everything had been pushed).
- Practice rules from weekly review 8 section 8 change 3 committed to ROUTINE-PROMPT.md: (a) a daily run may rewrite the attention list when a fact in it is wrong; (b) every deadline in a brief carries what missing it costs and how it is undone. Attention item 1 updated today under rule (a).
- Brief sent (Gmail id below in git log is not recorded; subject "Trenches partner brief, December 21"), ask unchanged: A top up and reset, or B the flag UPDATE, before 2026-12-22T00:00Z; cost of neither stated (8 FAILED rows, about 50 Actions minutes). Dashboard v72 with history/2026-12-21.
- Still broken: credit out day 17 tonight; 1,121 HUMAN_REVIEW; OUTREACH_ENABLED false; Stripe connector; Smartlead key invalid and plaintext; PR 22 unmerged; four social batch drafts unposted. Monday routines (Monday Brief, Books, Marketplace) fire 13:03 to 13:50 UTC today, read tomorrow.

## 2026-12-20 (weekly self evaluation 8, 18:36 CT, fired 2026-12-21 00:36 UTC)

- Wrote `docs/reviews/2026-12-20-weekly.md`. Week to Dec 20: 0 events (day 16), 0 leads, 24 idle runner windows (runs 172 to 195), 0 campaigns minted, 118 still burned, 0 commits to trenches-hq, 11 PRs untouched, no production drift (worker Oct 22, bundle 6,079 lines, 29 modules). At 00:36 UTC: 20 jobs due, 0 minted, runner last seen 23:16 UTC, so the first mint and burn is still ahead. Partner 7 of 7 runs landed but stated a wrong wake time (Dec 20 01:20 UTC) in seven briefs; the code's own predicate resolves to Dec 21 00:00 UTC plus a runner heartbeat under 15 min. Smartlead key invalid (401) on every Reply Check run since Dec 19 19:02 UTC; rotation now forced. Vivid social batch draft landed Dec 21 00:24 UTC after two misses, so the PC is on. Three changes: rotate the Smartlead key and deploy PR 22 to retire the Reply Check; top up or flag off with honest stakes; two partner prompt rules (daily attention fixes, cost of missing a deadline in the same sentence). Decisions: top-up or flag, Smartlead rotation plus PR 22, push channel (third ask). Privacy hook refused git commands in the trenches-hq checkout and wc on the bundle; used gh api, Grep and Glob instead. Email sent, dashboard v71 with agents, attention and actions rewritten.

## 2026-12-20 (daily partner run 60, 06:36 CT)

- Outcome of the Dec 20 01:20 UTC "deadline": none of A, B or C. Nothing minted, because the deadline the partner gave since Dec 12 was wrong. The orchestrator's own due predicate, run against D1 today (12:40 UTC): 0 jobs due now, 20 due at 2026-12-21T00:00:00Z (Dec 20 6:00 PM CT). Cause: `prospector_jobs.last_run_at` is stored ISO with a `T` (2026-11-29T01:20:03Z) and is compared as a string against `datetime('now','-' || cadence_days || ' days')`, which SQLite renders with a space. `T` sorts after the space, so each job comes due at 00:00 UTC the day after its cadence mark, up to 23 h late. Second gate, not previously reported: `runDueProspectorJobs` returns NO_RUNNER_ONLINE unless a `runner_status` heartbeat is under 15 min old (PROSPECTOR_RUNNER_STALE_MINUTES, default 15, flag unset). The GitHub runner is online about 50 min every 4 to 6 h, so minting happens in the first runner window after 00:00 UTC, and the same runner burns the 20 in that window if credit is still out. Due schedule for the remaining 140 jobs (00:00 UTC each): Dec 21: 20, Dec 22: 8, Dec 23: 6, Dec 26: 2, Dec 27: 20, Dec 28: 6, Dec 29: 20, Dec 30: 17, Dec 31: 20, Jan 1: 3, Jan 2: 18.
- Correction owned in the brief: second date error this week (Dec 16 and 17 said Friday; Dec 12 to 19 said 01:20 UTC). Root cause: cadence arithmetic read, SQL predicate not tested. Practice rule added to ROUTINE-PROMPT.md PRACTICE NOTES: a deadline derived from code is run as the code's own predicate against D1 before it goes in a brief.
- Latent bug for a trenches-hq patch (not filed): mixed timestamp formats in the due comparison. A fix is `last_run_at <= strftime('%Y-%m-%dT%H:%M:%fZ','now','-' || cadence_days || ' days')` or storing `last_run_at` via `datetime('now')`.
- Runner runs 188 to 192 (Dec 19 14:13 to Dec 20 07:13 UTC): all idle, 287 lines, 0 `Credit balance is too low`, 0 PROVIDER_SUCCESS, 0 campaign ids. Run 191 (00:59 to 01:50 UTC) spanned the stated deadline and claimed nothing. Worker cron alive: `cron_leases` scheduled-main renewed 2026-12-20T12:40:03Z.
- D1 12:40 UTC: campaigns FAILED 512, COMPLETED 78, PAUSED 2, READY 0, RUNNING 0; minted since Dec 19 12:00 UTC: 0; credit kills 118; reset rows 0; flags moved 0; PROSPECTOR_ORCHESTRATOR_ENABLED true (2026-08-30). Leads 1,693 (TN 1,683), events_1d 0, last event 2026-12-05T11:30:26Z (day 15). Runner last seen 2026-12-20T07:13:31Z. `health_counters` empty. `outreach_emails` is not a table; the email tables are `outreach_email_messages` and `outreach_messages`.
- Smartlead key rejected: Vivid Outreach Reply Check emailed connor@vividlightscapes.com 2026-12-19T19:02:54Z, "Smartlead returned HTTP 401 Unauthorized" for campaigns 4030240 and 3931924. Later runs that day sent no email, so unknown whether they failed quietly or recovered. Brief asks Connor not to paste a new key into the routine prompt and to say "smartlead key ready" in a session instead.
- Lightscout Dec 20 (even day): coverage doc columbia-shelbyville-new-categories-2026-12-20, 1 lead written (coffee shop, Shelbyville, phone only, rating a MapQuest estimate), 0 emails, status partial, no browser, no Smartlead key. Even days since Dec 14: 3, 0, 0, 1.
- Connor: no session since 2026-12-14T00:18Z, no inbound mail in 24 h, newest draft still 2026-11-30T00:14:30Z. 20 briefs, 0 replies.
- Brief sent (Gmail id 1a293796589ef7a9), leads with the correction, then the same ask with the corrected deadline: before 6:00 PM CT, A top up and reset, or B the PROSPECTOR_ORCHESTRATOR_ENABLED UPDATE. Notes that C costs 20 FAILED rows the Dec 7 reset SQL already covers. Dashboard v70 with history/2026-12-20; attention list left for tonight's weekly rewrite (its item 1 still says 01:20 UTC).
- Still broken: credit out day 16 tonight; 1,121 HUMAN_REVIEW; OUTREACH_ENABLED false; Stripe connector; Smartlead key now dead as well as plaintext; PR 22 unmerged; Dec 6 and Dec 13 social batches missed.

## 2026-12-19 (daily partner run 59, 06:36 CT)

Credit out day 15, last brief before the orchestrator wakes at 2026-12-20T01:20Z (Saturday 7:20 PM CT, about 12.5 hours after this run). Prospector runner runs 183 (Dec 18 13:55), 184 (18:56), 185 (22:49), 186 (Dec 19 02:14) and 187 (08:00 to 08:51 UTC) all idle: 0 Claude calls, 0 campaigns, only RUNNER_STARTED and RUNNER_STOPPED. Run 184 had 5 extra log lines: a transient "Repository not found" on checkout that retried after 11 s and succeeded, not a Trenches fault. Failed calls since Dec 5 still 2,941; FAILED campaigns with the credit error 118; reset rows 0; flags moved 0; minted since the Dec 18 brief 0. D1 unchanged for 14 days: 1,693 leads, 1,121 HUMAN_REVIEW, last event 2026-12-05T11:30Z.

Weekly Insights (Dec 18 22:04 UTC, 84 s) read: same picture, 0 across the scoreboard vs 151 leads the week before, Stripe refused a third week, suggestion 1 is the same top-up-or-flag decision with the same Saturday 7:20 PM CT deadline, suggestion 2 is a runner stop-loss on the credit error (PR 22 covers part), suggestion 4 is a batch-approve screen for HUMAN_REVIEW, suggestion 5 is pause Lightscout or give it a tool. Its three decisions for Connor match the dashboard list. Both routines now converge on the same ask with no reply.

Lightscout Dec 19 (odd day): email-backfill-2026-12-19 repeated the full-pool audit, 0 candidates in 1,039, twentieth empty backfill. Inbox 24 h: nothing. No LS-ERROR or reply alerts. Vivid drafts unchanged (newest Nov 30), Sunday batch due Dec 20 evening CT. Connor: no new session since Dec 14 00:18 UTC; 19 briefs, 0 replies. trenches-hq main bb4fb15, 11 PRs, workflow active.

Brief sent: "Trenches partner brief, December 19". One ask unchanged, now with the exact flag UPDATE included as the alternative. Dashboard v69 with history/2026-12-19. No flags, no deploys, no D1 writes.

## 2026-12-18 (daily partner run 58, 06:36 CT)

Credit out day 14. Prospector runner runs 179 (Dec 17 16:37), 180 (21:15), 181 (Dec 18 00:45) and 182 (06:38 to 07:28 UTC) all idle: 287 log lines each, only RUNNER_STARTED and RUNNER_STOPPED, 0 Claude calls, 0 campaigns. Failed calls since Dec 5 still 2,941; FAILED campaigns with the credit error 118; reset rows 0; flags moved 0; campaigns minted since the Dec 17 brief 0. Re-queried prospector_jobs: 140 rows, earliest last_run_at 2026-11-29T01:20:03Z, 20 jobs in that first batch, so 20 become due at 2026-12-20T01:20Z and the orchestrator mints 20 campaigns at that moment. Correction: that is Saturday Dec 19 7:20 PM CT; the Dec 16 and 17 briefs said Friday. D1 unchanged for 13 days: 1,693 leads, 1,121 HUMAN_REVIEW, last event 2026-12-05T11:30Z.

Lightscout Dec 18 (even day, new leads): spring-hill-hendersonville-gallatin-new-categories-2026-12-18, 0 leads written, status partial, "no ratings obtainable for candidates", search only. Even days since Dec 14: 3, 0, 0. Without a Maps or browser tool neither mode produces; pause is back on the table. Inbox 24 h: nothing. No LS-ERROR or reply alerts. Vivid drafts unchanged (newest Nov 30). Connor: no new session since Dec 14 00:18 UTC; 18 briefs, 0 replies. trenches-hq main bb4fb15, 11 PRs, workflow active. Weekly Insights fires today 22:04 UTC, read tomorrow.

Brief sent: "Trenches partner brief, December 18". One ask unchanged: top up with auto-reload and run the Dec 7 reset SQL before Dec 20 01:20 UTC. Dashboard v68 with history/2026-12-18. No flags, no deploys, no D1 writes.

## 2026-12-17 (daily partner run 57, 06:36 CT)

Credit out day 13. Prospector runner runs 175 (Dec 16 12:32), 176 (21:46), 177 (Dec 17 02:28) and 178 (09:54 to 10:45 UTC) all idle: 287 log lines each, only RUNNER_STARTED and RUNNER_STOPPED, 0 Claude calls, 0 campaigns. Failed calls since Dec 5 still 2,941; FAILED campaigns with the credit error 118; reset rows 0; flags moved 0; campaigns minted since the Dec 16 brief 0. Orchestrator mints again 2026-12-20T01:20Z (under 3 days, Friday 7:20 PM CT). D1 unchanged for 12 days: 1,693 leads, 1,121 HUMAN_REVIEW, last event 2026-12-05T11:30Z.

Lightscout Dec 17 (odd day): email-backfill-2026-12-17 audited the whole pool for the first time: 1,039 email-blank leads, 510 with no website, 4 social or booking only, 525 with a real site and every one already checked in an earlier backfill doc, so 0 candidates. Nineteenth empty backfill. The odd-day mode is provably exhausted, not just stalled. Inbox 24 h: nothing. No LS-ERROR or reply alerts. Vivid drafts unchanged (newest Nov 30). Connor: no new session since Dec 14 00:18 UTC; 17 briefs, 0 replies. trenches-hq main bb4fb15, 11 PRs, workflow active.

Brief sent: "Trenches partner brief, December 17". One ask unchanged: top up with auto-reload and run the Dec 7 reset SQL before Dec 20 01:20 UTC. Dashboard v67 with history/2026-12-17. No flags, no deploys, no D1 writes.

## 2026-12-16 (daily partner run 56, 06:36 CT)

Credit out day 12. Prospector runner run 174 (01:16 to 02:06 UTC) idle: 287 log lines, 0 Claude calls, 0 campaigns. Run 175 started 12:32 UTC and was still running at brief time (runner_status last seen 12:36:52 UTC); its log is read tomorrow. Failed calls since Dec 5 still 2,941; FAILED campaigns with the credit error 118; reset rows 0; flags moved 0; campaigns minted since the Dec 15 brief 0. Orchestrator mints again 2026-12-20T01:20Z (under 4 days). D1 unchanged for 11 days: 1,693 leads, 1,121 HUMAN_REVIEW, last event 2026-12-05T11:30Z.

Lightscout Dec 16 (even day, new leads): spring-hill-gallatin-new-categories-2026-12-16, 0 leads written, status partial; search and WebFetch only, candidates were chains, multi-location operators, a 0-review listing or already in the table. Even days have now produced 3 leads (Dec 14) and 0 (Dec 16) since they came back. Inbox 24 h: nothing. No LS-ERROR or reply alerts. Vivid drafts unchanged (newest Nov 30). Connor: no new session since Dec 14 00:18 UTC; 16 briefs, 0 replies. trenches-hq main bb4fb15, 11 PRs, workflow active.

Brief sent: "Trenches partner brief, December 16". One ask unchanged: top up with auto-reload and run the Dec 7 reset SQL before Dec 20 01:20 UTC. Dashboard v66 with history/2026-12-16. No flags, no deploys, no D1 writes.

## 2026-12-15 (daily partner run 55, 06:36 CT)

Credit out day 11. Prospector runner run 173 (05:13 to 06:03 UTC) idle: 287 log lines, 0 Claude calls, 0 campaigns. Failed calls since Dec 5 still 2,941; FAILED campaigns with the credit error still 118; reset rows 0; flags moved 0; campaigns minted since Dec 14 brief 0. Orchestrator mints again 2026-12-20T01:20Z (under 5 days). D1 unchanged for 10 days: 1,693 leads, 1,121 HUMAN_REVIEW, last event 2026-12-05T11:30Z.

Monday routines read: Monday Brief (Dec 14 13:05 UTC, 52 s) sent with seven asks, Stripe refused again, named the three A leads at score 80 (Mendoza Tree Expert, R and R HVAC, Kings Tree Services). Books refresh (13:06, 10 s) stopped because Stripe is missing, eleventh Monday. Marketplace Monitor (13:50, 11 s) stopped with no Chrome, twelfth Monday. Reply Check Dec 15 03:02 UTC, 68 s: 547 completed leads (was 536 on Dec 13), 0 genuine replies, one bounce; the Smartlead sequences are still sending.

Lightscout Dec 15 (odd day): email-backfill-2026-12-15 empty, eighteenth empty backfill, same owner-decision ask. Inbox: Stripe fee-date notice and a Google Meet admin setting due Jan 4, no client mail. Vivid drafts unchanged (newest Nov 30). Connor: nothing on Trenches; 15 briefs, 0 replies. trenches-hq main bb4fb15, 11 PRs, workflow active.

Brief sent: "Trenches partner brief, December 15". One ask unchanged: top up with auto-reload and run the Dec 7 reset SQL before Dec 20 01:20 UTC. Dashboard v65 with history/2026-12-15. No flags, no deploys, no D1 writes.

## 2026-12-14 (daily partner run 54, 06:36 CT)

- Runner: run 172 (07:58 to 08:48 UTC) claimed nothing, idle, 287 lines. Credit out day 10. Failed calls since Dec 5 still 2,941. Workflow active. Orchestrator mints again 2026-12-20T01:20Z.
- D1 unchanged: events_1d 0, last event 2026-12-05T11:30:26Z, leads 1,693 (HUMAN_REVIEW 1,121, QUALIFIED 23, DISQUALIFIED 545, NEW 3, AWAITING_REPLY 1), campaigns FAILED 512 (118 credit kills), COMPLETED 78, PAUSED 2, READY 0, RUNNING 0, minted since Dec 13 brief 0, reset rows 0, flags moved 0.
- Lightscout: Dec 14 08:20 UTC wrote hendersonville-gallatin-new-categories-2026-12-14, mode new leads, 3 leads written, 3 with email, status partial. First output since Oct 31. The weekly review's pause recommendation is withdrawn; the brief now asks to point odd days at new leads.
- Vivid: Dec 13 social batch draft never landed (newest draft 2026-11-30T00:14Z), second miss. No lead emails, inbox empty.
- Connor: personal CLI session touched 2026-12-14T00:18Z; nothing on Trenches. 14 briefs, 0 replies. Push channel not yet approved, not used.
- ROUTINE-PROMPT.md PRACTICE NOTES: loop rule added (weekly review 7, change 3).
- trenches-hq main bb4fb15, 11 PRs. Brief sent "Trenches partner brief, December 14". Dashboard v64, history/2026-12-14.

## 2026-12-14 (weekly self evaluation 7, fired 00:36 UTC)

- Wrote docs/reviews/2026-12-13-weekly.md. Week to Dec 13: 0 events, 0 leads, 1,904 failed Claude calls (runs 159 to 168), 78 campaigns FAILED unsearched (118 since Dec 5), runs 169 to 171 idle, orchestrator out of due jobs until 2026-12-20T01:20Z. Daily runs 47 to 53 all landed. Partner fault: four briefs asked for a stop-loss the system applied itself; the orchestrator code was read on day 6 instead of day 1. Connor: two personal sessions Dec 12, nothing on Trenches, 13 briefs 0 replies. Vivid Dec 13 batch draft missing at 00:36 UTC (second miss). Decisions: top-up before Dec 20, one push notification a day, pause Lightscout. Dashboard v63, email sent.

## 2026-12-13 (daily partner run 53, 06:36 CT)

- Runner: run 170 (02:57 to 03:48 UTC) claimed nothing, idle 50 min, 287 log lines. Credit out day 9. Failed calls since Dec 5 11:30 UTC still 2,941. Workflow 392360867 active.
- D1 unchanged: events_1d 0, last event 2026-12-05T11:30:26Z, leads 1,693 (HUMAN_REVIEW 1,121, QUALIFIED 23, DISQUALIFIED 545, NEW 3, AWAITING_REPLY 1), campaigns FAILED 512 (118 credit kills), COMPLETED 78, PAUSED 2, READY 0, RUNNING 0, newest campaign 2026-12-11T20:58:05Z, reset rows 0, emails_7d 0. Flags unchanged.
- Connor: two personal sessions on 2026-12-12 at 17:04 and 17:07 UTC (address lookups), none on Trenches. First visible activity since 2026-11-29. 13 briefs, 0 replies.
- Vivid: Lightscout wrote email-backfill-2026-12-13 (0 checked, 0 found, seventeenth empty, its note asks for an owner decision). Newest draft still 2026-11-30T00:14Z; PC batch due about 2026-12-14T00:14Z. No lead emails. Inbox: one Squarespace promo.
- trenches-hq main bb4fb15, 11 PRs open. Brief sent "Trenches partner brief, December 13". Ask unchanged: top up before 2026-12-20T01:20Z, then reset SQL. Dashboard v62, history/2026-12-13.
- Weekly self evaluation 7 fires 2026-12-14T00:36Z.

## 2026-12-12 (daily partner run 52, 06:36 CT)

- Credit outage day 8. Run 168 (2026-12-11T20:56Z, 48 failed calls, 2 Smyrna campaigns); run 169 (2026-12-12T11:10Z) claimed nothing and idled 50 minutes. 2,941 failed calls since 2026-12-05T11:30Z. Campaigns FAILED 512 (118 with the credit error), READY 0, RUNNING 0; newest campaign 2026-12-11T20:58Z.
- Root cause of the pause, from trenches-os-api/recovered/prospector-jobs.js and the prospector_jobs table: 140 active WEBSITE jobs, cadence_days 21, all with last_run_at between 2026-11-29T01:20Z and 2026-12-11T20:58Z, so runDueProspectorJobsForOffering returns NO_DUE_JOBS until 2026-12-20T01:20Z. Caps: PROSPECTOR_JOBS_PER_DAY 20, PROSPECTOR_JOBS_MAX_BACKLOG 20. Orchestrator-off and workflow-off asks are moot until then and left the brief; the top-up ask returned with the Dec 20 deadline.
- Weekly Insights (2026-12-11T22:05Z) reached the same findings independently and proposes moving partner asks to a channel Connor reads.
- Workflow still active; PROSPECTOR_ORCHESTRATOR_ENABLED still true; 0 rows updated_by connor. Leads 1,693, HUMAN_REVIEW 1,121, 0 events since 2026-12-05T11:30:26Z. No Connor activity since 2026-11-29 (day 13).
- Vivid: Lightscout even-day run wrote no coverage doc (seventh even day). Newest draft still 2026-11-30. Reply check: no lead emails.
- Dashboard v60 to v61 plus history/2026-12-12. trenches-hq main bb4fb15, 11 PRs open.

## 2026-12-11 (daily partner run 51, 06:36 CT)

- Credit outage day 7. Run 167 (2026-12-11T03:32Z, 392 failed calls, 17 campaigns, Smyrna and Murfreesboro) all returned "Credit balance is too low". 2,893 failed calls since 2026-12-05T11:30Z. Campaigns FAILED 510 (116 with the credit error), RUNNING 1, READY 0; 17 minted since the Dec 10 brief. Prospector runner workflow still active (id 392360867, API state read 12:37Z). PROSPECTOR_ORCHESTRATOR_ENABLED still true; 0 rows updated_by connor. Leads 1,693, HUMAN_REVIEW 1,121, 0 events since 2026-12-05T11:30:26Z.
- No Connor activity visible since 2026-11-29 (day 12). Eleven briefs since Dec 1, zero replies.
- Vivid: Lightscout backfill empty for the 16th run (email-backfill-2026-12-11, about 101 pending upload). Newest Gmail draft still 2026-11-30. Reply check: no lead emails.
- Inbox: Google Workspace admin notice (Google Search privacy setting before 2027-01-12), Google Play notice, Google Ads credit promo. No client mail.
- ONE ASK repeated once (disable the runner workflow); moves to the dashboard tomorrow if untouched. Dashboard v59 to v60 plus history/2026-12-11. trenches-hq main bb4fb15, 11 PRs open.

## 2026-12-10 (daily partner run 50, 06:36 CT)

- Credit outage day 6. Runs 165 (2026-12-09T21:06Z, 372 failed calls, 16 campaigns, Tullahoma and Shelbyville) and 166 (2026-12-10T09:42Z, 120 failed calls, 5 campaigns, Shelbyville and Murfreesboro) all returned "Credit balance is too low". 2,501 failed calls since 2026-12-05T11:30Z. Campaigns FAILED 494 (100 with the credit error), READY 0, RUNNING 0; 20 minted since the Dec 9 brief, all dead within 15 minutes. PROSPECTOR_ORCHESTRATOR_ENABLED still true; 0 rows updated_by connor. Leads 1,693, HUMAN_REVIEW 1,121, 0 events since 2026-12-05T11:30:26Z.
- No Connor activity visible since 2026-11-29 (day 11): no session, reply, commit, flag change or draft.
- Vivid: Lightscout even-day run at 08:17Z wrote no coverage doc, sixth even day in a row (newest doc email-backfill-2026-12-09). Newest Gmail draft still 2026-11-30. Reply check: no lead emails.
- Orchestrator-off ask moved to dashboard decisions after two unanswered briefs. New ONE ASK: disable the Prospector runner workflow in GitHub until the top-up (keeps minted campaigns READY, stops about 150 Actions minutes a day). Verifiable by workflow state via gh api.
- Dashboard v58 to v59 plus history/2026-12-10. trenches-hq main bb4fb15, 11 PRs open.

## 2026-12-09 (daily partner run 49, 06:36 CT)

- Credit outage day 5. Runs 163 (2026-12-08T20:31Z, 48 failed calls, 2 campaigns) and 164 (2026-12-09T05:50Z, 72 failed calls, 3 campaigns, Tullahoma and Manchester) all returned "Credit balance is too low". 2,009 failed calls since 2026-12-05T11:30Z. Campaigns FAILED 474 (80 with the credit error), READY 0, RUNNING 0; 3 minted since the Dec 8 brief, all dead within 10 minutes. PROSPECTOR_ORCHESTRATOR_ENABLED still true (Dec 8 ask not done). 0 rows updated_by connor. Leads 1,693, HUMAN_REVIEW 1,121, 0 events since 2026-12-05T11:30:26Z.
- No Connor activity visible since 2026-11-29: no new session, no email reply, no commit, no flag change, no draft.
- Vivid: Lightscout odd-day backfill empty for the 15th run (email-backfill-2026-12-09). Newest Gmail draft still 2026-11-30, Dec 6 batch confirmed missed. Reply check: no lead emails.
- Brief sent; ONE ASK repeated once (orchestrator off). Per practice rule it moves to the dashboard decisions tomorrow if still untouched. Dashboard v57 to v58 plus history/2026-12-09. trenches-hq main bb4fb15, 11 PRs open.

## 2026-12-08 (daily partner run 48, 06:36 CT)

- Credit outage day 4. Runs 161 (2026-12-07T22:54Z, 72 failed calls, 3 campaigns) and 162 (2026-12-08T08:14Z, 372 failed calls, 16 campaigns) all returned "Credit balance is too low". 1,889 failed calls since 2026-12-05T11:30Z. Campaigns FAILED 469 (75 with the credit error since 2026-12-05T11:30Z), READY 1, RUNNING 1 (Manchester, minted 09:00Z). 0 rows updated_by connor, so the Dec 7 reset was not run. Leads 1,693, HUMAN_REVIEW 1,121, 0 events since 2026-12-05T11:30:26Z. Flags unchanged.
- Monday routines read: Monday Brief ran 52 s (Skinny has two offers on file, P-1004 and Q-1004; Benson Q-1006 opened 15 times, not approved; Vivid Google Cloud free trial ends about 2027-01-09; 2 priority A and 4 priority B leads in HUMAN_REVIEW; Stripe failed for it too). Books refresh stopped in 14 s (Stripe connector sign-in expired). Marketplace Monitor stopped in 17 s (no Chrome in the cloud).
- Vivid: Dec 6 social draft never landed (newest draft 2026-11-30T00:14Z). Lightscout even-day run at 08:17Z wrote no coverage doc, fifth even day in a row. Reply check 03:02Z, 6 min, no lead emails.
- Brief sent with ONE ASK: set PROSPECTOR_ORCHESTRATOR_ENABLED to false until credit returns (verifiable by flag query). Top-up and reset SQL moved to dashboard decisions after two briefs without reply.
- Dashboard v56 to v57 plus history/2026-12-08. trenches-hq main bb4fb15, 11 PRs open. No new sessions since 2026-11-29.

## 2026-12-07 (daily partner run 47, 06:36 CT)

- Credit still out. Runs 159 (Dec 7 00:16 to 01:06 UTC, 336 failed Claude calls, 14 campaigns, Columbia and Lebanon) and 160 (08:34 to 09:24 UTC, 72 failed calls, 3 campaigns, Lebanon): every call "Credit balance is too low". Failed calls since Dec 5 11:30 UTC: 1,445. prospecting_campaigns: FAILED 451 (57 with updated_at after 2026-12-05T11:30Z, all with last_error containing the credit string), COMPLETED 78, PAUSED 2, READY 0, RUNNING 0. Runner last seen 2026-12-07T09:24:43Z. events_1d 0, leads_1d 0, last event 2026-12-05T11:30:26Z. Leads 1,693; HUMAN_REVIEW 1,121, QUALIFIED 23, DISQUALIFIED 545. Flags unchanged since 2026-09-16.
- Reset SQL for Connor written into the brief (SELECT count, then UPDATE status to READY and clear last_error, last_stage, runner_id, claimed_at, started_at, completed_at where status FAILED, updated_at after 2026-12-05T11:30Z and last_error LIKE the credit string). To be run only after the top-up, by Connor, via wrangler d1 execute or the D1 console. Partner cannot write D1.
- Vivid: the Dec 6 social batch draft never landed (newest draft still Nov 30 00:14 UTC). Lightscout email-backfill-2026-12-07: 0 checked, 0 found, fourteenth empty odd run.
- Gmail: nothing in 2 days. No new Connor session. trenches-hq main bb4fb15, 11 PRs unchanged. Monday Brief, books refresh and Marketplace Monitor fire after this run (13:03, 13:05, 13:50 UTC).
- ROUTINE-PROMPT.md PRACTICE NOTES: two rules added as documentation per weekly review 6 change 2 (grep and quote runner error strings; one verifiable ask per brief).
- Output: brief "Trenches partner brief, December 7" sent; dashboard v55 to v56 plus history/2026-12-07.

## 2026-12-06 (weekly self evaluation 6, 18:36 CT)

- Review written to docs/reviews/2026-12-06-weekly.md. Runner best week then credit out Dec 5 11:30 UTC: 313 leads, 56 campaigns minted, then 1,037 failed Claude calls in runs 155 to 158 and at least 41 campaigns burned to FAILED; run 159 in progress at 00:16 UTC with a fresh campaign already FAILED. trenches-hq main bb4fb15, 0 commits, 11 PRs. HUMAN_REVIEW 852 to 1,121, 0 reviewed, 0 QUALIFIED new. Flags unchanged. Partner 7 of 7 runs, one misread (Dec 5 credit error). Marketplace Monitor and books refresh stopped by design again Nov 30 (no Chrome; Stripe sign-in expired). Lightscout 7 runs, nothing produced. Dec 6 Vivid batch draft not landed by 00:40 UTC Dec 7. Three Vivid Workers modified Nov 29 21:54 UTC outside the recorded Deploy run. Dashboard attention list rewritten (first time since Nov 8). Email sent.

## 2026-12-06 (daily partner run 46, 06:36 CT)

- Anthropic API credit exhausted. Run 154 job log: last PROVIDER_SUCCESS 2026-12-05T11:30:12Z, first PROVIDER_FAILED with result "Credit balance is too low" at 2026-12-05T11:30:16Z (68 failures in that run; yesterday's entry called them "not root caused", which was a miss). Runs 155 (Dec 5 19:16 to 20:07 UTC, 392 failures, 17 campaigns), 156 (Dec 6 01:01 to 01:51 UTC, 385 failures, 17 campaigns) and 157 (Dec 6 08:54 to 09:45 UTC, 120 failures, 5 campaigns): every Claude call failed, no other failure reason. Six DISCOVERY_ERROR strikes mark a campaign FAILED, so 37 campaigns were failed without being searched (Spring Hill, Nolensville, Brentwood, Franklin trades). Same failure mode as 2026-10-30 to 2026-11-04.
- D1: prospecting_campaigns COMPLETED 78, FAILED 431 (was 394), PAUSED 2, READY 0 (was 19), RUNNING 0 (was 1, camp_4295c1e7 HVAC Franklin). Newest FAILED created 2026-12-06T08:56:04Z, so the orchestrator keeps minting into a dead runner. Leads 1,693 total (unchanged), leads_1d 117 all from run 154, leads_7d 451. current_state: HUMAN_REVIEW 1,121, DISQUALIFIED 545, QUALIFIED 23, NEW 3, AWAITING_REPLY 1. events_1d 1,147 (STATE_CHANGED 544, PROSPECT_RESEARCH_RECEIVED 162, QUALIFICATION_WORKFLOW_REQUESTED 162, PROSPECT_SCORED 136, LEAD_CREATED 117). EMAIL_SENT 7 d: 0. Flags unchanged since 2026-09-16. Runner last seen 2026-12-06T09:44:44Z.
- Lightscout: Dec 6 even-day run fired 08:17 UTC, no coverage doc by 12:40 UTC (third even run with no record: Dec 2, 4, 6). Newest doc still email-backfill-2026-12-05.
- Routines: Morning brief ran 2026-12-05 14:10 UTC (2 min 28 s). Heartbeat 2026-12-06 01:40 UTC. Vivid reply check 2026-12-06 03:02 UTC, 2 min 50 s. Self Evaluation next 2026-12-07 00:36 UTC. Monday Brief, Marketplace Monitor and books refresh all fire 2026-12-07.
- Gmail: nothing new in 2 days. Vivid drafts Nov 16, 23, 30 unanswered; Dec 6 batch due tonight. No new Connor session since Nov 29.
- trenches-hq: main bb4fb15, 11 PRs open, unchanged.
- Output: brief "Trenches partner brief, December 6" sent to cmckendry.ai@gmail.com; dashboard snapshots/latest v53 to v54 plus history/2026-12-06. Ask: top up credit with auto-reload, reply "credit back" for the campaign reset SQL.
- Not done: reset SQL (needs Connor's go and a D1 write path); Eagleville completion source; Stripe.

## 2026-12-05 (daily partner run 45, 06:36 CT)

- Runner unstuck. Campaign camp_7fadaa70 (Electrical, Eagleville TN) is COMPLETED, updated_at 2026-12-04T19:27:39Z; whether Connor or the runner set it is not visible in the Actions logs. Run 152 (Dec 4 19:06 to 19:57 UTC) still made 68 Claude discovery calls on it (48 rounds, all duplicates) before claiming camp_0aa20b26 and camp_98d1310d. Runs 153 (01:49 to 02:39 UTC) and 154 (10:44 to 11:35 UTC) green. Run 154 worked camp_4295c1e7 (HVAC, Franklin, RUNNING since Nov 30), camp_035fc485 and camp_3a19f1fd: 46 DISCOVERY_INGESTED rounds with varied terms (arborist, tree trimming, Painting, Roofing), 89 ENRICHMENT_SAVED, 17 PROVIDER_FAILED and 34 CLAUDE_ATTEMPT_FAILED (error payload not parsed). Runner last seen 2026-12-05T11:34:33Z.
- D1: events_1d 1,541 (was 67). Leads 1,693 total (+151 in 24 h, 451 in 7 d). current_state: HUMAN_REVIEW 1,121 (was 994), DISQUALIFIED 545, QUALIFIED 23, NEW 3, AWAITING_REPLY 1. prospecting_campaigns: COMPLETED 78 (was 70), FAILED 394, PAUSED 2, READY 19 (newest 2026-12-05T11:24:03Z), RUNNING 1. EMAIL_SENT 7 d: 0. Flags unchanged since 2026-09-16.
- Lightscout email-backfill-2026-12-05: 0 checked, 0 found, thirteenth empty odd-day run (1,038 email-blank, 509 no website, 4 social only, 525 already checked).
- Routines: Morning brief and Heartbeat back in list_triggers, both updated 2026-12-04T23:49:48Z and bound to session_01DFNLAVMGq8NNn9nRkfbrnU (Connor re-created the binding). Weekly Insights ran 2026-12-04 22:04 UTC, 82 s, emailed "Trenches HQ Weekly Insights, week ending December 4, 2026". Vivid reply check 5 min again. Self Evaluation next 2026-12-07 00:36 UTC.
- Gmail: TikTok for Business verification only. Vivid drafts Nov 16, 23, 30 unanswered. No new Connor session since Nov 29.
- trenches-hq: main bb4fb15, 11 PRs open, unchanged.
- Output: brief "Trenches partner brief, December 5" sent to cmckendry.ai@gmail.com; dashboard snapshots/latest v52 to v53 plus history/2026-12-05. Ask: 'pause prospector' or a one-hour review block.
- Not done: run 154 failure reasons; Eagleville completion source (events table); Stripe.

## 2026-12-04 (daily partner run 44, 06:36 CT)

- Runner runs 150 (2026-12-03 18:13 to 19:03 UTC) and 151 (2026-12-04 09:43 to 10:33 UTC) succeeded; cadence back to two a day. Output: 1 LEAD_CREATED and 67 events in 24 h.
- Run 151 job log read (job 144959697509): 175 Claude discovery calls (Sonnet, about 13 s each) for one campaign, camp_7fadaa70 (Electrical, Eagleville TN); 167 DISCOVERY_INGESTED rounds each "received 8, queued 0, duplicates 8"; 6 ENRICHMENT_SAVED; 1 DISCOVERY_ERROR; no READY campaign claimed. This is the saturated-market discovery loop PR 22 says it fixes. prospecting_campaigns unchanged: READY 19 (newest 2026-12-01T20:04Z), RUNNING 1 (since 2026-11-29, likely this campaign), COMPLETED 70, FAILED 394. Runner last seen 2026-12-04T10:33Z. Ask to Connor: finish the campaign by hand or "pause prospector"; PR 22 as the durable fix.
- D1 (live): leads 1 in 24 h, 300 in 7 d, 1,542 total; HUMAN_REVIEW 994 (unchanged), QUALIFIED 23, DISQUALIFIED 521, NEW 3, AWAITING_REPLY 1. 0 outreach emails. Flags unchanged since 2026-09-16.
- Lightscout: no coverage doc for the 2026-12-04 even-day run (second even run with nothing); newest is email-backfill-2026-12-03 (0 checked, 0 found, twelfth empty odd run).
- Routines: Vivid Outreach Reply Check ran 2026-12-04 03:02 UTC in 53 s (earlier runs 4 to 9 min), flagged as suspect. Morning brief and Heartbeat still absent from the enabled list. Weekly Insights fires 2026-12-04 22:04 UTC.
- Gmail: TikTok for Business verification email only; no client or prospect mail. Vivid batch drafts Nov 16, 23, 30 untouched. trenches-hq: 11 PRs open and main unchanged (bb4fb15). No Connor session since 2026-11-29.
- Brief emailed. Dashboard snapshots/latest merged (version 52) plus history/2026-12-04.

## 2026-12-03 (daily partner run 43, 06:36 CT)

- Prospector runner run 149 (2026-12-02 16:10 to 17:00 UTC) succeeded; third day with one run. Output collapsed: 12 LEAD_CREATED and 135 events in 24 h against 107 and 1,095 the day before. prospecting_campaigns unchanged: READY 19 (newest 2026-12-01T20:04Z), RUNNING 1 (since 2026-11-29), COMPLETED 70, FAILED 394, PAUSED 2. Runner last seen 2026-12-02T17:00Z. Cause not investigated (run log not opened).
- D1 (live): leads 12 in 24 h, 299 in 7 d, 1,541 total (+12, consistent); HUMAN_REVIEW 994 (+11), QUALIFIED 23, DISQUALIFIED 520, NEW 3, AWAITING_REPLY 1. 0 outreach emails. Outreach and prospector flags unchanged since 2026-09-16.
- Lightscout: email-backfill-2026-12-03 checked 0, found 0 (twelfth empty odd-day run; 1,037 email-blank leads, 508 no website, 4 social only, 525 already checked). No coverage doc exists for the 2026-12-02 even-day run. Odd-day decision now on the dashboard only.
- list_triggers (enabled) no longer shows the Hearth routines "Morning brief" and "Heartbeat"; both were listed 2026-12-02. Cause unknown, flagged to Connor.
- Gmail: no client or prospect mail. Vivid batch drafts Nov 16, 23, 30 untouched. trenches-hq: 11 PRs open and main unchanged (bb4fb15). No Connor session since 2026-11-29.
- Brief emailed (no new ask; four decisions on the dashboard). Dashboard snapshots/latest merged (version 51) plus history/2026-12-03.

## 2026-12-02 (daily partner run 42, 06:36 CT)

- Prospector runner run 148 (2026-12-01 19:22 to 20:12 UTC) succeeded; one run per day for two days (two or three before). Runner last seen 2026-12-01T20:12Z. prospecting_campaigns READY 19 (newest 2026-12-01T20:04Z), RUNNING 1, COMPLETED 70 (+2), FAILED 394, PAUSED 2.
- D1 (live): 1,095 events in 24 h (480 STATE_CHANGED, 170 PROSPECT_RESEARCH_RECEIVED, 169 QUALIFICATION_WORKFLOW_REQUESTED, 120 PROSPECT_SCORED, 107 LEAD_CREATED, 49 RESEARCH_REFRESHED_NO_STATE_RESET); leads 107 in 24 h, 287 in 7 d, 1,529 total (1,487 yesterday; the gap does not match 107 new, unexplained); HUMAN_REVIEW 983 (+40), QUALIFIED 23, DISQUALIFIED 519, NEW 3, AWAITING_REPLY 1. 0 outreach emails. Outreach and prospector flags unchanged since 2026-09-16. Note: `SELECT * FROM system_flags` was refused by the session permission classifier (the table holds a plaintext secret); read named keys only. Compound SELECTs over about six terms fail on D1; use scalar subqueries.
- Lightscout: fired 2026-12-02 08:18 UTC (even day, NEW LEADS) but no coverage doc dated 2026-12-02 exists; newest is email-backfill-2026-12-01 (0 checked, 0 found, eleventh empty odd-day run). Odd-day decision asked a second time by email; moves to dashboard only from tomorrow.
- Gmail: no client or prospect mail; Google Workspace payment received 2026-12-01. Books refresh ran 2026-11-30 for 19 s (Stripe not signed in). Vivid batch drafts Nov 16, 23, 30 untouched. trenches-hq: 11 PRs open and main unchanged (bb4fb15). No Connor session since 2026-11-29.
- Brief emailed. Dashboard snapshots/latest merged (version 50) plus history/2026-12-02.

## 2026-12-01 (daily partner run 41, 06:36 CT)

- Prospector runner run 147 (2026-12-01 02:10 to 03:01 UTC) succeeded; only one run in the last 24 h (two or three on prior days). Runner last seen 03:00 UTC.
- D1 (live): 1,075 events in 24 h; 107 leads in 24 h, 245 in 7 days, 1,487 total; HUMAN_REVIEW 943 (882 yesterday, 739 a week ago); QUALIFIED 23 (all A or B with phone); DISQUALIFIED 517. prospecting_campaigns READY 19, RUNNING 1, COMPLETED 68, FAILED 394. 0 outreach emails. Flags unchanged since 2026-09-16.
- Lightscout read for the first time (artifact 75a5db01, collection coverage): email-backfill-2026-12-01 checked 0 leads, found 0 emails; odd-day backfill pool exhausted for eleven runs (since 2026-11-11); 1,037 email-blank leads of which 492 have no website, 22 social or booking only, 523 already checked. Its docs ask for an owner decision to switch odd days to NEW LEADS or supply a Maps or browser tool. Note for future runs: query coverage with orderBy date desc and limit 2; an unsorted query returned 75 documents.
- Monday Brief sent 2026-11-30 13:03 UTC (content not read). No client or prospect mail. Vivid batch drafts Nov 16, 23 and 30 unanswered. trenches-hq: 11 PRs open, unchanged. Stripe key still not entered; Stripe and the Vivid drafts moved to dashboard decisions only.
- Brief emailed. Dashboard snapshots/latest merged plus history/2026-12-01.

## 2026-11-30 (daily partner run 40, 06:36 CT)

- Prospector runner runs 145 (2026-11-30 01:27 to 02:17 UTC) and 146 (11:39 to 12:29 UTC) succeeded; five working runs since 2026-11-28. Runner last seen 12:29 UTC.
- D1 (live): 1,791 events in 24 h; 180 leads in the last 7 days (138 at the 2026-11-29 review, so 42 new overnight); HUMAN_REVIEW 882 (852 last night, 739 a week ago); QUALIFIED 23, of which 23 priority A or B with a phone; DISQUALIFIED 513. prospecting_campaigns READY 19, RUNNING 1, COMPLETED 64, FAILED 394. 0 outreach emails (OUTREACH_ENABLED false). Flags unchanged since 2026-09-16. New leads overnight in Smyrna, La Vergne, Nashville and Antioch across plumbing, landscaping, pest control, remodeling, HVAC, tree service and fencing.
- business-partner/ROUTINE-PROMPT.md: PRACTICE NOTES block added after the first rule, documenting the run shape, dashboard merge limits, the CHANGELOG-only commit rule, gh api, Lightscout read, daily list_sessions, approval forms closed in turn, lost-day first line, repeated asks moving to the dashboard, standing facts. Change 2 of the 2026-11-29 review. No permission widened.
- Vivid: third social batch draft landed 2026-11-30 00:14 UTC (week of Nov 30); Nov 16 and Nov 23 drafts still unanswered. Lightscout fired 08:17 UTC; result not read today (rule now in the file, read starts tomorrow).
- No inbound client or prospect mail. trenches-hq: 11 PRs open (31, 32 new; nine unchanged since 2026-11-12). Monday Brief and Marketplace Monitor fire later this morning.
- Brief emailed. Dashboard snapshots/latest merged plus history/2026-11-30.

## 2026-11-29 (weekly self evaluation 5, 18:36 CT)

- docs/reviews/2026-11-29-weekly.md written. Verdict: Connor fixed Actions billing and API credit on 2026-11-28 afternoon, merged PR 30 (Vivid Light Show) and PR 33 (Skinny proposal P-1004), deployed twice through Actions; runner runs 142 to 144 produced 138 leads and 1,353 events on 2026-11-29; HUMAN_REVIEW 739 to 852 with OUTREACH_ENABLED false. Partner 5 of 7 runs (Nov 23 lost to its own open credential form, Nov 27 to a late trigger). Zero replies to seven briefs. Last week's change 1 (document ROUTINE-PROMPT.md) not done. Three changes: Connor decides HUMAN_REVIEW; partner commits five prompt changes on 2026-11-30; Connor's Stripe, Vivid batch and Smartlead key items. Dashboard merged, email sent.

## 2026-11-29 (daily partner run 39, 06:36 CT)

- Runner back. Connor merged trenches-hq PR 30 (Vivid Light Show page) at 2026-11-28 20:06 UTC (main now 336e3cd). Prospector runner run 141 (20:07 UTC) still failed instantly; Deploy app run 6 (20:10 UTC) got a runner and failed in 27 s; Deploy app run 7 (20:18 UTC) succeeded and deployed vivid-lightscapes via Actions with rollback target recorded. Actions billing therefore restored between 20:07 and 20:10 UTC. Log site changes workflow failed in 3 s on the merge push.
- Prospector runner runs 142 (2026-11-29 01:18 to 02:08 UTC) and 143 (10:27 to 11:17 UTC) succeeded, 50 minutes each, with Claude calls, so API credit is restored. First working runs since run 61 (2026-11-04). The instant-failure streak ended at 53 (runs 89 to 141).
- D1 (live): 902 events in 24 h (424 STATE_CHANGED, 128 PROSPECT_RESEARCH_RECEIVED, 128 QUALIFICATION_WORKFLOW_REQUESTED, 106 PROSPECT_SCORED, 94 LEAD_CREATED, 22 RESEARCH_REFRESHED_NO_STATE_RESET), first at 01:20 UTC. 94 leads created (Smyrna, La Vergne, Antioch, Nashville; plumbing, HVAC, tree service, roofing, electrical). prospecting_campaigns: 15 READY created 01:20 UTC, COMPLETED 56 to 60, 1 RUNNING, FAILED 394. HUMAN_REVIEW 739 to 819, QUALIFIED 23. runner last seen 11:17 UTC. 0 outreach emails (OUTREACH_ENABLED false since 2026-08-20). Flags unchanged since 2026-09-16.
- Still open: Stripe key (day 7), Vivid batch drafts Nov 16 and Nov 23 untouched, Smartlead key, nine PRs unchanged since 2026-11-12, Deploy run 6 and Log site changes failures not diagnosed. Lightscout fired 2026-11-29 08:17 UTC, result not read.
- Brief emailed with the ask moved to the review queue (819 HUMAN_REVIEW). No flag changes, no prompt edits. Dashboard snapshots/latest merged plus history/2026-11-29. Weekly self evaluation fires 2026-11-30 00:36 UTC.

## 2026-11-28 (daily partner run 38, 06:36 CT; covers the lost 2026-11-27 run 37)

- Run 37 (2026-11-27 12:36 UTC) was lost: the trigger reached this session on 2026-11-28 at 12:37 UTC, a day late, alongside run 38. The session was idle; cause of the delayed delivery unknown. No brief, commit or dashboard write on 2026-11-27.
- D1 (live): unchanged. 0 events in 48 h, last event 2026-10-29; 0 leads and 0 outreach emails in 7 days; 0 READY campaigns; runner last seen 2026-11-11; flags unchanged since 2026-09-16; last quote update 2026-10-13; 739 HUMAN_REVIEW, 23 QUALIFIED.
- Prospector runner runs 135 (2026-11-26 19:03 UTC) through 140 (2026-11-28 11:50 UTC) failed in 4 seconds with no runner. Fifty-two instant failures since 2026-11-12.
- Weekly Insights fired 2026-11-27 22:05 UTC, ran 74 seconds (54 s last week), sent. Content not read. Hearth Morning brief failed 2026-11-27 14:12 UTC with ACCESS_DENIED (first failure seen on that routine).
- Stripe: no key entered, no reply. Vivid batch drafts (Nov 16, Nov 23) untouched; Saturday post presumed missed. Lightscout fired 2026-11-27 and 2026-11-28 08:17 UTC, results not read.
- No client or prospect mail. trenches-hq: nine PRs open, unchanged since 2026-11-12. Brief emailed. Dashboard snapshots/latest merged plus history/2026-11-27 (lost) and history/2026-11-28.

## 2026-11-26 (daily partner run 36, 06:36 CT, Thanksgiving)

- D1 (live): unchanged. 0 events in 24 h, last event 2026-10-29; 0 leads and 0 outreach emails in 7 days; 0 READY campaigns; runner last seen 2026-11-11; flags unchanged since 2026-09-16; last quote update 2026-10-13; 739 HUMAN_REVIEW, 23 QUALIFIED.
- Prospector runner runs 132 (2026-11-25 14:35 UTC), 133 (23:39 UTC) and 134 (2026-11-26 08:23 UTC) failed in 4 seconds with no runner. Forty-six instant failures since 2026-11-12.
- Stripe: no key entered, no reply to the ask. Vivid batch drafts (Nov 16, Nov 23) untouched; Thursday post presumed missed. Lightscout fired 2026-11-26 08:17 UTC, result not read.
- Inbound: one vendor cold pitch (systatopro.com), Squarespace promo, Google Workspace pricing notice. No client or prospect mail.
- trenches-hq: nine PRs open, unchanged since 2026-11-12. Brief emailed. Dashboard snapshots/latest merged plus history/2026-11-26.

## 2026-11-25 (daily partner run 35, 06:36 CT)

- D1 (live): 0 events in 24 h, last event 2026-10-29; 0 leads and 0 outreach emails in 7 days; 0 READY campaigns; runner last seen 2026-11-11; flags unchanged since 2026-09-16; last quote update 2026-10-13; 739 HUMAN_REVIEW, 23 QUALIFIED.
- Prospector runner runs 130 (2026-11-24 21:13 UTC) and 131 (2026-11-25 04:16 UTC) failed in 4 seconds with no runner. Forty-three instant failures since 2026-11-12.
- Stripe: still no restricted key entered. Stripe notified Connor of an unrecognized device sign in on 2026-11-24. Form not reopened; waiting on "key ready".
- Vivid social batch week of Nov 23 untouched; Tuesday post presumed missed. Nov 16 draft still present. Lightscout fired 2026-11-25 08:18 UTC, result not read.
- No client or prospect mail. trenches-hq: nine PRs open, unchanged since 2026-11-12. Brief emailed. Dashboard snapshots/latest merged plus history/2026-11-25.

## 2026-11-24 (daily partner run 34, 06:36 CT; covers the lost 2026-11-23 run 33)

- Run 33 (2026-11-23 12:36 UTC) was lost: the session was blocked on an unanswered Stripe credential form from the evening of 2026-11-22, so the trigger queued and was delivered with today's at 12:36 UTC. No brief, commit or dashboard write on 2026-11-23. Stated in the first line of today's brief.
- Stripe: the restricted key form (request_credential for api.stripe.com) opened twice on 2026-11-22 evening and was closed both times by worker restarts before a key was entered. Stripe still unreachable from this session. Connor was in the Stripe dashboard (notifications@stripe.com "Your backup email has been updated", 2026-11-23).
- D1 (live): 0 events since 2026-10-29, 0 leads in 7 days, 0 outreach emails in 7 days, 0 READY campaigns, runner last seen 2026-11-11 22:51 UTC, flags unchanged since 2026-09-16, 3 quotes SENT with last view 2026-10-09, 739 HUMAN_REVIEW, 23 QUALIFIED.
- Prospector runner runs 126 (2026-11-23 02:47 UTC), 127 (12:49 UTC), 128 (2026-11-24 00:54 UTC) and 129 (10:57 UTC) failed in 4 seconds with no runner. Forty-one instant failures since 2026-11-12.
- Monday Brief fired 2026-11-23 13:08 UTC and sent; content not read. Lightscout fired 2026-11-23 and 2026-11-24 08:17 UTC; results not read.
- Vivid social batch for the week of Nov 23 (draft r6519621162672821053) untouched; Tuesday post unanswered on its day. Nov 16 draft still present.
- trenches-hq: nine PRs open, unchanged since 2026-11-12. Brief emailed. Dashboard snapshots/latest merged plus history/2026-11-23 (lost) and history/2026-11-24.

## 2026-11-22 (evening, Cloudflare connector restored)

- Connor reauthorized the Cloudflare connector; first D1 read since 2026-10-23. All queries SELECT only.
- events: 0 rows in the last 7 days. Last 30 days: 1,897 STATE_CHANGED, 570 PROSPECT_RESEARCH_RECEIVED, 567 QUALIFICATION_WORKFLOW_REQUESTED, 474 PROSPECT_SCORED, 422 LEAD_CREATED, 92 RESEARCH_REFRESHED_NO_STATE_RESET, all from the Oct 23 to 29 runner window. Last OPS_PARTNER_ACTION 2026-10-23.
- leads: 1,242 total, 0 in 7 days, 422 in 30 days, last 2026-10-29 15:09 UTC. States: HUMAN_REVIEW 739, DISQUALIFIED 476, QUALIFIED 23, NEW 3, AWAITING_REPLY 1. prospect_candidates 2,391.
- prospecting_campaigns: FAILED 394 (last 2026-11-04 09:32 UTC), COMPLETED 56 (last 2026-10-27), PAUSED 2, READY 0. prospector_jobs: 140 active, last_run 2026-11-04 01:26 UTC.
- runner_status: github-actions-runner-01 last seen 2026-11-11 22:51 UTC; connor-windows-runner-01 2026-10-03; orgo-trenches-runner-01 2026-09-28.
- system_flags: nothing moved since 2026-09-16. OUTREACH_EMAIL_LIVE_MODE true (since Aug 30), OUTREACH_LIVE_MODE false, OUTREACH_AUTONOMOUS_ORCHESTRATOR_ENABLED false, OUTREACH_ENABLED false, PROSPECTOR_ORCHESTRATOR_ENABLED true, SMARTLEAD_WEBHOOK_SECRET still a plaintext flag.
- quotes: Q-1004 Get Lit SENT ($1,499 plus $400/mo, expired 2026-11-10, 0 views); Q-1005 Benson SENT ($350 plus $500/mo, expired 2026-11-10, 0 views); Q-1006 Benson SENT ($650 plus $250/mo, no expiry, 0 views); Q-1003 Benson Lawns DRAFT (expired 2026-11-08). No quote viewed since creation.
- outreach_email_messages: 0 rows in 30 days. suppressions: 0 rows. subscriptions: 0 rows. change_requests open: 1.
- d1_migrations: last applied 0021_renewal_reminders.sql (2026-10-21), 0020_portal_change_log.sql, 0019_google_drive_connection.sql, all from apps/trenches-site. trenches-os 0020_smartlead_optout_sync.sql (PR 29) not applied; its name does not collide in the shared table but the two apps now number migrations independently against one database.
- Workers: trenches-os-api modified 2026-10-22 02:23 UTC, trenches-site 2026-10-22 01:43, fenloservices-site 2026-10-22 02:31, vivid-lightscapes and vivid-leads-worker 2026-10-28. No deploy since the Oct 22 Actions deploys, so no prod drift against the Oct 22 bundle.

## 2026-11-22 (weekly self evaluation 4, 18:36 CT)

- docs/reviews/2026-11-22-weekly.md written. Verdict: partner 7 of 7 runs landed; Connor active on 2026-11-18 (two desktop sessions) but no ask moved; runner 22 more instant failures (37 in a row), D1 unread 30 days, Vivid 0 of 3 posts. New social batch draft landed 2026-11-23 00:13 UTC. Three changes: partner commits ROUTINE-PROMPT.md as documentation of current practice, Connor answers the Nov 18 session with "runner PR" plus Actions billing and API credit, Connor gives one word on brief cadence. Dashboard merged, email sent. No prompt file edited tonight.

## 2026-11-22 (daily partner run 32, 06:36 CT)

- Prospector runner runs 121 (2026-11-21 17:58 UTC), 122 (23:20 UTC) and 123 (2026-11-22 06:52 UTC) failed in 3 seconds with no runner assigned. Thirty-five instant failures since 2026-11-12; no Claude call since run 61 (2026-11-04).
- Vivid social batch for the week of Nov 16 closed at 0 of 3 posts confirmed; draft untouched since 2026-11-15. Next PC batch expected tonight about 00:14 UTC Nov 23 if the Sunday task fires.
- Lightscout fired 2026-11-22 08:17 UTC (even day, new leads). Result not read.
- No inbound mail for five days except the Nov 20 Insights report. Three cadence asks (Nov 19, 20, 21) unanswered.
- D1 unread day 30. trenches-hq: nine PRs open, unchanged since 2026-11-12; PR 29 merged, not deployed, migration 0020 not applied.
- Brief emailed; it previews tonight's weekly review (partner 7 of 7 runs landed, zero standing asks moved) and the proposal to cut the daily brief to one line if next week is silent, pending Connor's word. No prompt file edits, no schedule changes. Dashboard snapshots/latest merged (summary, advice) plus history/2026-11-22. Weekly self evaluation fires 2026-11-23 00:36 UTC.

## 2026-11-21 (daily partner run 31, 06:36 CT)

- Prospector runner runs 117 (2026-11-20 12:56 UTC), 118 (21:07 UTC), 119 (2026-11-21 02:18 UTC) and 120 (11:07 UTC) failed in 4 seconds with no runner assigned. Thirty-two instant failures since 2026-11-12; no Claude call since run 61 (2026-11-04).
- Weekly Insights fired 2026-11-20 22:05 UTC and finished in 54 seconds (no D1, no Stripe; fourth blind week). Report delivered to Connor's inbox.
- Vivid social batch draft untouched since 2026-11-15; Tuesday and Thursday posts missed, Saturday post unanswered on its day. No reply to the Nov 19 and Nov 20 cadence asks.
- Lightscout fired 2026-11-21 08:17 UTC (odd day, email backfill). Result not read.
- D1 unread day 29. trenches-hq: nine PRs open, unchanged since 2026-11-12; PR 29 merged, not deployed, migration 0020 not applied.
- Brief emailed. No prompt file edits, no schedule changes. Dashboard snapshots/latest merged (summary, advice) plus history/2026-11-21. Weekly self evaluation fires 2026-11-23 00:36 UTC.

## 2026-11-20 (daily partner run 30, 06:36 CT)

- Prospector runner runs 114 (2026-11-19 13:13 UTC), 115 (21:38 UTC) and 116 (2026-11-20 03:19 UTC) failed in 4 seconds with no runner assigned. Twenty-eight instant failures since 2026-11-12; no Claude call since run 61 (2026-11-04).
- Zero inbound mail for a third day. Vivid social batch draft untouched since 2026-11-15; Tuesday and Thursday posts missed, Saturday post still needs an answer. No reply to the Nov 19 one-word cadence ask.
- Lightscout fired 2026-11-20 08:19 UTC (even day, new leads). Result not read.
- D1 unread day 28. trenches-hq: nine PRs open, unchanged since 2026-11-12; PR 29 merged, not deployed, migration 0020 not applied.
- Weekly Insights fires today 22:04 UTC without D1 or Stripe (fourth blind week). Weekly self evaluation fires 2026-11-23 00:36 UTC.
- Brief emailed. No prompt file edits, no schedule changes. Dashboard snapshots/latest merged (summary, advice) plus history/2026-11-20.

## 2026-11-19 (daily partner run 29, 06:36 CT)

- Prospector runner runs 111 (2026-11-18 14:01 UTC), 112 (21:58 UTC) and 113 (2026-11-19 03:30 UTC) failed in 4 seconds with no runner assigned. Twenty-five instant failures since 2026-11-12; no Claude call since run 61 (2026-11-04).
- Zero inbound mail in two days (no client, prospect or routine alert). Vivid social batch draft untouched since 2026-11-15; Tuesday post missed, Thursday post unanswered on its day.
- Lightscout fired 2026-11-19 08:17 UTC (odd day, email backfill). Result not read.
- D1 unread day 27. trenches-hq: nine PRs open, unchanged since 2026-11-12; PR 29 merged, not deployed, migration 0020 not applied.
- Brief emailed. Fourth identical ask in a row; the brief now asks Connor for one word (away, busy, go) to set the cadence. No prompt file edits, no schedule changes. Dashboard snapshots/latest merged (summary, advice) plus history/2026-11-19.

## 2026-11-18 (daily partner run 28, 06:36 CT)

- Prospector runner runs 108 (2026-11-17 14:27 UTC), 109 (22:53 UTC) and 110 (2026-11-18 04:24 UTC) failed in 4 seconds with no runner assigned. Twenty-two instant failures since 2026-11-12; no Claude call since run 61 (2026-11-04).
- Vivid social batch draft (week of Nov 16) still untouched since 2026-11-15; no "posted" reply, so the Tuesday Nov 17 post is presumed missed. Thursday post needs the crop answer.
- Lightscout fired 2026-11-18 08:18 UTC (even day, new leads). Result not read.
- No client or prospect mail in two days. Get Lit draft 27 days old, Overhead Door draft 35 days old.
- D1 unread day 26. trenches-hq: nine PRs open, unchanged since 2026-11-12; PR 29 merged, not deployed, migration 0020 not applied.
- Brief emailed with a recommendation to pause the runner schedule if billing is not fixed. Dashboard snapshots/latest merged (summary, advice) plus history/2026-11-18. No prompt file edits, no schedule changes.

## 2026-11-17 (daily partner run 27, 06:36 CT)

- Prospector runner runs 106 (2026-11-16 22:06 UTC) and 107 (2026-11-17 04:30 UTC) failed in 3 seconds with no runner assigned. Nineteen instant failures since 2026-11-12 and no Claude call since run 61 (2026-11-04). Still read as the Actions spending limit; nothing changed in the workflow.
- Monday routines on 2026-11-16: Monday Brief sent 13:07 UTC from repo logs only (D1 and Stripe blind, cites the Fenlo Buford bid from Sept 23). Marketplace Monitor fired 13:51 UTC and finished in 14 seconds (no Chrome). Vivid Reply Check ran 2026-11-17 03:03 UTC for 4.5 minutes, no hot lead or error mail seen.
- Lightscout fired 2026-11-17 08:17 UTC (odd day, email backfill). Result not read; task record carries no session id.
- Vivid social batch draft (week of Nov 16, Gmail draft r3286281129733430944) still unanswered; the Tuesday Nov 17 post stays yellow.
- D1 unread day 25. No client or prospect mail in two days. trenches-hq: nine PRs open, unchanged; PR 29 merged, not deployed, migration 0020 not applied.
- Brief emailed. Dashboard snapshots/latest merged (summary, advice) plus history/2026-11-17. No prompt file edits.

## 2026-11-16 (daily partner run 26, 06:36 CT)

- Brief emailed ("Trenches partner brief, November 16"). vivid-weekly-social-batch
  ran Nov 15 18:14 CT after three missed Sundays and left the Gmail draft
  "Vivid social batch: week of Nov 16" (three yellow posts, three questions
  for Connor). Runner runs 104 and 105 failed instantly (fifteen straight).
  D1 unread day 24. No client mail. Nine PRs open. Dashboard merged in the
  same round as this commit.

## 2026-11-15 (weekly self evaluation 3, 18:36 CT)

- Wrote docs/reviews/2026-11-15-weekly.md covering partner runs 12 to 25
  (the Nov 8 review was lost). Verdict: five lost runs and three lost
  dashboard writes in two weeks, all to worker restarts and unanswered
  approvals; runner dead 16 days on credit and blocked since Nov 11 by
  Actions jobs that never start; Connor merged PR 29 but the credit and
  connector asks are still open. Three changes: partner prompt ordering,
  cut the runner schedule, Connor's two clicks. Emailed and dashboard merged.

## 2026-11-15 (daily partner run 25, 06:36 CT)

- Brief emailed ("Trenches partner brief, November 15"). Runner runs 98 to
  101 failed in 4 seconds with no runner (eleven straight since Nov 11).
  D1 unread day 23. No client mail. Nine PRs open, untouched since Nov 12.
  Weekly self evaluation fires tonight 18:36 CT; the last two Sunday runs
  were lost. Dashboard merge attempted after this commit.

## 2026-11-14 (daily partner run 24, 06:36 CT)

- Brief emailed. Runner runs 94 to 97 failed instantly. Weekly Insights ran
  Nov 13 22:07 UTC without D1 or Stripe (fourth week). No client mail.
  Dashboard merge held for an unanswered approval and lost; CHANGELOG
  entry written Nov 15.

## 2026-11-13 (daily partner run 23, 06:36 CT)

- Brief emailed. Runner runs 91 to 93 failed instantly. Morning brief and
  Heartbeat came off the owner-idle pause at 04:44 UTC; new iPhone sign-in
  02:55 UTC. No client mail. Dashboard merge held for an unanswered
  approval and lost; CHANGELOG entry written Nov 15.

## 2026-11-13 (partner, PR 29 merged on Connor's request)

- trenches-hq PR 29 (claude/outreach-gates): renamed the migration
  0019_smartlead_optout_sync.sql to 0020 and updated every reference
  (gate comment, status error text, preflight check, app CLAUDE.md);
  typecheck and 31 gate checks pass; pushed as 89f79c4; merged to main as
  95056b2 with a merge commit. PR 27 closed unmerged the same day as superseded by 29.
- NOT deployed. Migration 0020 is NOT applied to remote trenches-production.
  Deploying trenches-os before applying it blocks every enrollment on
  purpose. Flags untouched. GitHub Actions still cannot start jobs, so the
  deploy workflow is blocked until the Actions billing question is settled.

## 2026-11-13 (partner, PR 27 vs PR 29 review, on Connor's request)

- Fetched both trenches-hq branches, read the diffs, ran typecheck and
  tests for each in a worktree: PR 27 124 of 124 pass, PR 29 31 of 31 pass.
- Recommendation sent in chat: merge PR 29 (claude/outreach-gates), close
  PR 27. Reasons: PR 29 pushes every existing suppression row to Smartlead
  (PR 27 only syncs opt-outs that happen after deploy), fails closed when
  the sync is behind, refuses unverified emails, and replaces a campaign
  whose copy is stale instead of documenting a manual step. Two fixes before
  merge: rename its migration (PR 24 also uses 0019) and verify the
  add-domain-block-list call against a test address. Nothing merged here.

## 2026-11-12 (daily partner run 22, 06:36 CT)

- Brief emailed first ("Trenches partner brief, November 12"), then the
  dashboard tiles, advice and actions merged (version 30) and
  history/2026-11-12 written. Attention list on the page still the Nov 5 one.
- trenches-hq: seven PRs opened Nov 11 21:53 to 22:07 CT by four sessions:
  23 (portal invites split from estimate links, tokens off the URL, hashed
  sessions), 24 (Stripe webhooks retry safe), 25 (portal links need a
  verified email, confirmation and reset), 26 (tighten Claude permissions,
  deploy gate, site-edit runner), 27 and 29 (two competing enrollment gate
  and Smartlead opt-out sync PRs), 28 (decision cap rule). Nothing deployed.
- GitHub Actions: Prospector runner runs 89 and 90 and both Test apps jobs
  on PRs 23 and 24 failed in under 4 seconds with no runner and no log
  (404). [Likely] the month's Actions minutes are exhausted. Runner runs
  87 and 88 (Nov 11) were normal idle 50-minute windows. Credit out 13 days.
- D1 unread day 20. No client mail. Lightscout Nov 9 to 12 not read.

## 2026-11-11 (daily partner run 21, 06:36 CT)

- Brief emailed first ("Trenches partner brief, November 11"), then the
  dashboard tiles, advice and actions merged (version 29) and
  history/2026-11-11 written. The attention list on the page is still the
  Nov 5 list: its Nov 10 rewrite was held for an approval and lost.
- Found the Claude app routines "Morning brief" and "Heartbeat" auto-paused
  on Nov 10 with reason owner_idle. Nothing from Connor since Oct 29.
- Runner runs 84 to 86 (Nov 10 17:52 UTC to Nov 11 07:17 UTC) idle 50-minute
  windows; no Claude call since Nov 4; credit out 12 days. D1 unread day 19.
  Q-1004 and Q-1005 expired Nov 10 (per Weekly Insights). No client mail.
  PR #22 unchanged 13 days. Lightscout Nov 9 to 11 results not read.
  New decision 5: is Connor away; if so drop to two briefs a week.

## 2026-11-10 (daily partner run 20, 06:36 CT)

- LOST RUNS: Nov 8 (run 18), Nov 8 weekly self evaluation, and Nov 9
  (run 19) all died in session worker restarts before their output; the
  Nov 9 dashboard write was also held for an approval nobody answered. No
  brief went out Nov 6 through Nov 9 and no weekly review was written.
  The Nov 8 snapshot (ops-dashboard/snapshot-2026-11-08.json) is committed
  here; it is the last state the partner gathered.
- Nov 10: brief emailed FIRST ("Trenches partner brief, November 10"),
  then this commit, then the dashboard write. Runner runs 77 to 83 (Nov 8
  15:14 UTC to Nov 10 10:44 UTC) all 50-minute idle windows; no Claude call
  since Nov 4; credit out 11 days. D1 unread day 18. Monday Brief (Nov 9)
  and Weekly Insights (Nov 6) went out without D1 or Stripe. Q-1004 and
  Q-1005 expire today; Get Lit draft 19 days old. Lightscout about 76
  pending as of Nov 8; Nov 9 and 10 runs not read. No client mail.
  PR #22 unchanged 12 days. New decision 4: a 07:36 CT retry trigger.

## 2026-11-08 (daily partner run 18, 06:36 CT)

LOST RUN (see 2026-11-10). Runner runs 69 to 76 claimed nothing. D1 unread
day 16. Lightscout Nov 7 backfill 5 emails, Nov 8 Franklin pass 0 leads,
about 76 pending. Q-1003 expired. Snapshot built and committed on Nov 10.

## 2026-11-07 (daily partner run 17, 06:36 CT)

- Recovered run 16 (see the Nov 6 entry): wrote history/2026-11-06 to the
  dashboard from the saved snapshot and committed both snapshots.
- Runner runs 65 to 72 claimed nothing (352 to 357 byte logs). No Claude
  call since run 61 on Nov 4; credit untested three days, out eight.
- D1 unread for the fifteenth day. Lightscout Nov 7 backfill: 52 checked,
  5 emails, about 76 pending upload, no key. Weekly Insights ran Nov 6
  22:05 UTC without D1 or Stripe (third week), emailed with a push; it
  repeats the credit and connector asks. No client mail. PR #22 unchanged
  9 days. Weekly review decisions unanswered 6 days; third review fires
  Nov 8 18:36 CT. No cloud batch. Dashboard written before the brief.
  Brief emailed.

## 2026-11-06 (daily partner run 16, 06:36 CT)

LOST RUN. The session worker restarted after the gather step, before the
dashboard write, the brief and the commit. The snapshot below was built and
saved in the container; the Nov 7 run wrote it to the dashboard history and
committed it. No brief went out on Nov 6.

- Runner runs 65 to 68 claimed nothing (353 to 354 byte logs). No Claude
  call since run 61 on Nov 4, so the credit is untested; still out as far
  as anyone knows. Five markets burned.
- D1 unread for the fourteenth day. Lightscout Nov 6 new-leads pass added
  one Franklin lead (Triple Crown Bakery); about 71 pending upload, no key.
  No client mail. PR #22 unchanged 8 days. Weekly review decisions
  unanswered 5 days. Weekly Insights fires today 16:00 CT without D1 or
  Stripe. No cloud batch (blocked by D1). Dashboard written before the
  brief. Brief emailed.

## 2026-11-05 (daily partner run 15, 06:36 CT)

- Runner runs 62 to 64 claimed nothing; the last Claude call (run 61,
  Nov 4) failed on credit. Credit out since Oct 30, five markets burned.
- D1 unread for the thirteenth day. Lightscout Nov 5 backfill: 53 checked,
  8 emails, about 70 pending upload, no key. No client mail. PR #22
  unchanged 7 days. Weekly review decisions unanswered 4 days. No cloud
  batch (blocked by D1). Dashboard written before the brief. Brief emailed.

## 2026-11-04 (daily partner run 14, 06:36 CT)

- Runner run 61 (09:17 to 10:07 UTC) claimed Painting Smyrna and failed it
  six times on "Credit balance is too low": the credit has been out since
  Oct 30 and five markets are now burned. Runs 58 to 60 claimed nothing.
- D1 unread for the twelfth day. Lightscout Nov 4: 0 leads, fourth night
  without browser tools, about 62 pending upload, no key. No client mail.
  PR #22 unchanged 6 days. Weekly review decisions unanswered 3 days. No
  cloud batch (blocked by D1). Dashboard written before the brief. Brief
  emailed.

## 2026-11-03 (daily partner run 13, 06:36 CT)

- Runner runs 53 to 57 claimed no campaign (355-byte logs), so the credit
  state is still unknown since run 50. Monday routines: the Monday Brief
  emailed without Stripe or D1, the Books refresh stopped (Stripe not
  signed in, fourth week), the Marketplace Monitor stopped (no Chrome)
  and pushed a warning about unread Marketplace messages.
- D1 unread for the eleventh day. Lightscout Nov 3: 40 checked, 2 emails,
  about 62 pending upload, no key. Social batch still no draft. No client
  mail in 2 days. PR #22 unchanged 5 days.
- Weekly review decision 3 unanswered by the Nov 3 deadline, so the
  partner is back on the committed ROUTINE-PROMPT.md; its cloud batch
  step stays blocked by D1. Dashboard written before the brief. Brief
  emailed.

## 2026-11-02 (daily partner run 12, 06:36 CT)

- Runner runs 53 and 54 claimed no campaign (355-byte logs), so the credit
  state is unconfirmed since run 50 (Nov 1 07:47 UTC, still "Credit
  balance is too low"). Either the READY queue is drained or the dead
  runner failed everything. Asked Connor again for a top-up with
  auto-reload and a campaign reset once D1 is readable.
- D1 unread for the tenth day; three Monday routines fire into it this
  morning. Lightscout Nov 2: 1 lead (HOA manager, email found), third night
  without browser tools, about 60 pending upload, no key.
  vivid-weekly-social-batch missed a second Sunday. No client mail in
  2 days. PR #22 unchanged 4 days. No cloud batch. Dashboard written
  before the brief, as the weekly review proposed. Brief emailed.

## 2026-11-01 (weekly self evaluation, run 2, 18:36 CT)

- Wrote docs/reviews/2026-11-01-weekly.md. Verdict: prospecting ran about
  36 h of 168 (API credit out 10-26 and again from 10-30, runner green while
  dead); Connor acted on two drafts and none of four standing decisions;
  the partner dropped the 11-01 dashboard write (worker restart), let the
  attention list grow to 27 with 16 unchanged items, and drifted its daily
  practice from the committed prompt. Three changes proposed: runner exits
  red on api_error plus auto-reload, push notifications and a 12-item cap,
  Lightscout new-leads mode plus SMARTLEAD_API_KEY. Dashboard refreshed
  (the missed 11-01 write was also caught up at 00:40 UTC), review emailed.

## 2026-11-01 (daily partner run 11, 06:36 CT)

- Runner API credit still out (54 h at run 50, 07:36 to 08:26 UTC, which
  failed a new Pest Control Tullahoma campaign six times). Run 48 (Oct 31
  21:37 UTC) is red: GitHub lost the job in 2 s before any step. Run 49
  claimed nothing. Ten windows since Oct 29 evening, zero leads.
- D1 unread for the ninth day; the three Monday routines will hit the same
  wall tomorrow. Lightscout Nov 1 backfill: 36 checked, 0 emails, about
  230 email-blank leads left with little yield; about 59 pending upload, no
  key. No client mail in 2 days. PR #22 unchanged 3 days. No cloud batch.
  Brief emailed. Self evaluation fires tonight 18:36 CT.

## 2026-10-31 (daily partner run 10, 06:36 CT)

- Runner API credit still out: runs 40 to 45 (Oct 30 01:02 UTC to Oct 31
  06:35 UTC) failed every Claude call and all exited 0. Run 45 claimed a
  new Pest Control Mt. Juliet campaign and failed it six times. Asked
  Connor again for a top-up with auto-reload.
- D1 unread for the eighth day. Weekly Insights ran Oct 30 without Stripe
  or D1; it lists Q-1003, Q-1004 and Q-1005 as expiring Nov 8 to 10 and
  asks whether ODS is a client, whether to void Q-1003, and whether the
  Fenlo Buford bid is live.
- Lightscout Oct 31 backfill: 66 checked, 12 emails, about 59 pending
  upload, no key. Get Lit draft 9 days old. No client mail. No cloud
  batch. Brief emailed.

## 2026-10-30 (daily partner run 9, 06:36 CT)

- Runner API credit ran out again: run 40 logged "Credit balance is too
  low" at 01:52 UTC and run 41 (07:10 to 08:00 UTC) failed every discovery
  call while exiting 0. Second outage since Oct 26. Asked Connor to top up
  and set auto-reload; the fail-on-api_error runner change is still owed.
- D1 unread for the seventh day. PR #22 unchanged since Oct 29. Lightscout
  Oct 30: 0 leads, second night without browser tools. Get Lit draft still
  unsent; no replies yet from ODS or Benson. No cloud batch. Brief emailed.

## 2026-10-29 (daily partner run 8, 06:36 CT)

- Connor sent the ODS reply (Skyler McLain) and the Benson follow-up at
  05:23 CT; the Get Lit follow-up draft is the only one left. PR #22 got a
  fifth commit at 05:29 CT: the outreach sequence is now a two-step soft
  opener (day 0 check-in, day 3 bump, no pitch), demo offer by hand after
  an interested reply. Still unmerged; same deploy order.
- Two new routines created through the Claude app at 05:00 CT ("Morning
  brief" daily 08:23 CT, "Heartbeat" every 3 h) overlap the partner brief
  and the Monday Brief; put to Connor which one to keep.
- D1 unread for the sixth day. Runner: 28 green windows. Lightscout: 57
  checked, 1 email, about 47 pending, no key. No cloud batch. Brief emailed.

## 2026-10-28 (daily partner run 7, 06:36 CT)

- trenches-hq: PR #21 (Vivid Light Show page, guestbook, deploy workflow
  now covers vivid-lightscapes and vivid-leads-worker) merged 2026-10-27
  21:25 CT and both Vivid Workers deployed at 02:26 UTC. PR #22 (restart
  Trenches outreach with a 4-email sequence, hot lead alerts, EMAIL_SENT
  webhook storage, webhook secret moved to a Cloudflare secret, runner
  backoff and varied discovery terms, 350-minute chained prospector
  windows) opened 02:40 UTC, mergeable, not merged. Its deploy order needs
  Connor for the secret, merge, deploys and flags; step 3 is live sending.
- D1 unread for the fifth day (Cloudflare connector). Runner: 24 green
  windows, credit holding. Lightscout: 0 leads, 0 emails, 46 pending.
  Three drafts unsent (ODS 1 day, Get Lit and Benson 6 days). No cloud
  batch. Brief emailed.

## 2026-10-27 (daily partner run 6, 06:36 CT)

- Runner credit restored: run 29 (10:37 UTC) saved leads again. The
  Cloudflare connector is unauthorized account-wide (the Monday Brief
  session reported the same on 10-26), so D1 is unread for a fourth day.
- Skyler McLain (Overhead Door Systems, skylerm@odsinc.net) replied on
  10-26: missed call, will find time. Reply drafted in Gmail (not sent).
  The ODS contact is still NEEDS HUMAN INPUT in the trenches-hq roster.
- Lightscout found 18 emails (about 46 pending upload, no key). Marketplace
  Monitor and Books refresh stopped again on 10-26 for the same reasons as
  10-19. vivid-weekly-social-batch still produced no draft. Both Oct 22
  follow-up drafts still unsent (5 days). No cloud batch. Brief emailed.

## 2026-10-26 (daily partner run 5, 06:36 CT)

- Prospector runner out of Anthropic API credit: run 24 (06:17 UTC) logged
  "Credit balance is too low" on every discovery call (Pest Control
  Eagleville, camp_64a46f5a) and idled to the end of its window; the
  workflow still reports success. The orchestrator is confirmed creating
  new campaigns while the runner heartbeats without working.
- D1 unreadable for the third day (Cloudflare connector). No cloud batch
  today: no campaign can be chosen without D1 and the weekly review called
  the batches make-work.
- vivid-weekly-social-batch left no Gmail draft after its first unattended
  run (Oct 25). Lightscout: Franklin, 1 lead, 0 emails, about 28 pending.
  Both Oct 22 follow-up drafts still unsent (4 days). Brief emailed with one
  ask at the top (credit top-up), per the weekly review.

## 2026-10-25 (first weekly self evaluation, 18:36 CT)

- Wrote docs/reviews/2026-10-25-weekly.md: runner alive (13 green windows),
  partner blind for two days (Cloudflare connector), one of five standing
  asks cleared this week, fenloservices.com runs code not on main (PR #19
  open), discovery loop wastes most of each runner window. Three changes
  and three decisions put to Connor. Daily prompt changes proposed, not yet
  applied.

## 2026-10-25 (daily partner run 4, 06:36 CT)

- D1 unreadable for the second day (Cloudflare connector not authorized).
  Snapshot D1 figures still carry the 2026-10-23 read.
- Prospector runner: runs 10 to 19 all green, each the full 50 minutes,
  about every 5 hours. Log tails show Tree Service Smyrna (run 16) and
  Electrical Smyrna (run 19), campaigns that were not in the Oct 13 backlog,
  so the orchestrator is likely creating campaigns again. Every log ends in
  all-duplicate discovery calls; an exclusion list plus a stop rule is the
  proposed fix (decision put to Connor).
- Brief emailed. 12-row Murfreesboro plumbing shortlist saved to Drive (not
  deduped, campaign unconfirmed, 4 phones). Both Oct 22 follow-up drafts
  still unsent (72 h). Lightscout: 45 checked, 0 emails, about 28 pending,
  no key. Self Evaluation fires tonight 18:36 CT.

## 2026-10-24 (daily partner run 3, 06:36 CT)

- The GitHub Prospector runner is alive: TRENCHES_RUNNER_KEY was added on
  2026-10-23 evening. Runs at 23:10 (manual), 00:44 and 05:56 UTC each used
  the full 50-minute window; Electrical and Fencing Murfreesboro were worked
  and at least 7 leads saved (first new leads since 2026-09-06). Logs show
  discovery calls returning mostly duplicates (0 to 2 new names per call);
  an exclusion list in the discovery prompt is the next fix.
- D1 could not be read this run: the Cloudflare connector lost its
  authorization. Snapshot numbers from D1 are carried from 2026-10-23 and
  marked as such. Connor must reconnect the connector.
- Brief emailed. 11-row Murfreesboro HVAC shortlist saved to Drive (not
  deduped, 6 phones). Both Oct 22 follow-up drafts still unsent. Weekly
  Insights ran 2026-10-23 16:05 CT. Lightscout: 1 lead, about 21 pending
  upload, no key. No OPS_PARTNER_ACTION event written (D1 unavailable).

## 2026-10-23 (daily partner run 2, 06:36 CT)

- Brief emailed. No client or prospect replies in 7 days; the two Oct 22
  follow-up drafts are still unsent. 12-row Murfreesboro roofing shortlist
  saved to Drive (snippet-verified only, 1 phone). Dashboard snapshot
  refreshed (ops-dashboard/snapshot-2026-10-23.json). No flags moved.
- Found: the trenches-hq "Prospector runner" workflow has failed 6 times on
  its hourly schedule since 2026-10-22 07:37 UTC because TRENCHES_RUNNER_KEY
  is empty. PR #20 (The Door Crew proposal and demo site) merged to main
  2026-10-22 18:44 CT by another session and is not deployed; no client
  folder or roster entry exists for The Door Crew.
- Lightscout 10-23 run: email backfill, 87 checked, 7 emails, 27 pending
  upload, still no Smartlead key.
- OPS_PARTNER_ACTION event written to D1 (first one; yesterday's was not).

## 2026-10-22 (first daily partner run, 06:36 CT)

- Brief emailed. Two follow-up drafts left in Gmail (Q-1004, Q-1006 covering
  Q-1005). 7-row Murfreesboro tree-service shortlist saved to Drive
  (directory sites unreachable from the cloud, so snippet-verified only).
  Dashboard snapshot refreshed. No flags moved; the deployed runner guard
  replaces the routine's flag rule, prompt updated accordingly.
- Found "Lightscout Nightly Lead Sweep" (created 2026-10-21 by another
  session, 02:17 CT daily): Vivid B2B prospecting into its own artifact DB.
  Its 10-22 run: 1 lead, about 20 emailed leads pending upload, no Smartlead
  key. The partner no longer does a Vivid batch.
- Still blocked on Connor: TRENCHES_RUNNER_KEY, SMARTLEAD_API_KEY, the
  Smartlead campaign id, the orphan cleanup.


- Prod: `trenches-os-api` deployed again from GitHub Actions at 02:23 UTC
  (run 39711110115, commit 251dac5, includes PR #17 failed-job logging and
  PR #18). Workflow tagged `deploy/trenches-os/2026-10-22-0223`. Live bundle
  (6,079 lines) synced into `trenches-os-api/src/index.js`.

- Decision: GitHub Actions is the only deploy path (Connor). trenches-hq
  `/deploy` skill rewritten to dispatch the workflow; chatbot-widget added;
  `mode=full` for config changes. See DECISIONS.md.
- Requalification: 347 of 361 HUMAN_REVIEW leads re-driven through
  LeadLifecycleWorkflow via `deferred_events` (reason REQUALIFY_2026-10-22),
  25 per cron tick. 14 have no research row and were not eligible. Early
  readout: gap points now land, but validation (confidence under 0.70,
  missing listing evidence, contradictions) keeps most in review; a few
  DISQUALIFIED (modern site found). Final: 347 scored, 342 back to review
  with refreshed reasons, 5 DISQUALIFIED, 0 QUALIFIED. Review, section 12.
- trenches-hq main also took PR #17 (log and count failed prospector jobs),
  not yet deployed.

## 2026-10-22 (deploys)

- Decision: Smartlead is the Trenches outreach channel (Connor). See DECISIONS.md.
- trenches-hq: PR #15 merged (runner guard, Actions prospector runner, demo
  quote escaping, checkout GET to POST, Stripe signature age check, /upload
  limits, GitHub deploy workflow). PR #16 merged (deploy verify accepts a
  DEGRADED /health).
- Prod: `trenches-os-api` deployed from GitHub Actions at 01:40 UTC, version
  `06f3b688`, commit 0782259. Previous version `3277e13b` had been deployed
  from the desktop at 00:06 UTC (the PR #14 scorer fix). `/health` answers
  503 DEGRADED by design (361 leads in HUMAN_REVIEW over 48 h); the cron
  lease updated at 01:42 UTC on the new version.
- Prod: `trenches-site` deployed from GitHub Actions at 01:43 UTC, commit
  0782259 (run 39707290569 succeeded). Live bundle carries the /upload
  limits and the Stripe timestamp check.
- Repo: both bundles re-synced into `trenches-os-api/src/index.js`
  (6,050 lines) and `trenches-site/dist/index.js` (23,806 lines);
  `recovered/` regenerated.
- claude.ai: weekly scheduled task "Trenches Self Evaluation" created
  (Sunday 18:36 CT, `trig_01TZAtk3yYH2bQ6yUSwhQbd7`), bound to the partner
  session. Prompt in `business-partner/SELF-EVALUATION-PROMPT.md`.
- Flags: none moved. Still off: OUTREACH_AUTONOMOUS_ORCHESTRATOR_ENABLED
  (needs a Smartlead campaign id first). Runner still offline until
  TRENCHES_RUNNER_KEY is added and the Actions runner is started.

## 2026-10-22 (later)

- trenches-hq: pushed branch `claude/orchestrator-guard-scorer-fix` (700acb4):
  runner guard in `prospector-jobs.ts`, Actions prospector runner workflow,
  demo quote escaping, checkout GET to POST, Stripe signature age check,
  `/upload` limits. Not merged, not deployed. Scorer fix was already merged
  as trenches-hq PR #14.
- Prod D1: 75 dead-campaign candidates set FAILED, 3 FAILED demo jobs set
  CANCELLED. Sequences, failed-campaign archive and test drafts still open
  (permission guard); SQL in the review, section 10.
- Dashboard snapshot updated. Review section 10 added (fixes, cleanup,
  routine findings, full session list).
- Flags: none moved.

## 2026-10-22

- Found: the code that deploys lives in `cmckendry-ai/trenches-hq` (created
  2026-10-10, TypeScript source, agents, skills, client logs). This repo had
  not been pushed since 2026-10-09. See `docs/DECISIONS.md` 2026-10-22.
- Repo: `trenches-os-api/src/index.js` and `recovered/` synced to the bundle
  live on 2026-10-13 (6,007 lines: quote optional lines and discounts,
  `/api/quotes/preview`, wider Smartlead event map, `autoReplyMode` removed).
  `trenches-site/dist/index.js` synced to the 2026-10-21 bundle (23,793
  lines: /hq Command Center, portal overhaul, analytics, renewals).
- Repo: `wrangler.jsonc` placeholders filled from trenches-hq (queue
  `trenches-events`, workflow `trenches-lead-lifecycle`, cron `*/2 * * * *`).
  Deploy workflow retired to manual-only with a typed confirmation.
- Repo: added `ops-dashboard/` (Ops Desk page and today's snapshot),
  `business-partner/ROUTINE-PROMPT.md`, `patches/trenches-hq/` (orchestrator
  runner guard, scorer fix, GitHub Actions prospector runner; typecheck and
  preflight pass), `docs/reviews/2026-10-22-operating-review.md`.
- claude.ai: published the Ops Desk
  (https://claude.ai/artifact/XRmBDFou4sMNkTzBpWtWRy) and created the daily
  scheduled task "Trenches Business Partner" (06:36 CT,
  `trig_01N6MkUMur9PQuEBxHS2G3o7`), bound to session
  `session_019R634mVtEgZAVNXziMTcSb` because fresh-session tasks cannot be
  given connectors from this API.
- Prod: no changes. No flags moved. Nothing deployed.
- Still broken: runner offline since 2026-10-03, 20 READY campaigns unclaimed,
  outreach off since 2026-09-13, 3 quotes unviewed, scorer bug, see the review.

## 2026-10-01 (later still)

- Repo: `trenches-os-api/wrangler.jsonc` now declares the `EMAIL` send_email
  binding, a cron trigger block, `migrations_dir`, and observability. Queue
  name, workflow name and cron expression remain `TODO-confirm` because no
  Cloudflare API token is available in this environment to read them.
  `trenches-os-api/scripts/pull-live-config.sh` prints them given a token.
- Repo: the deploy workflow now runs on push to `main` (paths under
  `trenches-os-api/`) and still refuses while placeholders remain.
- Blocked on Connor: add `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`
  to the Claude cloud environment (for the script) and to the GitHub repo
  Actions secrets (for the deploy). Then one session runs the script, fills
  the three values, and the next push to main deploys.
- Prod: no changes.

## 2026-10-01 (later)

- Repo: restructured as a monorepo. API moved to `trenches-os-api/`. Live
  bundles for `trenches-site`, `chatbot-worker`, two Vivid workers and
  `fenloservices-site` recovered into `<name>/dist/index.js` with READMEs.
  D1 schema exported to `trenches-os-api/migrations/0000_baseline.sql`.
  Added `docs/DECISIONS.md`, `runner/README.md` (placeholder), root
  `README.md`, `.gitignore`, and a manual-only deploy workflow that refuses
  to run until `wrangler.jsonc` is complete.
- Not recovered (needs desktop or dashboard): `runner.py` and its `.env`;
  `vivid-lightscapes` (assets-only worker, the API returns an empty body);
  static assets behind `env.ASSETS` for `trenches-site`; binding configs for every worker except the API.
- Prod: no changes. No flags moved.

## 2026-10-01

- Repo: `src/index.js` replaced with the bundle live in production on
  2026-10-01 (5,898 lines; adds `gmail.ts`, `quotes.ts`, `stripe.ts`, the
  `/api/quotes*`, `/api/outreach/concierge/status` and
  `/integrations/stripe/webhook` routes, removes
  `/api/outreach/email/live-reply/oauth/start`). `recovered/` regenerated from
  it. The previous repo bundle (2026-09-28) would have rolled these back.
- Repo: added `CLAUDE.md`, `docs/SYSTEM-MAP.md`, `docs/CHANGELOG.md`,
  `docs/reviews/2026-10-01-operating-review.md`.
- Prod: no changes. No flags moved.
- Still broken: see the review, section 4.

## 2026-09-28

- Repo: first commit, bundle recovered from the live worker.
- Prod: Orgo runner `orgo-trenches-runner-01` last heartbeat 01:52 UTC.
  Windows runner `connor-windows-runner-01` online. 20 campaigns created by
  cron, all failed (Claude OAuth expired on Orgo, OpenAI no credits).

## 2026-09-13

- Prod: outreach orchestrator rewired to Smartlead and paused
  (`OUTREACH_AUTONOMOUS_ORCHESTRATOR_ENABLED=false`, actor CLAUDE_SAFETY_PAUSE).
  Smartlead webhook secret and mailbox flags set. Smartlead trial had ended
  2026-09-12. No Smartlead campaign was ever created. Last Gmail sync.
