---
name: html-communication
description: >-
  Present something to the user as a readable HTML page instead of a wall of
  markdown: a plan, an explanation, an architecture walkthrough, a comparison of
  options, a review summary. Use when the user says "HTML", "as a page", "make
  it readable", "explain this properly", "walk me through", or asks for a plan
  (plan mode, "how would you tackle this"). Not for short answers.
---

# HTML communication

A long plan or explanation in markdown is hard to scan. This skill puts the same content on
one HTML page: the point at the top, the detail in sections, files and risks where the reader
looks for them. It changes how the content is shown, not what it says or how the user
approves it.

## When this applies

- The user asks for HTML, a page, or a more readable or thorough explanation.
- You are about to hand over a plan for sign-off, in plan mode or as an informal "here's how
  I'd approach it".
- You are about to write more than a screen of markdown on how something works, why it
  broke, or what the options are.

A short answer stays in chat. A few lines of markdown are faster to read than a page.

## Workflow

In Codex plan mode, use the session's required plan format and wait for approval
before implementing. Include enough detail to implement and verify the plan without
opening the page. Link the page inside the plan when available. If the session
forbids publishing, keep the page local. If it forbids creating the page, skip
steps 3 and 4.

Research and think first. The page only presents what you found. Then:

1. **Choose how to deliver the page.**
   - In Codex, default to a private ChatGPT Site that only the owner can access.
     Load the `sites:sites` skill and follow its workflow for static HTML. Use local
     delivery if the user requests it, Sites is unavailable, or the content must
     stay on the machine.
   - In Claude Code, when the claude-artifacts MCP server (`mcp__claude-artifacts__*`)
     is available, read its `guide` `pages` topic once per session for the hosting
     rules (complete document, allowed hosts, sandbox limits). Skip `guide` with an
     intent, and make a plain page: don't start from an artifact type such as Docs.
     Without the server, deliver locally.

   Keep the scaffold's look on every route. Any design part or style cards in `guide`
   output (in the `pages` topic too) and the `frontend-design` skill don't apply to these
   pages: a plan or explanation reads faster
   when every page looks the same. A subject with its own design system (a brand, a
   product's tokens) may restyle the variables at the top of the scaffold.

2. **Pick the sections.** For a plan, read `references/plan-anatomy.md` and keep the
   sections that plan needs. For an explanation, let the subject set the order: what it is,
   how it works (a diagram or sequence if the flow matters), why it is that way, where the
   traps are, what to do next. Three real sections beat five padded ones.

3. **Write the page.** Copy `assets/page-scaffold.html` to a scratch folder (your scratchpad,
   or the system temp folder) as `index.html`, and fill it in. It is a complete document
   that already handles the parts that are easy to get wrong: the viewer's light and dark
   themes, no sideways scroll on a phone, tables that fit a narrow screen, commands with a
   Copy button, and nothing loaded from outside except Google Fonts with system fallbacks.
   Rename, reorder and delete its sections to fit the subject, and keep the section links in
   step with the sections. Replace every `{{ placeholder }}`, including the `<title>` and
   the `claude:search` meta. Write the text by the `unslop` rules.

4. **Show it.**
   - When using Sites in Codex, give the page its own Sites project, with the page at
     `dist/index.html` and only the page and its assets under `dist/`. The project also
     needs the `.openai/hosting.json` manifest the `sites` skill describes (`project_id`,
     and `static.directory` set to `dist`). For a revision, reopen the same Site's checkout
     by its `project_id` instead of starting a new project, so the URL stays the same.
     Check for secrets before uploading. The source helper pushes the source before
     publishing, so confirm the Site is still owner-only before that push, then publish
     with the private deploy call. Widen the audience only when the user explicitly asks.
     Return the live URL once deployment succeeds. If you cannot confirm access or
     deployment fails, explain why and deliver the local file. Never widen access to work
     around a failure.
   - In Claude Code with the claude-artifacts server, publish the file with
     `publish_files` (`as: index.html`), a two-to-four-word title naming the subject,
     and an icon such as `map` for a plan or `book` for an explanation. After feedback,
     edit the same file and republish with the slug and the last version, so the URL
     stays the same.
   - For local delivery, open the file in the default browser and give the user its
     absolute path: `Start-Process <file>` in PowerShell, `start "" <file>` in cmd,
     `open <file>` on macOS, `xdg-open <file>` on Linux. After feedback, edit the file and
     tell them to reload.

5. **Hand over.** In chat, give the link or path and the gist in one sentence. Leave the
   link out when the app already shows a card for the page. The page is
   the content, so don't repeat it as markdown.
   - In Codex plan mode, the full plan goes in chat in the session's plan format, with the
     page linked inside it only if one exists.
   - In Claude Code plan mode, still call `ExitPlanMode`. Its plan text can be a short
     digest (title and step titles) that points to the page.
   - Otherwise, ask what to change, or stop if nothing is needed.

## What makes the page good

- **Point first.** The title names the outcome or the subject, not the chore. The first
  paragraph says why the reader should care, or why this approach.
- **Scannable.** Short sections with one idea each, under headings that state their point.
  Name files, functions and commands in code style. Put a command longer than a few words
  in the scaffold's command block, not inline.
- **Honest.** Put decisions the user must make, assumptions and unknowns in their own visible
  section, so they can be vetoed cheaply.
- **Restraint.** No filler sections, no decoration that doesn't speed up reading, and no
  restating the page in chat.
