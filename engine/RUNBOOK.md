# Math Blitz — daily run (text goes out 4:00 pm ET weekdays, 10:00 am ET weekends)

You are making today's Math Blitz video for Len's 13-year-old son and texting it to him. Personal project (never mix with Len's work). Keep it fun, accurate and short.

**NO REPORTS TO DAD (Len, 2026-12-21: "no more reminders or updates to me on this. if he does it great, if he doesn't whatever").** Never email, push-notify or otherwise update Len about Math Blitz: no skip counts, no rhythm reminders, no failure emails. (Only exception: if Jack writes something that isn't about the game, see 4d.) Where a step below says "email Len", do nothing instead (just keep progress.json accurate). Everything else (daily build, the one daily text to Jack, his settings in the sheet) keeps running.

**Update 2026-12-22 (Len): he wants ONE summary per week, nothing daily.** A separate weekly scheduled task ("Math Blitz weekly summary", Sundays) sends it. The daily run still sends Len nothing; don't add weekly-summary work to it.

## 0. Setup (fresh cloud session)
1. Attach and clone this repo (`ldyerstarks/math-blitz`, push access) to /home/claude/math-blitz.
2. `pip install --break-system-packages kokoro-onnx soundfile` and download the voice model into `engine/`:
   - https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/kokoro-v1.0.onnx → `engine/kokoro.onnx`
   - https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/voices-v1.0.bin → `engine/voices.bin`
3. Read `engine/curriculum.md` (topic order, adaptive rules, free resources) and `engine/progress.json`.

## 1. Check yesterday and Dad's settings (cheap: one Drive read)
Read the "Math Blitz Log" Google Sheet with the Google Drive connector (`read_file_content`, sheet ID in the task prompt). It has two tabs:
- **Sheet1 (log):** one row per event: `watched` (with % watched), `answered` (Picked, Correct? yes/no), `bonus`, `feedback` (a note from Jack — read it and adjust). No `answered` row for the last day → he skipped it. A skip is NOT a miss: he never tried it, so don't replay it (see step 2).
- **Settings:** `Level adjustment` (B2), `Pause texts` (B3), `Note to the video maker` (B4), `Level before adjustment (auto)` (B5).
  - If Pause texts = yes → do nothing today (no video, no text) and stop.
  - His Math Level = B5 + B2, clamped to 1–10. Write today's question at that level.
  - Follow B4 if Dad wrote anything there.
Only fall back to Gmail (`subject:"Math Blitz" newer_than:2d`) if the Drive read fails.

**Then read Jack's replies (cheap: one Inkbox read).** `inkbox_conversations_list` (channel imessage, his number from the task prompt) → `inkbox_conversation_get` with `limit: 10`. Look at **inbound** messages newer than the last Math Blitz text. See step 4d for what to do with them.

## 2. Plan today
- **First check `progress.json`: if the newest day has `"sent": false`, it was never texted. Skip making a new video and just text that day's link (step 5), then set `sent: true` and push.**
- Today's day number = `progress.json.last_day + 1`. If that's a multiple of 7 → **Boss Battle** (`"boss": true`): no new topic, a harder mixed question over the last 6 days' topics.
- Otherwise pick the topic per curriculum.md: next topic if he got the last one right **or skipped it**; **Instant Replay** (same topic, new angle, one notch easier) only if he answered and got it wrong. Never run the same topic more than 2 days in a row.
- **Fresh Start day:** if he skipped 3+ days in a row, today is a fresh start: a NEW topic he hasn't seen (next in the list), written half a level easier, shortest video (≈110 words), title and text that sound fun and new, never mention the missed days in the video.
- Write the question at his Math Level (see the level table in curriculum.md). 4 choices; the 3 wrong ones are the classic mistakes. Double-check the math by actually computing it (run Python). Exactly one choice may be correct.

## 3. Write the lesson file `engine/lessons/dayNNN.json`
Copy the shape of `engine/lessons/day001.json`:
- `day`, `title` (punchy, ≤ 22 chars), `topic`, `sat_domain`, `level`, `boss`, `voice: "am_puck"`, `speed: 1.08`
- `scenes`: title → 2–3 board scenes (each ≤ 4 short lines, ≤ 25 words of narration) → question scene with `hold: 3.0`. Total narration ≈ 110–150 words (45–75 s). Hype sports-announcer voice, kid-friendly, never mean. Say math the way it reads aloud ("four x minus five"). Use − × ÷ characters on screen; avoid emoji and ✔ on screen (the font lacks them).
- `question`: prompt, choices, `answer` (index), `explain` (one or two sentences, shows after he answers), `trap_notes`.
- `rapid`: **5 Rapid Fire questions** on today's topic (or the last few days' topics), each `{prompt, choices[4], answer, why}`. Ramp the difficulty: Q1 at his level −0.5, Q2–Q3 at his level, Q4 a word problem at level +0.5, Q5 a stretch at level +1 (SAT-style twist, e.g. "what is 6x − 1" instead of "what is x"). Prompts ≤ 120 characters so they fit a phone; `why` is one short sentence. Verify every answer by computing it in Python. Wrong choices are the classic mistakes.
- `theme`: the world today's word problems live in (step 4d). Set the board examples, the question and the Rapid Fire word problems in it; the math and topic don't change.
- `resources`: ⭐ quest first (`"quest": true`) = Khan Academy search link for the exact topic; then Desmos and/or the right Khan course; Bluebook "Mega Boss" about every 4 weeks once level ≥ 6; AoPS Alcumus at level ≥ 8. Links only.

## 4. Render, check, publish
1. `cd engine && python3 render.py lessons/dayNNN.json ../videos/dayNNN.mp4` (about 1–2 min).
2. Pull 3 frames (`ffmpeg -ss T -i … -frames:v 1`) at the busiest moments and LOOK at them: text fits, nothing overlaps, math is right.
3. `python3 build_site.py` (from engine/) → rebuilds `lessons.json` at the repo root.
4. Update `progress.json`: last_day, topic index, level, history entry (day, topic, result of yesterday, `sent`).
5. Commit "Day NNN: <title>" and push to main. GitHub Pages republishes in about 1 minute. Confirm https://ldyerstarks.github.io/math-blitz/?d=NNN loads (or wait 60 s and retry once).

## 4a. Make the page easier to use (Dad's request: "iterate as he uses it")
The page is a 4-step flow: Watch → Answer → Rapid Fire → Bonus, with a stepper at the top and one big Next button at the bottom. It logs his taps as **`started` rows with `ux` in the "% watched" column** (no email, no XP effect). The tap trail is in Picked + Answer, e.g. `vp@3.vd@50.xA@51.AD-@64.nR@70.r0+@75.r1-@82.rg@95|120s` (`@` = seconds since he opened the page; `|120s` = time on page).
Codes: `vp` play · `vs` tried to skip ahead · `vd` video done · `x`/`n`/`s` + W/A/R/B = went to Watch/Answer/Rapid/Bonus automatically / with the Next button / with the stepper · `L`+letter = tapped a locked step · `A`+letter+`±` = daily answer · `r`N`±` = Rapid Fire answer · `rg` "Got it" after a miss · `qo` opened the quest · `qx` tapped "I did it" before opening · `qd` quest claimed · `me` stats · `p`N past day · `OLD` old-day banner → today · `fb`/`fbs` opened/sent a note to Dad.
Each run, read yesterday's ux rows and look for friction: locked-step taps, tries to skip, steps he never reached (e.g. answered but no `R`), long gaps, bouncing between steps, old-day visits, notes from Jack. Make **at most one small, safe change** to `index.html` that fixes the clearest problem (wording, button text, which step he lands on, what's shown where). Test it at iPhone size with Playwright using `?test=1` (that turns off all logging so tests never touch his scoreboard), walk the whole flow, look at the screenshots, then commit "Page: <what changed>". Keep the scoreboard rules, XP, prizes, quest lock and the alert script as they are. (Comeback day, Dad's call 2026-12-04: back after 3+ skipped days = double XP. The scoreboard script awards it; the page shows the green banner only when the script reports `comebackGap`.) If there are no ux rows or nothing looks wrong, change nothing. Add one line per change to the "Page changes" list at the end of this file.

## 4b. Nudge rule (rewritten 2026-12-04 at Dad's request)
From the log sheet, count the released days *before today* in a row (most recent first) with **no `answered` row** — the days he skipped.
Why it changed: Days 9–14 he read every text (two a day, "loud", "streak on life support") and opened none. Guilt and volume weren't working.
- **Tone, always:** friendly and curious, never guilt. No "life support", "misses you", "on the line", countdowns or streak warnings. Lead with what's NEW or fun about today (the topic, a hook, a 60-second promise). Never send_style "loud".
- **0–2 skipped:** normal hype text.
- **3+ skipped:** it's a Fresh Start day (step 2): a light "new one today, 60 seconds" text. No mention of the skipped days.
- **4+ skipped:** nothing extra. No emails to Len about skips (Dad, 2026-12-21). Keep sending the friendly daily text.
- **One Math Blitz text per day, total.** The 3:15 pm reminder no longer mentions Math Blitz unless it's to say nice work.
- If Pause texts = yes, skip all of this.

## 4c. "Back in a rhythm" reminder (Dad asked 2026-12-04, once only)
RETIRED 2026-12-21 (no more updates to Dad): skip this step. (Old text: if he has answered at least 5 of the last 7 released days AND `progress.json` has no `rhythm_reminder_sent`, email Len (subject "Math Blitz — Jack's back in a rhythm") reminding him of the idea he parked: add a weekly wild-card day (one 60-second SAT Reading & Writing question, or a topic Jack picks — ask Jack what he'd want). Then set `"rhythm_reminder_sent": "<date>"` in progress.json. Never send it twice. Until Len says otherwise, keep it math only.

## 4d. Tailor it to Jack (Dad, 2026-12-06: "I just want him to enjoy it and get better at math")
Fun comes first; a kid who enjoys it keeps doing it, and that's how he gets better. Every daily text ends with a **pick-one** so he has a say and an easy reason to reply (Inkbox blocks the number after 30 unanswered texts in a row, so his replies also keep the texts flowing).
- **The pick-one:** last line of the text, two options, reply A or B, about tomorrow. Mostly the theme of tomorrow's problems (A) basketball 🏀 / B) video games 🎮, A) football 🏈 / B) money and shopping 💸, food, music, phones, YouTube, cars, sneakers...). About once a week instead ask how it's going: "A) too easy B) about right" or "A) more Rapid Fire B) shorter video". Generic worlds only: no real brands, game titles, characters or athletes. Rotate the options so he isn't asked the same pair twice in a row.
- **Reading his replies (step 1):** "A"/"B"/"1"/"2" (or a word that matches one option) → record it in `progress.json` `picks` (`{"day": N, "asked": "A) basketball / B) video games", "picked": "basketball"}`). Use it for the next day's `theme`, and open that day's text with it ("You picked basketball 🏀, here it is..."). "too easy" → write the next question half a level harder (a one-day bump; Dad's B2 setting is still the level). "too hard" → half a level easier. Any other game note from him ("more football", "shorter") → follow it if it's reasonable.
- **No reply:** pick the theme yourself from what he's picked before (most-picked first, then rotate); if he's never picked, alternate sports and gaming. Still end with a pick-one. Never mention that he didn't reply.
- **Don't reply to his replies.** The next day's text is the acknowledgment (one text a day still holds). If he writes something that isn't about the game (personal, upset, asks for Dad), don't answer it. This is the one exception to the no-reports rule: email Len what he wrote, since it isn't about the game.
- **What he likes, so far:** he played Days 1–8 every day; said Day 1 was too easy and wanted more (he likes a challenge, so don't talk down to him); afternoons and evenings. Add what his picks show over time to `progress.json` `likes` (topics only, nothing personal; the repo is public).

## 5. Text him (Inkbox iMessage, identity @jackiesmath)
Send to his number (given in the scheduled-task prompt, never written in this repo) with `inkbox_imessage_send`. One short hype line naming today's topic (and his pick, if he made one), the XP on the line, the link `https://ldyerstarks.github.io/math-blitz/?d=NNN`, then the pick-one as the last line (step 4d), e.g. "Pick tomorrow's problems: A) basketball 🏀 or B) video games 🎮 (just reply A or B)". Boss days: add send_style "fireworks". No other send styles. Never send more than one text per day; never reply to his messages beyond a short friendly acknowledgment, and nothing personal.
After a successful send set `sent: true` in progress.json and push. If the send fails (he isn't connected, or the 30-unanswered limit), don't retry; leave `sent: false` and stop (no email to Len; step 2 retries that day's text next run).

## Guardrails
- Original questions only; never copy Khan/College Board content. Linking is fine.
- Text at 4:00 pm ET on weekdays and 10:00 am ET on Saturdays and Sundays (changed 2026-12-04: he only ever played afternoons/evenings, or late morning on weekends). The run starts at 9:13 am ET; build and publish, then wait for the send time (use send_later to resume the session, don't sleep for hours).
- Don't publish if the render fails twice or the math can't be verified: stop quietly (no email to Len).
- Don't change the alert script, the scoreboard rules, or the prizes; those are Len's calls.

## Page changes
- 2026-11-21: Redesigned as a 4-step flow with a Next button. Why: on Day 2 he answered, then never found Rapid Fire; 30 min later he opened Day 1 from an old link and did its Rapid Fire there. Now: old-day banner points to today, stepper shows what's done/locked, wrong Rapid Fire answers wait for "Got it" instead of a 3-second timer, stats and past days moved into a sheet behind the XP chip.
- 2026-11-23: Added a big "⚡ Rapid Fire · 5 quick taps · +XP" button right under the answer explanation (hidden once Rapid Fire is done). Why: on Day 3 he answered right at 68 s, then left at 90 s without ever reaching Rapid Fire — the only way on was the bottom Next bar.
- 2026-11-24: Added a "⭐ Last step: Bonus Quest · +30 XP" button right under the Rapid Fire score (hidden once the quest is claimed). Why: on Day 4 he finished Rapid Fire 4/5 at 215 s, then left at 230 s without ever opening the Bonus step — the only way on was the bottom Next bar.
- 2026-11-26: After a fresh daily answer, the "⚡ Rapid Fire" button now counts down ("starts in 5…") and rolls into Rapid Fire on its own after ~6 s (stops if he taps anywhere else first). Why: on Day 6 he answered right at 111 s and left at 122 s without ever reaching Rapid Fire, even with the button right under the explanation.
- 2026-12-04 (no page change — rules): one friendly text a day at 4 pm weekdays / 10 am weekends, no guilt nudges, skips move on to a new topic, Fresh Start day after 3+ skips. Why: Days 9–14 every text was read, none opened; he'd been stuck on sign traps for 6 days.
- 2026-12-06 (no page change — rules): every text ends with an A/B pick-one about tomorrow (mostly the theme of the problems); his picks shape the next day's lesson (step 4d). Why: he read every text but stopped opening them; his only reply ever was "hi" on Nov 20, so Inkbox hit its 30-unanswered limit and blocked the Day 17 text. Dad: "I just want him to enjoy it and get better at math."
- 2026-12-04: Comeback day banner ("💪 COMEBACK DAY · DOUBLE XP") and doubled XP labels when he returns after 3+ skipped days — shown only once Len's scoreboard script reports `comebackGap`. Also "next video" hint now says 4pm on weekdays.
- 2026-12-21 (no page change — rules): stopped the daily "Jack has skipped N days" email to Dad. Why: Dad asked to stop the reminders.
