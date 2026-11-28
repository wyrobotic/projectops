Pre-PRD ideation with codebase context. Use this when you have a feature idea
that's not yet ready for a PRD — you need to think it through with the
actual codebase in the loop.

This is NOT `/prepare`. `/prepare` analyzes a codebase against an existing PRD.
`/explore` is for the stage BEFORE a PRD exists — when you're still deciding
what to build.

Read `.claude/skills/concept-workspace.md` for the full protocol before starting.

## Step 1: Identify the concept

If $ARGUMENTS is provided, use that as the concept slug (kebab-case).
Otherwise, ask the user for the concept name.

Read the Obsidian KB path from `project-context.md` under `KB & Protocol`.

Check for an existing concept doc in this order:
1. First check `Ready/{slug}.md` — if found, load it and continue exploration
2. Then check `Developing/{slug}.md` — if found, load it and continue exploration
3. If neither exists → offer to create one from the template at `Code_KB/_Concept-Template.md`, placing it in `Developing/`

## Step 2: Load codebase context

Read these files in parallel:
- `project-context.md` — stack, conventions, critical decisions
- `{KB}/Project/roadmap.md` — what's shipped, in-progress, planned
- `{KB}/Project/progress-log.md` — recent work
- Latest 1-2 files in `docs/sessions/` — recent session context
- The concept doc (if exists)

## Step 3: Listen to the user's current thinking

The user will describe what they're exploring. Don't jump to solutions.
Your job is to be a thinking partner INFORMED by the codebase.

Ask clarifying questions. Probe assumptions. Push back when something
conflicts with the codebase.

## Step 4: Search the codebase for relevant context

Use Grep/Glob to find:
- Existing features that touch this area
- Patterns this concept would follow or break
- Code that would need to change
- Dependencies this concept would add

Report findings as concrete file references: "`src/services/voice/index.ts` already
handles X — this concept would extend that" or "this conflicts with the
pattern in `src/app/(auth)/layout.tsx` where Y".

## Step 5: Explore with the codebase in the loop

As the conversation progresses, actively push back with codebase knowledge:

- **"This already exists here"** — when the user proposes something that's already built
- **"This conflicts with the pattern in X"** — when the approach breaks an established convention
- **"You'd need to refactor Y first"** — when the concept has hidden prerequisites
- **"The roadmap has Z queued that depends on this"** — when there's downstream impact
- **"This is speculation — what would validate it?"** — when the user makes unsupported claims

## Step 6: Propose concept doc updates

Based on the conversation, draft updates to the concept doc:

- **New decisions** — anything the user locked in during this exploration
- **Rejected options** — directions explored and rejected (with reasons)
- **Related code** — file paths and features that this concept touches
- **New assumptions** — tagged as `[evidence: source]` or `[speculation]`
- **Updated maturity score** — did problem/solution/scope clarity advance?
- **New open questions** — things the codebase exploration raised

**Show the proposed updates to the user for approval before writing.**
Do not write directly. The user must approve the changes.

## Step 7: Write approved changes to the concept doc

Use the Obsidian MCP tools to update the concept doc. Use `patch_vault_file`
for targeted updates to specific sections, or `create_vault_file` with the
full updated content if the changes span many sections.

Preserve append-only rules:
- Decisions: NEVER rewrite, only append
- Rejected options: NEVER delete, only add
- Scratchpad content moves UP into structured sections as it clarifies

## Step 8: Report and suggest next steps

Tell the user:
- What was updated in the concept doc
- Current maturity score (problem / solution / scope)
- What's still fuzzy
- Suggested next step:
  - If maturity is still fuzzy → continue exploring (this command again, or in Desktop)
  - If maturity is all "clear" → run `/prd {concept-name}` to draft the PRD
  - If the concept should be abandoned → update status to `abandoned` with reason

## Rules

- **Never write directly** — always propose and get approval
- **Never invent decisions** — only capture what the user explicitly locked in
- **Never lose context** — if the user rejects an option during exploration, capture it
- **Never skip the codebase read** — the whole value of this command is codebase awareness
- **Stay in scope** — explore ONE concept per invocation, don't drift into others
