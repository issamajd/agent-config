# Plan anatomy

Read this when choosing the sections of a plan page. A good plan page can be skimmed in 30
seconds and understood in two minutes. Start from the core sections, add an optional one when
it carries information, and cut any section you would have to pad. An empty "Risks" is worse
than no "Risks".

`assets/page-scaffold.html` lays these sections out in this order. Each `<h2>` there is a
placeholder: replace it with a heading that states the section's point, such as "Parse once,
cache per request" in place of "Approach". The section links under the header list every
section; add or remove a link with its section.

## Header (always)

- **Title.** The outcome, not the task verb. "Real-time log tail with backpressure" beats
  "Implement log tailing". It should read like a good PR title. Put a flag or path in the
  title in `<code>`, so it doesn't break at a hyphen.
- **Lede.** One or two sentences: what we're building and why this approach.
- **Decision needed.** If the plan can't go ahead without an answer from the user, say so
  here in one line and point to the risks section. Delete it otherwise.
- **Key figures.** Scope (small, medium or large), files touched, rough effort. Keep every
  value honest.
- **Steps at a glance.** The step titles, shortened, as a row of numbered chips. This is the
  header's one graphic and the only step count, so don't add a "Steps: 4" figure.

## Core sections (include by default)

1. **Overview.** What exists today, what should exist after, and why this approach and not
   the obvious alternative. Make the reasoning explicit here; this is where a plan earns
   trust.
2. **Steps.** Ordered, each an imperative title and a short body naming the files and
   functions it touches and any decision built into it. For larger plans, group steps under
   two to four phases (such as foundation, wiring, hardening). When a step had a real
   alternative, name it in a clause: "a ring buffer, not a channel, to cap memory".
3. **Files affected.** A table of path, change (new, edit or delete) and one phrase on what
   and why. It shows the scope of the change at a glance.
4. **Testing and verification.** The command to run, the test to add, the behavior to
   observe, the regressions to check. A plan without this reads as unfinished.
5. **Risks and open questions.** Real tradeoffs, assumptions, and choices the user must make
   before you start. Put every real decision here, not inside a step.

## Optional sections

- **Prerequisites and assumptions.** What must already be true, or what changes the plan if
  it turns out wrong. Include it when the plan depends on state that isn't obvious.
- **Out of scope.** One or two lines on what you are not doing this time, when the reader
  might expect it.
- **Success criteria.** A short checklist of statements that can be checked. Worth it for
  large or fuzzy work; skip it when the steps already make "done" obvious.

## Never

- Don't invent content to fill a section. Cut the section.
- Don't hide a decision the user should make inside a step.
- Don't restate the plan in chat. The page is the plan; the chat message points to it.
  The exception is Codex plan mode, where the full plan goes in chat (see SKILL.md).

## Match effort to the plan

- **Trivial change** (one file, obvious): no page. A few lines in chat.
- **Ordinary feature or fix:** header and the five core sections. The common case.
- **Large or unclear work:** add phases, prerequisites, out of scope and success criteria.
  The page is a decision document.
