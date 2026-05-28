---
name: feature
description: Work on a specific feature
argument-hint: load|discuss|start|review|explain|complete
---

## Context

Read the current feature from @.context/current-feature.md

## File structure

current-feature.md has these sections:

- `# Current Feature`: H1 heading with feature name when active
- `## Status`: Not Started | In Progress | Complete
- `## Goals`: Bullet points of what success looks like
- `## Notes`: Additional context, constraints or details from spec
- `## Recent History`: Thin index of the last 5 completed features — one bullet each, max ~120 chars. Format: `- **<Feature Name>** — <YYYY-MM-DD> — <≤80-char summary fragment>`. Full prose lives in `.context/feature-history.md`; this section exists only so the index is in-context whenever current-feature.md is read.

## Task

Execute the requested action: $ARGUMENTS

---

### If action is "load":

1. Check $ARGUMENTS (after "load"):

- If it looks like a filename (single word, no spaces): Look for `.context/features/{name}.md`
- If it's multiple words: Use as inline feature description, create a [GENERATED_FEATURENAME].md file and generate goals.
- If empty: Error - "load" requires a spec filename or feature description

2. Update current-feature.md:

- Update H1 heading to include feature name (e.g. `# Current Feature: Add Navbar`)
- Write goals as bullet points under ## Goals
- Write any additional notes/context under ## Notes
- Set Status to "Not Started"
- Leave the `## Recent History` section untouched — it's the running index of past features, not part of the current feature.

3. Confirm spec loaded and show the feature summary

### If action is "discuss":

1. Read current-feature.md - verify Goals are populated
2. If empty, error: "Run /feature load first"
3. Check for completeness of specs
4. Ask for missing input
5. If there is more than one way to implement, offer options and explain pros/cons
6. Update [GENERATED_FEATURENAME].md and current-feature.md with additional/changed specs

### If action is "start":

1. Read current-feature.md - verify Goals are populated
2. If empty, error: "Run /feature load first"
3. Set Status to "In Progress"
4. Create and checkout the feature branch (derive name from H1 heading)
5. List the goals, then implement them one by one
6. If there are multiple independent goals inside a feature, make a commit for each goal
7. For any API changes (new routes, socket events, schema changes, or business logic): update or create tests under `apps/api/src/**/__tests__/`.
8. Before marking implementation done, run on each affected workspace:
   - `pnpm --filter <pkg> lint` — style + import-rule checks
   - `pnpm --filter <pkg> build` — TypeScript errors in source code (the API tsconfig excludes test files, so pure-TS errors in test-only code won't surface here — vitest transpiles tests without typechecking by default)
   - `pnpm --filter <pkg> test` — behavioral tests
   
   Fix all failures before committing.

### If action is "review":

1. Read current-feature.md to understand the goals
2. Review all code changes made for this feature
3. Check for:
   - ✅ Goals met
   - ❌ Goals missing or incomplete
   - ⚠️ Code quality issues or bugs
   - 🚨 Scope creep (code beyond goals)
4. Final verdict: Ready to complete or needs changes

### If action is "explain":

1. Read current-feature.md to understand what should have been implemented
2. Run `git diff main --name-only` to get list of files changed
3. For each file created or modified:
   - Show the file path
   - Give a 1-2 sentence explanation of what it does / what changed
   - Highlight any key functions, components or patterns used
4. End with a brief summary of how the pieces fit together

Output format:

---

## File changed

**path/to/file.ts** (new)
Brief explanation of what this file does and why it was added.

**path/to/other.ts** (modified)
What changed and why.

## How it all connects

Brief summary of the data/control flow between these files.

---

## If action is "complete":

1. Run a final review: on each affected workspace, verify `pnpm --filter <pkg> lint`, `pnpm --filter <pkg> build`, and `pnpm --filter <pkg> test` all pass. Fix anything that drifted in during iteration before proceeding.
2. Update `.context/feature-history.md` (append only): full prose entry with this structure:
   - `# Feature History`: H1 heading (already present — do not duplicate)
   - `## [Feature name] — completed YYYY-MM-DD`: prepend at the top so newest is first
   - `### What has been done`: multi-paragraph summary of what shipped
   - `### Notable decisions / known gaps`: bullets for non-obvious calls and deferred work
3. Update `.context/current-feature.md`:
   - Reset H1 to `# Current Feature: _(none)_`, Status to `Complete`, Goals/Notes to the placeholder text.
   - Prepend a one-liner to the `## Recent History` section in this exact format: `- **<Feature Name>** — <YYYY-MM-DD> — <≤80-char summary fragment>`.
     - Write the summary as a single fragment, not a sentence — lead with the verb or the artifact (e.g. `email/password endpoints + JWT access + DB-backed rotating refresh tokens`).
     - Skip filler words ("we added", "this feature implements"). The reader knows it's a completed feature.
     - Trim the section to the last 5 entries; drop the oldest if needed.
4. Stage all changes including the feature base file in ./context/features, regardless if generated by you or manually edited by me.
5. Commit with a descriptive message based on the feature
6. Push the branch to origin
