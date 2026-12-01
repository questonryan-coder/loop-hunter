# Loop Hunter — Changelog

## v1.11 — 2026-12-01 (weekly autopilot run) — share-flow preview/copy + Hunter's Log

1. **Improve — share flow:** the game-over card now shows the exact share
   text before you send it — a preview box (`id="share-preview"`, same
   treatment as the Daily Challenge card) — plus an explicit
   "Copy result 📋" button (`id="copybtn"`) next to Share, so desktop
   hunters (where `navigator.share` is often absent) get a one-tap copy
   with confirmation instead of a silent fallback. `buildShareText()` is
   the single source for the preview, Share, and Copy across free /
   timed / drift / daily modes; the per-mode texts are unchanged.
2. **Add — Hunter's Log:** every finished run appends one entry to a
   local log (`localStorage lh_history_v1`, newest first, capped at 12):
   Phoenix date, mode (Free Hunt / Daily Challenge / Timed Hunt /
   Endless Drift), and a one-line summary (loops caught, catch time, or
   score). The home screen gains a "📜 Hunter's Log" card that appears
   when entries exist. Local only — no account, no tracking, exactly
   like the stats view. Pool unchanged at 68 segments: no new published
   hour-long masters shipped since v1.10 to cut from (the newer audio
   in the workspace is unpublished MAX beds and reel fragments, not
   published sessions), so no segments were cut this run.

Verified: Node DOM/Audio-stub harness 89/89 (harness-v111.js — all
v1.10 regressions plus v1.11: static markers, exactly one history entry
per finished run across the timed/free/drift E2Es in order, date labels,
home log rendering, share preview == buildShareText() single source,
Copy fallback, 12-entry cap); live recheck after push (see
loop-hunter-log.jsonl).

## v1.10 — 2026-11-24 (weekly autopilot run) — funnel clarity + 12 new segments

1. **Improve — game-over funnel clarity:** the result card now carries one
   primary call to action directly under the Pro paragraph — a button
   ("🎧 Start free at AuraFlow — Pro $9/mo unlocks everything", `id="pro-cta"`)
   linking to auraflowfocus.com, with a plain line under it ("Free to start
   at auraflowfocus.com. Pro is $9/mo and unlocks all 60+ soundscapes.").
   Previously the funnel was a paragraph plus a plain text link list; the
   next step is now one obvious tap. No claims changed, no prices changed.
2. **Add — pool 56 → 68:** seg57–68 cut from three NEW published masters
   never cut before — Mountain Stream ×4 (@300/1200/2100/3000s),
   Harvest Cabin ×4 (@450/1350/2250/3150s) and Rolling Thunderstorm ×4
   (@600/1500/2400/3300s), all hour-long AuraFlow soundscape sessions
   (podcast ep010/ep011/ep012) — 10.0s, 128kbps, 0.4s fades,
   non-overlapping windows, no source-seconds reused. `SEG_SOURCE`/
   `SEG_DUR` extended; unlock shelf and stats now count 15 sessions.
   Salience (same transient-contrast heuristic): all 12 are low
   (stream/cabin/rolling-thunder washes — provenance in
   `hidden_files/loop-hunter-salience/provenance.txt`), so rounds 1–2
   fairness is untouched (22 highs preserved) and the new segments
   deepen the harder rounds, exactly as the v1.6 rain/fireplace batch did.

Verified: Node DOM/Audio-stub harness 78/78 (harness-v110.js — data
consistency at 68, seg57–68 sources/durations/salience, funnel CTA marker,
daily determinism ×4, pickVictim fairness, Timed/Drift E2E regressions,
first-100 unlock line + OG + KONG + tip jar preserved); live recheck
after push (see loop-hunter-log.jsonl).

## v1.9 — 2026-11-17 (owner-ordered, same EPIC pass) — KONG hosts + Drift backdrop slot

Two additions on Queston's word the same evening — his new standing law:
"Anywhere KONG can be useful he should be — but always EPIC, never
bringing the epic level down."

1. **KONG, your host:** the canonical KONG — the warrior-king gorilla on
   his stone throne, golden-hour jungle (`assets/kong-host.webp`, derived
   ONLY from the canonical reference `kong-canonical-form.webp`,
   2048×1152 → 960×540 webp at q82, 101KB; full frame, no crops, no
   substitute likeness) — now hosts the hunt in two places: a host card
   on the home screen under "How it works" ("🦍 Hosted by KONG."), and
   on the game-over screen directly above the tip jar ("🦍 KONG thanks
   you for hunting his stream."). Menu and result framing only — he
   never enters active gameplay, where he'd clutter the listening.
2. **Endless Drift backdrop slot (owner's golden cloudscape):** Queston
   approved his golden sunrise sea-of-clouds photo as the Endless Drift
   backdrop. The upload had not finished syncing when this pass shipped,
   so the slot ships armed-and-waiting: `#driftbg` layer + a boot-time
   preload of `assets/drift-clouds.jpg` that sets `driftBgReady` ONLY
   if the file truly loads. When it lands, dropping the photo at that
   path is the entire integration — entering a drift fades the
   cloudscape in behind the game at 50% under a dark gradient
   (`body.drifting`, 1.4s ease) and game over fades it out; menus never
   show it. Until then the drift keeps the ambient starfield, untouched.

Verified: Node harness 73/73 — all v1.8 checks plus KONG markers
(exactly 2 canonical placements, host copy, canonical-form alt text,
asset on disk at web size), backdrop slot markers, `driftBgReady ===
false` at boot with the photo absent, and the drift E2E re-run with
the backdrop armed: `body.drifting` present during the drift, removed
on the result screen. (First run errored on a harness stub gap —
classList.remove missing from the test stub, not the game; stub fixed,
full re-run 73/73.) Live recheck after push (see loop-hunter-log.jsonl).

## v1.8 — 2026-11-17 (owner-ordered extra pass) — Endless Drift + tip jar + streak celebration

Queston's direct order (Nov 17): "keep making it more EPIC, more entertaining
and feel free to add a tip jar." Three ships in one pass:

1. **Add — Endless Drift mode (closes the last backlog item):** a fourth
   mode on the home screen — the calm counterpart to Timed Hunt. No clock,
   no game over. Rounds run long (`minUniques` = 8) and victim selection
   stays at round-1 fairness all session (high-salience victims only, via
   `pickVictim(…, 1)`; `startRound` keeps the gentle high-salience seeding
   every drift round). A catch grows the streak and the session total,
   then the stream flows into the next round after a 1.8s beat. A slipped
   loop costs only the streak; a false call costs only the streak too —
   the segment keeps playing and the real repeat is still out there
   (stats record just the near-miss, the round isn't over). "🌊 End the
   drift" on the game screen ends the session whenever the player likes:
   the result screen shows loops caught, best streak this drift, and the
   all-time drift best. Bests persist in `localStorage lh_drift_v1`
   ({sessions, totalCatches, bestStreak}) and show on the home card.
   Drift catches still unlock sessions and feed the stats view;
   `saveBest()` is mode-guarded so a long drift's accumulated score can
   never inflate the free-play bests. Drift gets its own share text.
2. **Add — tip jar:** Queston's verified PayPal link
   (https://paypal.me/queston, the same one live in Chef-Vision's
   Profile) in two quiet spots: a line on the home screen and a line on
   the game-over card after the links list. Wording is opt-in and
   guilt-free ("totally optional, always appreciated. The hunt stays
   free either way."), `target="_blank" rel="noopener"`, never shown
   during gameplay, no counts or claims.
3. **Flourish — streak celebration:** catching loops back-to-back now
   feels like something. On a streak of 2+ the ambient realm warms —
   the background particles lean toward gold and brighten (`glowWarm`,
   decaying over a few seconds in the draw loop). On 3+, a burst of
   stars / moons / sparkles / leaves pops over the game screen
   (CSS animation, pruned after ~1.2s, disabled under
   `prefers-reduced-motion`) and escalating cheer lines join the catch
   feedback at streaks 3 / 5 / 8 / 12 / 20. Active in free play, Timed
   Hunt, and Endless Drift. Pure decoration — no score, timing, or
   fairness effect. Pool unchanged at 56 segments; no new audio cut.

Verified: Node DOM/Audio-stub harness 65/65 (script compiles; data
consistency at 56; static markers incl. footer v1.8, exactly 2 tip-jar
links both target=_blank, drift card/buttons/burst layer, first-100
unlock line, OG tags, safe-area CSS; per-mode minUniques free 6,5,4,3,3
/ timed 3 / drift 8; daily determinism ×4 dates; pickVictim fairness
300/300 + no victim repeats; streakCheer thresholds + celebrate warmth;
Timed Hunt E2E regression — false alarm −5s exactly with no game over,
clock end records lh_timed_v1; free-play regression — false alarm still
ends the run; full Endless Drift E2E through the real handlers — catch
banks streak + session total and rolls on, second catch sets best
streak + realm warmth, false call resets only the streak with the
stream still playing, slipped loop resets the streak and rolls into
the next round, End-the-drift records lh_drift_v1 {sessions:1,
totalCatches:2, bestStreak:2} with free-play bests untouched, Hunt
again restarts drift; drift startRound seeding + queue integrity
60/60); live recheck after push (see loop-hunter-log.jsonl). Backlog
now empty — future runs: pool expansion when new masters ship.

## v1.7 — 2026-11-17 (weekly autopilot run) — mobile UX + Timed Hunt mode

1. **Improve — mobile UX:** notch safe-area insets (`env(safe-area-inset-*)`)
   on the main column and footer so nothing hides under phone hardware;
   `overscroll-behavior: none` and `touch-action: manipulation` so a hunt
   never pull-refreshes or double-tap-zooms mid-listen; every secondary
   button now meets the 48px tap-target size; a ≤420px layout pass
   (smaller title, tighter cards, full-size catch button kept); and
   haptic feedback on phones that support it (`navigator.vibrate`,
   silent no-op elsewhere) — a short buzz on a catch, a double buzz on a
   false call or slipped loop, one long buzz when a run ends. With
   vibration unavailable the game plays exactly as v1.6.
2. **Add — Timed Hunt mode (backlog: timed hunt):** a third mode on the
   home screen. 90 seconds on the clock (live TIME cell in the HUD,
   turns red under 15s); rounds run short (`minUniques` = 3) and a catch
   rolls straight into the next round after a 1.2s beat. A false call
   costs 5 seconds instead of the run; a loop that slips past costs
   only the round. Only the clock ends the run. The result screen shows
   loops caught in 90 seconds, and the best Timed Hunt score persists
   (`localStorage lh_timed_v1`, shown on the home card). Timed catches
   still unlock sessions and feed the stats view exactly like free
   play; the share text gets a Timed Hunt variant. Free play and the
   Daily Challenge are untouched (regression-checked). Pool unchanged
   at 56 segments — no new masters were cut this run; the remaining
   backlog item is the endless drift-listening mode.

Verified: Node DOM/Audio-stub harness 34/34 (script compiles; static
markers incl. footer v1.7, OG tags, first-100 unlock line, safe-area
CSS; per-mode `minUniques`; daily determinism; full Timed Hunt flow —
catch banks + next round, false alarm −5s with no game over, missed
repeat restarts the round, clock-out ends the run with best recorded
in `lh_timed_v1`, Hunt-again restarts timed; free-play false alarm
still ends the run); live recheck after push (see loop-hunter-log.jsonl).

## v1.6 — 2026-11-10 (weekly autopilot run) — waveform cue + 8 new segments

1. **Improve — accessibility (visual waveform cue option):** a home-screen
   toggle (〰️ Visual cue, persisted as `lh_wave_v1`, default OFF) draws a
   live waveform of the current segment on a canvas in the game screen via
   a WebAudio AnalyserNode fed by the game's own audio element. Same
   segment => same sound => same shape, so the cue is fair in the same way
   the seeded visual already is. Any WebAudio failure disables the cue
   silently; with the toggle off the game is byte-for-byte the v1.5
   listening experience. This closes the backlog's accessibility item.
2. **Add — pool 48 → 56:** seg49–56 cut from two NEW published masters
   never cut before — Autumn Rain ×4 (offsets 300/1200/2100/3000s) and
   Crackling Fireplace ×4 (420/1350/2250/3150s), both one-hour AuraFlow
   soundscape sessions (podcast ep004/ep005) — 10.0s, 128kbps, 0.4s fades,
   non-overlapping windows, no source-seconds reused. `SEG_SOURCE`/
   `SEG_DUR` extended; unlock shelf and stats now count 12 sessions.
   Salience measured with the same transient-contrast heuristic: all 8
   are low (rain/fireplace are washes — provenance appended in
   `hidden_files/loop-hunter-salience/provenance.txt`), so rounds 1–2
   fairness is untouched and the new segments deepen the harder rounds.

Verified: Node harness 16/16 (script compiles, SEG_DUR/SEG_SALIENCE 57
entries, seg49–56 durations/salience, 22 highs preserved, wave toggle +
analyser wiring, first-100 unlock line + OG tags preserved, footer
v1.6, stats "of 12"); live recheck after push (see loop-hunter-log.jsonl).

## v1.5 — 2026-11-03 (weekly autopilot run) — salience-tuned fairness + 8 new segments

1. **Improve — fairness/difficulty tuning (research brief-02 spec):** every
   segment now carries a landmark-salience tag (`SEG_SALIENCE`: 22 high of
   48), measured by a transient-contrast heuristic ((P95−median)/mean of
   50ms RMS frames) with envelope spot-checks — method in
   `files/research/brief-02-loop-hunter-perception.md`, provenance in
   `hidden_files/loop-hunter-salience/provenance.txt`. Repeat-victim
   selection is round-aware (`pickVictim`): rounds 1–2 draw victims only
   from high-salience segments among the uniques played (fair while the
   player learns), round 3 may draw any, rounds 4+ prefer a victim whose
   same-session sibling also played that round (the similarity lever —
   change-deafness rises with scene similarity). No victim repeats within
   a play session (`usedVictims`, reset per run) — durable auditory
   memory makes a once-caught segment permanently solved. Timing rules
   untouched (8–12s segments, min-uniques slope, one false tap ends the
   run) per the science bars. The Daily Challenge victim is likewise
   high-salience-only, still Phoenix-date-seeded.
2. **Add — pool 40 → 48:** seg41–48 cut from three NEW masters shipped
   Oct 29 (Candlelit Seance ×3, Lantern Keeper ×2, Graveyard Shift
   Ambience ×3) — 10.0s, 128kbps, 0.4s fades, non-overlapping windows,
   no source-seconds reused (these masters were never cut before).
   `SEG_SOURCE`/`SEG_DUR` extended; unlock shelf, stats view, and footer
   now count 10 sessions; "hour-long" copy fixed to "session" (Lantern
   Keeper runs 17m50s). The 13 Nights skin retired itself Nov 1
   (date-checked, no push needed).

Verified: Node DOM/Audio-stub harness (see run checks below); live
recheck after push (see loop-hunter-log.jsonl).

## v1.4 — 2026-10-27 (weekly autopilot run) — load speed + 13 Nights skin + first-100 unlock line

1. **Improve — load speed:** while a segment plays, the next two upcoming segments are preloaded (`preloadNext`, scripted daily stream or free-play queue), so the next segment starts without a fetch gap. No game-logic change; pool, durations, and daily determinism untouched.
2. **Add — 13 Nights seasonal realm skin:** during the Phoenix Oct 19–31 window the game wears its Halloween skin — pumpkin moon, warm gold palette, and a "13 Nights of Haunting" banner under the tagline. The window is date-checked, so the skin retires itself on Nov 1 with no further push.
3. **Pending one-shot (FIRST-100 push plan §3.7 / step M5, spent in this run):** the win-to-unlock card gains one secondary line directly under the existing auraflowfocus.com unlock link (site link stays first and primary): "Own the full sessions 🎃 The Haunted Sessions — all 7 hours, one download: https://qstnryan.gumroad.com/l/tmhxjo".

Verified: Node DOM/Audio-stub harness — 10/10 checks (syntax, seasonal skin active on Phoenix Oct 27, pumpkin moon + banner, unlock line present directly after the unlock link with the site link first, footer v1.4, preload cache holds the next 2 mp3s after a round start); live recheck after push (see loop-hunter-log.jsonl).

## v1.3 — 2026-10-23 (gate ALLOW seq 382) — the EPIC pass

The proven Wordle/Heardle mechanics, adapted honestly to a listening
game. All client-side, single index.html, no backend:

1. **Spoiler-free visual share strip** — the daily share text gains a
   block strip: one ⬛ per segment heard and let pass, with the final
   block (the call segment, or the repeat that got away) graded 🟩
   caught · 🟨 near (call within ~2s of the true loop point) · 🟥 far
   or missed. No names, no numbers — the strip cannot leak which
   segment loops. Stored on the daily record (`strip`); v1.2 records
   without one simply share without a strip.
2. **Stats view** — a "📊 Your stats" panel on the home screen
   (`localStorage lh_stats_v1`): hunts played (every completed round,
   both modes), loops caught + catch %, current & best daily streak
   (daily-only, as streaks always were — `bestStreak` now tracked in
   `lh_daily_v1`), fastest catch, closest near-miss ever (false-alarm
   calls only — a full miss doesn't count), sessions unlocked (n of 7).
3. **Next-daily countdown** — "Next hunt in HH:MM:SS" on the home
   daily card and the daily result card, ticking every second toward
   the next America/Phoenix midnight; at rollover the home card
   re-renders onto the new day's challenge.
4. **One hint per daily** — Daily Challenge only (free play stays
   pure). Pressing 💡 Hint spends the day's hint (`hintKey` in
   `lh_daily_v1`) and arms a 20-second window centred on the true loop
   point; when the stream reaches it, a subtle pulsing "👂 the loop is
   close… listen sharp" indicator glows. A hinted official result is
   flagged on the record and the share text owns it: "· hint used".
5. **Streak milestones** — at 3 / 7 / 14 / 30 days a celebration line
   ("🔥 7-day streak — a full week of hunting.") appears on the daily
   result and the home card.
6. **Personal bests** — beating your fastest catch (earliest catch
   time into a round) shows "⚡ New best: caught in M:SS!" in the
   catch feedback and on the result screen. A first-ever catch sets
   the mark silently — nothing to beat yet.

Notes for the weekly autopilot: v1.2 behaviour is unchanged underneath
(deterministic daily, official-first-attempt, near-miss meter, unlock
shelf — all regression-checked). New storage keys: `lh_stats_v1`;
`lh_daily_v1` gained `bestStreak` + `hintKey`, and daily records gained
`strip` + `hint`. If the segment pool changes, the hint window and
strip need no changes (both derive from the stream/`SEG_DUR`).

Verified: Node harness (DOM/Audio stubs, real handlers) — 70 checks:
determinism byte-identical across loads; forced daily win (strip,
stats, unlock, no overwrite on replay, PB on the faster replay);
hint exactly-once + window math + indicator on/off + share flag +
free-play purity; near-miss wolf (dist −0.8s, 🟨 strip, closestMiss);
missed daily (🟥 strip, no closestMiss); countdown lands exactly on
Phoenix midnight; seeded 2-day streak → milestone at day 3; free-play
regression. Live URL re-fetched after push (HTTP 200, v1.3 markers).

## v1.2 — 2026-10-23 (gate ALLOW seq 381)

Three features, all client-side (no backend, no accounts, no analytics):

1. **Daily Challenge** — a distinct mode on the home screen, labeled with
   today's America/Phoenix date. One deterministic stream per day (mulberry32
   seeded by YYYYMMDD): same victim segment, same order, same repeat
   placement for every player. The first completed attempt of the day is the
   official result (stored in `localStorage lh_daily_v1`); replays are
   practice and never overwrite it. A daily-play streak (consecutive Phoenix
   days) is tracked and shown on the home card, the result card, and the
   share text. Result screen carries a formatted share block
   ("🎧 Loop Hunter Daily — Oct 23, 2026 · Caught it in 0:43 · 3 hunts this
   week") with a Copy button and `navigator.share` where available.
   *This closes the "daily-challenge seed" item on the autopilot backlog.*
2. **Near-miss meter** — in all modes. The true loop point is the moment the
   repeat segment starts on the round timeline; after any call (or a missed
   repeat) the result shows the signed distance in seconds, a two-marker
   timeline (🎯 true loop point vs 👆 your call), and plain-language text
   ("0.8s early — so close it hurts"). Free-play false alarms before the
   repeat is placed show an exact *minimum* distance and say so. Catches
   also get a compact near-miss line in the in-game feedback.
3. **Win-to-unlock** — catching a loop unlocks the full session that segment
   was cut from. Unlock card on the result screen + a persistent "Unlocked
   sessions" shelf on the home screen (`localStorage lh_unlocked_v1`).
   Segment→session mapping lives in `SEG_SOURCE` in index.html, derived
   from the build order in the project records (v1: Midnight Forest /
   Haunted Rain / Gothic Cathedral, 8 each, seg01–24; v1.1 log: +4 each
   from Fog Over the Moors / The Cellar / Witching Hour / Pumpkin Hollow,
   seg25–40). Links always go to https://auraflowfocus.com — no per-session
   deep links are published, so none are invented.

Notes for the weekly autopilot: free play is unchanged except the near-miss
additions and a longer catch pause (2.6s, so the near-miss/unlock feedback
is readable). Segment durations are hard-coded in `SEG_DUR` (ffprobe
measured) — if the pool changes, re-measure and update it, and extend
`SEG_SOURCE` for any new segments. Daily stream length mirrors free-play
round 1 (repeat lands as segment 7–9).

Verified: Node harness (DOM/Audio stubs) — 31 checks: daily determinism
across independent loads, near-miss distance math against known segment
timings incl. an exact daily false-alarm distance, forced daily win through
the real handlers (unlock + share + streak + no overwrite on replay), and a
free-play regression pass. Live URL re-fetched after push (HTTP 200, new
feature markers present).

## v1.1 — 2026-10-23

OG/Twitter share tags + share image; pool 24 → 40 segments (Fog Over the
Moors, The Cellar, Witching Hour, Pumpkin Hollow, +4 each).

## v1 — 2026-10-23

Playable game: 24 real AuraFlow segments, one secret repeat per round,
THAT'S A LOOP catch mechanic, streak/score/best in localStorage, game-over
funnel to auraflowfocus.com.
