# Motion: definition, capture and judging

`smoothit` and `aliveit` share this file. Both scripts live beside it. Use the installed
`smoothit` directory as `$motion` in the Bash examples. Use Git Bash on Windows.

## The definition

**Smooth** is how an interaction feels. It is measurable.

1. **Instant**: something visibly changes on the first frame after touch-down (8 to 16 ms),
   not on release.
2. **Attached**: while dragging, what is dragged stays under the finger every frame. No lag
   behind the finger, no snapping between positions mid-gesture.
3. **Continuous**: nothing pops in, pops out or teleports. Every element travels from where it
   was to where it goes.
4. **Physical**: springs, not fixed-duration timers. Release carries the finger's velocity, the
   settle has no hard stop, and an animation grabbed midway continues from where it is.
5. **No dropped frames**: holds the display's full rate (120 Hz on ProMotion) while the next
   screen mounts, data loads or anything else happens behind it.

**Alive** is how it looks while it moves. It is taste.

6. **Alive**: the control reacts like a material: it magnifies, stretches with velocity,
   refracts or flexes, so the motion reads as a physical response to the finger.

Alive is only ever motion during an interaction. Everything comes to rest when the finger
leaves; nothing loops, pulses or shimmers while idle (that pegs the GPU and heats the phone).

The reference is Apple's iOS 26 tab bar as WhatsApp ships it: a glass lens on press that
follows the finger across tabs, magnifies the icon under it, and shrinks back into the
selection pill on release. A simulator capture of Apple's bar through this pipeline scored 9
(opus) and 8 (gpt-6.2-sol), so the pipeline can recognise the real thing.

## Score scale

Each judge scores every rule in scope from 0 to 10 and gives one overall score.

| Score | Means |
| --- | --- |
| 10 | Indistinguishable from Apple's best system controls. |
| 8-9 | Ship it. Nothing a user would notice; a frame-by-frame look finds only nitpicks. |
| 6-7 | Works, but a user feels it: a late start, a visible snap, a timer-shaped settle. |
| 3-5 | Clearly dull or janky: pops, lag behind the finger, hitches during transitions. |
| 0-2 | Broken: no feedback, frozen frames, or motion that fights the finger. |

The overall score is the judge's own judgement, not an average, and it can be no higher than
the lowest rule score plus 1. One bad hitch spoils an otherwise perfect interaction.

Both judges must give a playable mock at least 8 overall. For a finished build, both must
also give every required rule at least 8. Report baseline scores and failed checks as they are.

Keep measurements separate from visual judgments. A 25 fps video samples about every 40 ms.
It can show a jump, but it cannot establish first-frame latency or prove 120 Hz rendering.
Use device frame timing for a measured frame rate. Label visible hitches as observations.
When the evidence cannot establish a required rule, mark it unverified and say what evidence
is missing. Continue with the other rules and keep the final result provisional.

## Capture

Judges score evidence, never a description. Every capture produces a video, a gesture timeline
and a motion report.

**The gestures**, the same every time so captures compare: a tap, a press and hold, a slow drag,
a fast flick, and an interrupt (grab or tap the control while it is still settling). Write down
when each one starts and ends (a timeline): judges need it, and motion that never happened has
no other trace.

**Getting the app running** is the project's job, not this file's: use the project's run skill
or notes (scratch database, ports, sign-in) and leave other sessions' servers and devices alone.

**Keep the simulator signed in.** Use one dedicated simulator for motion work and reuse it: across
rounds and across runs, never erase it, reinstall the app or sign out. Between rounds, load new
code by reloading the JavaScript bundle (Metro's reload, or reopening the dev URL), not by a cold
reinstall, and confirm the simulator runs the new bundle before recording. When you finish,
shut the simulator down (it keeps its sign-in) and record its name and UDID where the project
keeps such notes, so the next run boots it instead of building a new one. A running simulator
costs the whole machine CPU, and a starved machine records hitches that are not there; check
the load before a capture (`uptime`). With the one-minute load above the machine's core count,
wait or find what is busy; when it is not yours to stop, say so in the judges' packet.

**Sources:**

- **iPhone** (the only source for rule 5): a screen recording made on the device. Ask the user
  to record when the change needs a device; say exactly which gestures to perform. For a hard
  rule 5 number, record the device over the cable with Instruments' Animation Hitches template
  (`xcrun xctrace record --template 'Animation Hitches' --device <udid> --attach <app>`).
- **iOS simulator**: `xcrun simctl io <udid> recordVideo --codec hevc <file>.mp4` while UI
  automation plays the gestures. The h264 encoder fell to about 13 fps on a loaded Mac, below
  what rule 3 needs; hevc kept 60. Trust it for rules 1 to 4 and 6, never for rule 5 (it renders on
  the Mac's GPU). Its limits:
  - The recording shows no touches, so the timeline is the only record of where the finger was.
    Build it from the automation's own timestamps (Maestro: `--debug-output`, `commands.json`).
  - Maestro taps, long-presses and swipes, but cannot press, hold and then drag, and a second
    tap lands well after the first settles, so it cannot interrupt. XCUITest's
    `press(forDuration:thenDragTo:)` can hold then drag. When no tool can interrupt, say so and
    let the judges score interruption from the code.
- For **HTML mocks**, run `record-mock.mjs` beside this file from a project with Playwright
  that supports `page.screencast`. Mark touch targets with `data-target`. The recorder plays
  the five gestures, draws a touch dot and writes `video.webm` and `timeline.tsv`. It times
  each gesture relative to the first recorded frame. The 25 fps video shows continuity
  and appearance. Leave rule 5 unverified.

**Report:**

```bash
bash "$motion/motion-report.sh" "$video" "$out" --crop "$crop" --timeline "$timeline"
```

- `--crop` the control plus some room around it (a tab bar: the bottom 160 pt). A small control
  is unreadable on a full-screen sheet. The crop keeps the recording's own frame timing; a plain
  re-encode of a simulator recording drifts every time in the report.
- `--timeline` takes tab-separated `start  end  label` lines in seconds from the video's start.
  It adds a 10 fps sheet per gesture, even when the control never responds. Include the word
  `drag`, `swipe`, `flick`, `pan` or `scroll` in the label for continuous gestures. The report
  checks for stalls between moving frames within each such gesture and the 600 ms settle
  after it. Elsewhere, gaps of 150 ms or more separate motion segments so a deliberate hold
  can stay still.
- It also writes one sheet per burst of motion (`sheet-NN.png`, 30 fps), `sheets.txt` naming the
  window of every sheet, and `report.txt` with the hitches: a gap of 50 ms or more, or 3+ frozen
  frames while something moves. Two-frame pauses are listed but not counted; in a drag they are
  usually the finger. Apple's tab bar shows 2 hitches and 5 pauses over 10 segments, so counts
  are evidence, not a verdict.

## Pre-check before judging

A judging round costs minutes, so do not spend one on work that visibly is not ready. Before
calling the judges on anything you changed (a fix, a build, a revised mock), read `report.txt`
against the timeline and open the frames around every flagged hitch:

- A hitch inside a gesture, or in the 600 ms settle after it, where the frames show **the
  control itself** freezing or jumping: not ready. Fix it and capture again.
- A gesture whose sheet shows no response where the change should give one: not ready.
- A hitch where the control is at rest, or where only the content behind it changes (a screen
  switch under a settled bar): pass it to the judges. Apple's own tab bar shows two of these.

This is a gate, not a score: write down what you saw and why it blocked the round, and never
put a number on it. A blocked round does not count toward the three. After three blocked
captures in a row, call the judges anyway and let their scores say how far off it is.
Baselines and the native control are never pre-checked: they are scored as they are.

## Mock authors and judges

For `aliveit`, give each of the three Opus authors its own brief and folder. Keep that
author's session for revisions. The main agent builds the user's pick and handles fixes.

For each capture, launch two fresh, independent judges in parallel at high effort.
Neither judge writes code. Never score your own work or reuse an author's session to judge.
Give both judges the same prompt below, the sheets, `sheets.txt`, `report.txt`, the timeline
and relevant source files. Include the screen and design references for mocks. Exclude
previous scores, author notes and your own opinions. Remove the author's build note from
the judging copy of the HTML. Name every image in the prompt and tell Opus to open each
with Read. Both tools use `runner="${CLAUDE_CONFIG_DIR:-$HOME/.claude}/bin/codex-run.sh"`.

### In Claude Code

- For mock authors, launch three `Agent` calls with `model: 'opus'` in one turn. Send revisions
  to the original agent for that direction.
- For a large `smoothit` fix, you can delegate implementation to a separate Opus agent.
- For the Opus judge, use a fresh `Agent` with `model: 'opus'`, `effort: 'high'` and label
  `judge:opus-<topic>`. Include the JSON format in the prompt and save the reply.
- For the GPT judge, use `codex-runner` with label `gpt-6.2-sol:judge-<topic>`, a unique run ID,
  `--mode judge --effort high` and one explicit `--image FILE` per image.

### In Codex

Use the signed-in Claude Code CLI for Opus. Run each call from a folder containing only
its `prompt.md` and the files named in that prompt. Copy relevant source and images there
so Read can open them. Keep replies outside the folder. Use absolute paths for output.

```bash
opus=(claude --print --model claude-opus-5-6 --effort high --output-format json
      --safe-mode --restricted --strict-mcp-config --permission-mode dontAsk
      --tools Read --allowedTools Read)
```

For each mock, request raw self-contained HTML with the gestures and native build note in
an HTML comment. Run the three calls concurrently in their separate folders. Save each
response's `result` as that author's HTML file. For revisions, use the same folder and
`session_id` with a fresh prompt containing both judges' notes.

```bash
if [ -n "${session_id:-}" ]; then
  "${opus[@]}" --resume "$session_id" < revision.md > "$reply"
else
  "${opus[@]}" < prompt.md > "$reply"
fi
```

For judging, run these commands concurrently from the same clean evidence folder.
Use a fresh `$id` per capture. Put all sheets and reference images in the folder's top
level as PNG or JPEG files. Check both exit codes.

```bash
"${opus[@]}" --no-session-persistence < prompt.md > "$reply" &
opus_pid=$!

runner="${CLAUDE_CONFIG_DIR:-$HOME/.claude}/bin/codex-run.sh"
images=()
for image in ./*.png ./*.jpg ./*.jpeg; do
  if [ -f "$image" ]; then images+=(--image "$image"); fi
done
bash "$runner" start --mode judge --effort high --id "$id" --repo "$PWD" \
  --prompt "$PWD/prompt.md" "${images[@]}" &
gpt_pid=$!
opus_exit=0
gpt_exit=0
wait "$opus_pid" || opus_exit=$?
wait "$gpt_pid" || gpt_exit=$?
printf 'Opus exit %s, GPT exit %s\n' "$opus_exit" "$gpt_exit"
```

For every Claude CLI call, check the exit code, `subtype: success`, a nonempty `result`
and `claude-opus-5-6` in `modelUsage`. Parse the judge's `result` as JSON. Keep the outer
response for its session ID and model information.

### Check both results

Check the GPT summary for `CODEX_RESULT=ok` and `CODEX_MODEL=gpt-6.2-sol`. Read the JSON
from `CODEX_REPORT` or `CODEX_REPORT_WIN`. If the runner hasn't returned, use
`bash "$runner" status --id "$id"` and check the run's `summary` and `report.md`.
If a judge fails, returns invalid scores or uses the wrong model, retry that judge on the
same evidence. Report any remaining failure and leave the round incomplete.

### Prompt for a capture of the app (rules 1 to 6, or the subset in scope)

```
You are judging the motion of a UI interaction you did not build. Score only what the
evidence shows. If something cannot be seen in the frames, say so rather than guessing.

What it is: [one line: the screen and the control]. Captured on [device or simulator, recorder,
frame rate], cropped to [what].
Gestures, in order (times in [timeline file], seconds from the start of the video): [list].
[Anything the capture could not do, such as "the interrupt did not interrupt", and what the
judge should use instead.]
Rules in scope, with the score scale: [paste the rules from "The definition" and "Score scale"].
Evidence: motion sheets sheet-NN.png and gesture sheets gesture-NN.png (sheets.txt gives each
one's window and frame rate; frames read left to right, top to bottom), report.txt,
[source files, if any].

For each rule, give a score from 0 to 10, the frames or measurements that justify it and
the concrete change that would raise any score under 8. Use null for a rule the evidence
cannot establish and explain what is missing. Separate visible hitches from measured frame
timing. Only device evidence can support rule 5.
Give an overall score at most one point above the lowest scored rule, or null if none
could be scored. Describe the biggest problem in one sentence. Do not edit any files.

Reply as JSON only:
{"rules": [{"rule": "instant", "score": 0, "evidence": "", "fix": ""}],
 "overall": 0, "biggest_problem": ""}
```

### Prompt for an HTML mock (rules 3, 4, 6 and fit)

A browser says nothing true about rules 1, 2 and 5, so a mock is scored on continuous,
physical, alive and **fit**: does it look like it belongs to this product, not like a demo of
an effect. Fit is judged against the product itself, so the packet adds a screenshot of the real
screen the control sits on, and the design system's tokens and component catalog when the
project has them.

```
You are judging an interactive HTML motion mock you did not build. Score only what the
evidence shows. If something cannot be seen in the frames, say so rather than guessing.

What it is: a mock of [the control] in [product], at [viewport], recorded in headless Chromium
by Playwright at about 25 fps and cropped to [what]. The red translucent dot is the recorder's
touch indicator, drawn while the pointer is down; it is not part of the mock.
Gestures, in order (times in timeline.tsv): tap; press and hold 1.5 s; slow drag 1.6 s; fast
flick 150 ms; interrupt (drag, reverse, release, tap again while it settles).
Rules in scope: 3 Continuous, 4 Physical, 6 Alive [paste them], and Fit: does it look like it
belongs to the product, judged against [screenshot of the real screen], [tokens file],
[component catalog]. Score scale: [paste "Score scale"].
Evidence: sheet-NN.png and gesture-NN.png (sheets.txt gives each one's window), report.txt,
timeline.tsv, and the mock's source, [mock.html].

[Same scoring paragraph and JSON reply as the capture prompt, with rules "continuous",
"physical", "alive" and "fit".]
```

## Merging the scores

Put both judges side by side; do not average them away.

```md
| Rule | opus | sol | Notes |
| --- | --- | --- | --- |
| Instant | 9 | 8 | |
| Attached | 5 | 6 | both: lens trails the finger by ~3 frames on the fast drag (sheet-03) |
| **Overall** | **6** | **6** | |
```

- Apply the thresholds in "Score scale" to each judge separately. A required null score
  leaves that check open. Never treat it as a pass or a zero.
- When the judges differ by 3 or more on a rule, open the frames they cite and say which one
  the evidence supports, without changing either score.
- A fix one judge proposes is a lead, not an instruction. Check it against the code first.
- When work goes back for another round, send both judges' notes. You may add what you see in
  the frames yourself (the cause the judges are circling, say), marked as your observation. That
  is diagnosis, not scoring: you still never give or change a score.
