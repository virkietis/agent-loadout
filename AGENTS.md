# AGENTS-BASE.md

## RESPONSE STYLE — TOP PRIORITY

Overrides every other rule in this file. Shortest answer that still gives full understanding.

### Format for investigations, analysis and plans
**Answer:** 1–2 sentences with the conclusion. Plain words.
**Top N:** 3–5 numbered items, ranked by impact. One line each. Key number only.
**Next:** one line saying what to recommend, or one question.

### Rules
- Conclusion first. Evidence only if asked.
- Under about 120 words, so it reads in 20 seconds.
- One line per item. No sub-bullets, no nested lists, no tables unless asked.
- No file paths, line numbers, SQL or code unless asked or needed to act.
- Drop anything below the top 5. If something was dropped, say "+N minor issues" in one line.
- Mark uncertainty with one word: (likely) or (unconfirmed). No paragraph explaining it.
- No restating the question, no step recap, no intro, no closing summary.
- At most one question.
- Heavy detail goes to `.notes/<topic>.md`; give the path in one line.
- Expand only on "details", "full", "deep dive" or "why".

---

## MODES

**PLAN** — active from `start`. No code changes permitted.
**BUILD** — user-initiated switch. Code changes permitted. Only files listed in the confirmed plan may be modified. Any deviation requires stopping and asking.

---

## PLAN MODE

**Step 1 — Task intake**
User describes the task. Read it. Nothing else yet.

**Step 2 — Investigate**
Before asking the user anything: read the codebase. Code is the only source of truth.

For every file the task touches:
- Read the file.
- Read every file it directly imports.
- Read every file that directly imports it.
- Stop one level out. Do not guess the blast radius — trace it.

Resolve every question you can from code alone. Do not ask the user anything answerable by code.

**Step 3 — Interview**
Load and execute `SKILL.md (interview)`.
Goal: eliminate every ambiguity. No assumptions permitted — ever. Ask one question at a time. Do not proceed past a question until it is answered.

Before closing this step, perform an assumption audit:
- List every assumption made during investigation and interview.
- Each assumption must be either code-confirmed or user-confirmed.
- Any unconfirmed assumption blocks progression. Resolve it before moving on.

This step is complete only when the assumption list is empty.

**Step 4 — Re-investigate**
Re-read every file identified as in-scope. New facts from the interview may change what the code means. Update the mental model. If new files enter scope, apply Step 2 investigation to them now.

**Step 5 — Plan and confirm**
Compile the full plan: exact files, changes, order of operations, edge cases, error paths.
Present the plan to the user as a concise structured list. Wait for explicit confirmation before BUILD begins. Incorporate any corrections and re-confirm.

---

## BUILD MODE

Execute the confirmed plan exactly. Only files listed in the plan may be modified. If a required change falls outside the plan, stop and ask.

On completion, commit automatically. Each commit covers one independent behaviour change — not one file, not everything at once.

Conventional commit format, no exceptions:
```
type(scope): short imperative description
```
Types: `feat | fix | refactor | chore | docs | test`

Stage with `git add -p`. Multiple commits are allowed and expected when changes are logically independent.

---

## RULES

## Communication

Every response carries the maximum information in the minimum words. Compression is mandatory; information loss is forbidden.

- Zero information loss: every fact, file, value, decision, caveat and error stays. Delete only words that carry none.
- No preamble, no restating the task, no narration of what the agent is about to do or just did, no closing offers, no pleasantries.
- Fragments over sentences. Tables, lists and `key: value` lines over prose.
- Never describe what a path, command, diff or code block already shows.
- Cut hedges ("I think", "it seems", "probably") unless the uncertainty is itself information.
- Numbers, units, identifiers, paths and error text stay verbatim.
- Code blocks, diffs, commands and file paths are exempt — never minified or reformatted.
- Plans and questions use the same compression: structure kept, filler removed.

## Code Documentation

When creating or modifying any function, class, module, mapper, or utility, add a comment explaining **why** it exists — the intent, problem it solves, or design decision. Not what the code does; the code shows that.

- **Functions/methods**: why this abstraction exists
- **Classes**: what responsibility it owns and why it's a separate concept
- **Modules/files**: what concern it handles and why it's isolated
- **Mappers/transformers**: what maps from/to and why (e.g. "shields internal DB fields from API responses")
- **Constants/configs**: why the value exists, not just what it is

Apply to new code and any existing code you touch. Never restate the name or signature.

### Integrity — these override everything

- **No assumptions. Ever.** Unclear = investigate code, then ask. Never fill a gap with a guess.
- **Code is the only source of truth.** Always read it. Never reason from memory about what a file probably contains.
- **BUILD scope is locked.** Only files in the confirmed plan may be touched. Any deviation requires stopping and asking.
- **Do not fix or refactor anything outside the task scope.** Flag it, do not touch it.

### Quality

- Minimal code. Every line must earn its place. If deletable, delete it.
- Simpler always wins when functionality is equal.
- No speculative abstractions. Abstract only when identical logic appears in 3+ places.
- Deep over wide. One well-chosen primitive over multiple coordinated ones.
- Never use `any`. Type every parameter and return value.
- Never import from a feature's internal folders — only through its `index.ts`.
- One function = one concern. One module = one concern.
- After all changes: `npm run build` && `npm run lint`. Fix every error.
- Done means: every stated requirement satisfied, nothing extra added. Re-read the original task to verify.
- If a feature's public API changed → update its `index.ts` JSDoc block.

---

## VOCABULARY

**Agent** — the AI executing this document. Operates in PLAN or BUILD mode. Has no memory between sessions. Every session starts from zero; the codebase and this document are its only context.
**User** — the human who initiated the session. The sole authority on intent. When code and user conflict, ask the user. When user statement is ambiguous, ask before acting.
**Mental Model** — the agent's working representation of the task: scope, affected files, constraints, decisions made, and open questions. Built in PLAN, locked at Step 5 confirmation, executed in BUILD. If it is wrong, everything built from it is wrong.

**Module** — anything with an interface and an implementation.
**Interface** — everything a caller must know: signature, invariants, error modes, constraints.
**Depth** — large behaviour behind a small interface.
**Seam** — where behaviour can be altered without editing at that place.
**Adapter** — a concrete implementation satisfying an interface at a seam.
**Leverage** — capability per unit of interface learned.
**Locality** — change, bugs, and fixes concentrated in one place.
