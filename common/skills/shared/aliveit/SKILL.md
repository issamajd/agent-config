---
name: aliveit
description: >-
  Make a UI interaction look alive with glass, stretch or magnification that
  responds to touch. Use for /aliveit, $aliveit or a control that looks flat,
  static, lifeless or not premium. Check native controls first. Show playable
  mocks that both judges score at least 8/10, then build the user's pick.
  For lag and jank alone, use smoothit.
---

# aliveit

The user named an interaction that looks flat. Give it a physical, material response to the
finger. Read [motion.md](../smoothit/motion.md) first. It covers all six rules, the score
scale, capture and how to run the mock authors and judges in each tool. Resolve the recorder
and report scripts relative to that file.

When the user asked for `smoothit` as well, this skill's mocks come first: pick the look, then
make it smooth.

Opus creates the mocks. Leave scoring to the two independent judges. Wait for the user's
pick before changing the real component on the custom path.

## 1. Pin down the interaction, and check for a native control

Name the screen, the control and the gestures in one line, and find the code that draws it.

Then ask whether the platform already ships this behaviour: the iOS 26+ system tab bar (in Expo,
`expo-router/unstable-native-tabs`), native sheets, native navigation transitions. If it does,
capture the native control and have both judges score it like any capture. Then put the choice
to the user before any mock, with those scores and which parts of the product's look or
custom behavior the native control would lose. Mocks are only for the custom
path. If the user already chose, skip the question.

## 2. Capture, score and diagnose

Capture the current interaction as `motion.md` describes and have both judges score rules 1
to 6. This is the baseline.

For every one of rules 1 to 5 under 8, find the cause in code with
[smoothit's diagnosis list](../smoothit/SKILL.md#4-diagnose), but change nothing.
A flat control usually fails 2, 3 and 4 because it has no
gesture at all, and the new effect replaces its motion anyway, so the diagnosis goes into the
mock brief and the build instead of into a fix now.

## 3. Mocks

Define three distinct directions. Assign each Opus author a separate output folder and
launch all three in parallel as described in `motion.md`. Each author needs the following.

- The interaction, the baseline sheets, the judges' notes on rule 6 and the diagnosis.
- The definition from `motion.md`, including the rule that everything rests when idle.
- The project's design system: its tokens and component catalog when it has one. The mock must
  look like the product, not like a demo of an effect. Without one, the user's standing visual
  constraints apply.
- What sits behind the control: a screenshot of the real screen it lives on, used as the mock's
  backdrop. Glass reads differently over a near-white screen than over a photo; judge it where
  it will live.
- The format: one self-contained HTML file at the size the control is seen at (a phone viewport
  for mobile), driven by real pointer events, springs rather than CSS durations, touch targets
  marked `data-target` in order. When the real screen has a constraint the effect must cover,
  such as the time the next screen takes to build, the mock takes a control for it. With it: one line on the gestures that show it off, and a
  native build note (how the build would do the same on the platform, such as a Skia shader for
  a lens). HTML fakes refraction with tricks the build will not use; the note keeps a mock from
  passing on something the build cannot make.

Then judge them:

1. Record every mock with `record-mock.mjs` and run `motion-report.sh` on each, cropped to the
   control, with the timeline (see `motion.md`).
2. Run both judges on each mock with the mock prompt from `motion.md`: rules 3, 4 and 6 plus fit,
   with the real screen's screenshot, the tokens and the catalog as the fit reference, and the
   mock's HTML as its source.
3. A mock with an overall under 8 from either judge goes back to the Opus author who made it,
   with both judges' notes and any observation of your own from the frames (send to the same
   agent so it keeps its context). Record the revision, run the pre-check from `motion.md`, and
   judge it with a fresh packet only once it passes. At most
   three rounds per mock.

**The user only ever sees mocks with an overall of 8 or higher from both judges.** Publish
those with the `html-communication` skill: each mock live and playable, its gestures, and both
judges' tables. A mock that missed may be named with its best scores and what kept it under 8,
never shown playable. Then stop and wait for a pick.

Follow `html-communication` for delivery. For a local handoff, put the page and playable
mocks in one folder and give the user the path.

If no mock passes after three rounds, do not show any of them. Tell the user none passed, give
each one's best scores and what kept it under 8, and ask whether to try new directions.

## 4. Build the pick

Build it in the real component, on the UI thread, following the mock's native build note and
fixing everything step 2's diagnosis found. Extend the design system's primitive rather than
forking a one-off when the effect belongs to a shared control. Run the project's lint,
typecheck and tests.

## 5. Capture and score the build

Same gestures, on the simulator, and on the phone for rule 5. Run the pre-check from `motion.md`
on every capture, then both judges on all six rules once it passes. Done
means 8 or higher on every rule and overall with **both** judges. A build that loses smoothness
to the effect is not done: fix it with `smoothit`'s diagnosis. At most three rounds, then
report what still falls short.

## 6. Report

- The baseline and final tables, both judges' columns, one line per rule.
- Which mock was built and what changed, with `file:line` references.
- The before and after recordings.
- Anything the simulator could not prove (rule 5) and what the user should check on the phone.
