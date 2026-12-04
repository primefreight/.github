<!--
  WRITING GUIDE FOR THIS PR DESCRIPTION (for people and AI sessions): follow the
  "show-me" skill below, word for word. It is the full skill, copied as is.
  Inside these comments every Mermaid arrow (two dashes and a greater-than sign) is
  written as "--\>" so it does not close the comment early. Read "--\>" as the arrow,
  and write it as the plain arrow in the real PR text.

==================== show-me skill (SKILL.md) ====================

---
name: show-me
description: Help the user understand the current topic visually with concise diagrams, code-shape sketches, and focused HTML artifacts.
disable-model-invocation: true
---

Help the user understand the current topic of conversation visually. Skip the preamble and keep prose brief. Pick the smallest view that makes the key point clear.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```tsx
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Show component interaction, control flow, or data flow with Mermaid:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon--\>>UI: stream result
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the user needs a copyable target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1)
  return `use the ${skillName} skill`
}
```

- For a visual UI, layout, state comparison, or concept too dense for Mermaid, write one focused HTML file — a diagram, an infographic, or a short slide deck, whichever fits the point. Match the product's colors, type, spacing, and components; use real labels and data; support desktop and mobile. Then open it for the user:

```
Bash(open path/to/show-me-{description}.html)
```

### guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries needed to answer the user's current question or the options to resolve the current discussion point.

You may use one of these, you may use several, it is unlikely you will use all of them. Use your judgement and don't overwhelm the user.

==================== end of the show-me skill ====================

  Then fill the sections below and delete any section that does not apply. Every PR
  needs "## Key functions": the entry points, the exit points, a call tree of the happy
  path, and a table of each function with its inputs, its outputs and a link pinned
  to the commit. These comments do not show in the rendered PR.
-->

## What this PR does

<!-- One or two sentences: what changes, for whom. Then one visual. -->

```diff
- what it did before
+ what it does now
```

<!-- Or, when the point is who calls whom:

```mermaid
flowchart LR
  A["caller"] --\> B["this change"] --\> C["where it lands"]
```
-->

## What changed

<!-- Only the files that matter, one comment each. -->

```text
src/
├── area/file.ts          # what it now does
└── area/file.test.ts     # what it proves
```

## Key functions

**Entry points:** <!-- where the happy path starts: a route, a CLI command, a job, a UI action, terraform apply -->
**Exit points:** <!-- where it ends: a database write, an API call, a screen, an event, an env var on a revision -->

```text
entryFunction
  firstStep                 what it decides
    helper                  what it returns
  secondStep                → the exit point
```

<!-- One row per function on the happy path, in call order. Pin each link to the commit:
     [`file.ts:123`](https://github.com/<org>/<repo>/blob/<full sha>/<path>#L123) -->

| # | Function | In | Out |
|---|---|---|---|
| 1 | `functionName` [`file.ts:1`](https://github.com/ORG/REPO/blob/SHA/path/file.ts#L1) | what it takes | what it returns or writes |

## Tests

```text
<runner>   <scope>       <n> files, <n> tests pass
<types>    <config>      clean
```

## Not in this PR

- <!-- what is left out on purpose, and where it goes next -->

## Rollback

<!-- How to undo it, when it is more than a revert. -->
