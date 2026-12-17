---
name: tech-debt-audit
description: Whole-repository tech debt audit that writes TECH_DEBT_AUDIT.md, with file-cited findings across ten dimensions, severity and effort, compared against the previous audit when one is available. Use when the user asks for a tech debt audit, a codebase health check or a code quality assessment of a whole repository, or when a scheduled audit asks for one. Not for reviewing a diff, and not for choosing deepening candidates (that is improve-codebase-architecture).
---

# Tech Debt Audit

A deliberate, opinionated audit of a whole codebase. It writes `TECH_DEBT_AUDIT.md` in the repository root, with a finding for every concrete problem, each cited to `file:line`.

It complements improve-codebase-architecture rather than repeating it. That skill asks one question, where a module could be deeper, and leaves the decision to a person. This one sweeps ten dimensions line by line, most of which the architecture review never looks at (security, dependencies, error handling, documentation drift, test debt), and produces findings small enough to fix one commit at a time.

## Operating principles

Find what is actually wrong. Not diplomatic, not surface-only. Do not pattern-match to generic best practices without grounding in this repository. No sycophancy and no "overall the codebase is well-structured" filler.

Cite `file:line` for every concrete finding; "the code generally..." does not count. Read code before judging it: a pattern that looks wrong in isolation may be carrying weight, and the reason may be written down somewhere (a comment, a test, an ADR).

## Phase 0: Mode, scope and baseline

- **Mode.** CI mode applies when `CI=true` or `GITHUB_ACTIONS=true`, or when the prompt asks for a CI artifact. In CI mode nobody can answer a question: every question goes into the Open questions section, nothing is committed, and stdout gets a short summary (the report path, counts by severity and status, the Top 5 IDs). Otherwise, publish progress the way the session allows (see Phase 1).
- **Scope.** If the user or the prompt names a subtree (`/tech-debt-audit src/payments`), audit only that subtree.
- **Baseline.** If `TECH_DEBT_AUDIT.md` already exists in the repository root, it is the previous audit: read it before anything else. A scheduled workflow places the last run's file there without committing it, so its presence does not mean it is current. Note its date and commit, then follow the repeat-run rules in Phase 3. With no baseline, the header says so.
- **Architecture review.** If `ARCHITECTURE_AUDIT.md` exists (a scheduled run usually writes it just before this audit), read its **Fine as is** section. Those are modules a deliberate architecture review decided to leave alone.

## Phase 1: Orient

Do not skip this. Forming opinions before understanding the system produces bad audits.

1. Read the README, the package manifests (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `*.vcxproj`/`*.sln`, `CMakeLists.txt`), and the recorded decisions: `docs/adr/`, any `ARCHITECTURE` file, lists of failure modes that must not return, the domain glossary (`CONTEXT.md` or `GLOSSARY.md`). Also read the agent instructions: `CLAUDE.md` and `AGENTS.md` at any depth, `.claude/CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`, `.cursor/rules/`. Every session that works here follows them, and dimension 9 audits them like any other document.
2. Map the directory structure and identify the major modules.
3. Run `git log --oneline -200` and `git log --stat --since="6 months ago"` to see what is actually changing and where churn concentrates. With a baseline, also run `git log --stat <baseline commit>..HEAD`.
4. Identify entry points, hot paths and cold corners.
5. List the 20 largest files by line count and the 20 files most often modified in the last 6 months. The intersection is where debt usually hides.
6. Publish a plan so progress through the phases is visible: the session's task-list tool when there is one, otherwise a short checklist in the response.

Write a one-to-two-paragraph mental model of the architecture before going on. If it contradicts the README, flag that; it is itself a finding.

## Phase 2: Audit across these dimensions

Use `rg`, `ast-grep` and the stack's own tools ([STACK-TOOLS.md](STACK-TOOLS.md)) to find concrete examples. Cite `path/to/file.ext:LINE` for every finding.

1. **Architectural decay**: circular dependencies, layering violations, god files (>500 LOC) and god functions, duplicated logic across 3+ sites where an abstraction should exist, abstractions that exist but nobody uses, dead code (unused exports, unreachable branches, stale commented-out blocks). Where `ARCHITECTURE_AUDIT.md`'s Fine as is names a module, do not recommend splitting or merging it. If you disagree with that call, put the disagreement and your evidence under Open questions instead.
2. **Consistency rot**: several ways of doing the same thing (HTTP clients, error handling, logging, config loading, validation, date handling), naming drift, folder structure that no longer reflects what the code does.
3. **Type and contract debt**: `any`, `as any`, `# type: ignore`, `void*` and untyped integers carrying several meanings, loose dicts, untyped API boundaries, missing validation at trust boundaries (including data a third-party plugin, library or service hands back).
4. **Test debt**: coverage gaps on critical paths (run coverage when it is available), tests that assert implementation rather than behaviour, tests that assert a call succeeded instead of what it achieved, skipped or flaky tests, high-churn files with no tests.
5. **Dependency and config debt**: known vulnerabilities, unused or duplicate dependencies, unpinned versions where reproducibility matters, environment variables referenced but not documented or defaulted inconsistently.
6. **Performance and resource hygiene**: N+1 queries, synchronous work on asynchronous or realtime paths, blocking I/O or allocation on hot paths, handles, listeners and threads that are never released.
7. **Error handling and observability**: swallowed exceptions, blanket catches, errors logged but not handled, several unrelated failures reported as one, inconsistent error shapes across modules, missing structured logs on critical paths.
8. **Security hygiene**: hardcoded secrets, string-built SQL or shell commands, missing input validation at trust boundaries, permissive auth or CORS, weak crypto, memory-safety hazards in native code (use after free, unchecked lengths, uninitialised reads).
9. **Documentation drift**: text that people and agents take as true and that no longer matches the repository, in four kinds of text.
   - **Documents**: README and `docs/` claims that do not match reality (a feature, command or file that is not there, work described as planned that is done, a status page that sends readers to an outdated page as the current one), broken links between the repository's own documents, a procedure kept in two places that now differ, public APIs without documentation, and deliberate oddities whose reason is written nowhere (see the Looks bad but is fine rules).
   - **Stale comments**: comments that contradict the code next to them, name a function, file, flag or setting that no longer exists, keep a TODO for work that is done, or cite something a reader cannot look up (an audit ID that is in no report, a run's item number such as `A-3` in place of the finding's ID, a decision record the repository no longer has). A comment that cites a superseded ADR to explain why older behaviour is kept is not stale.
   - **Narration comments**: comments about the edit instead of the code: its history ("moved from", "now", "previously", "changed to", "fixed"), the author's process ("first we", "let's"), or a reviewer or the user ("as requested", "per review"). That content belongs in the commit message. A comment that says why the code is as it is (an invariant, a constraint, a rejected alternative, a citation of an ADR, a test or an audit finding, as `tdd` and `resolve-audit` ask for) is not narration, even when it mentions a past event. Text searches find few of these, so judge the comments in the files you read.
   - **Agent instructions** (the files Phase 1 lists): an instruction that names a path, script, workflow or command the repository itself should have and does not, one that the code or the CI contradicts, two instructions that contradict each other, wording that only makes sense in the session that wrote it (a handoff, "latest", "this time", "the current task"), and one rule kept in two instruction files that have started to differ. Tools, skills and plugins installed outside the repository are not missing just because the checkout lacks them, and an instruction in a subfolder that overrides a root rule for its own subtree does not contradict it. Recommend restating session-only wording as a standing rule without changing what it asks. Committed agent working records (progress logs, plans, session evidence) are a finding only when one presents itself as current and is not; whether to keep such an archive is an Open question.

   Agent instructions record the maintainer's decisions, so the audit reports drift in them but does not settle it. For two instructions that contradict each other, cite both `file:line`s in the finding and ask under Open questions which one stands. Never recommend deleting a directive because it is old.

   Report stale and narration comments by pattern and module: one finding with the count and up to five `file:line` examples, not one finding per comment. An agent instruction that sends every session the wrong way (a missing command, a rule the CI contradicts, two rules that conflict) is at least Medium severity; a narration comment is Low.
10. **Excess code**: more code than today's job needs, or older code than the toolchain needs, in four kinds. The reference is the simplest code that does what the current callers need, not the number of patterns applied or avoided. Generated and vendored code is out of scope for this dimension: do not report it, and keep the modernisation checks off those directories.
    - **Over-split cases**: edge cases and exceptions handled one by one where one path covers them. Branches per input shape that all end in the same result, a special case the general path already handles (an empty-collection check before a loop that already gives the right answer for an empty collection), a check for a value the types already exclude, one `catch` per exception type where every handler does the same thing. Each extra branch is one more place a later fix can miss. A finding must show, from the code or a test, that the branches end in the same effect or that the general path already produces it. Leave alone validation at a trust boundary (dimensions 3 and 8), a defence against third-party code whose comment cites a test or an audit finding, and failures a caller has to tell apart (dimension 7 counts several unrelated failures reported as one as debt). A fast path also produces what the general path would, only sooner: with its reason or measurement written at the site it goes under Looks bad but is fine, and without one it is the Documentation drift finding that section's rules describe.
    - **Fallback ceremony**: the same scaffolding around a fallback, repeated. A fallback itself is usually right, so never recommend removing one because it is a fallback. The finding is the same try, catch, log, default and return copied at three or more call sites (the count dimension 1 uses for duplication, so two similar sites never become a new helper), or a chain of steps that a language construct already does in one (`value_or`, `??`, `unwrap_or_else`, `dict.get`, `getOrDefault`). Recommend stating the fallback once: one helper or construct that takes the primary path, the fallback and what to log. A fallback that hides a failure (no log, no signal, a default that masks corrupt input) is a dimension 7 finding instead. Report repeated fallback scaffolding here and not again as dimension 1's duplicated logic.
    - **Speculative generality**: structure built for a more general problem than the code has. A factory, builder, registry, strategy or dependency-injection container that only ever produces one thing, an interface or abstract class with one implementation, a wrapper that only forwards, options and parameters every caller leaves at the default, configuration for values the repository never varies, a value split into constants that are only ever used together, accessors that only pass a field through where neither the language nor a framework requires them, a type parameter with one instantiation, layers that hand the same values down unchanged. Judge with the architecture review's rules ([LANGUAGE.md](../improve-codebase-architecture/LANGUAGE.md)): the deletion test (delete it, and the complexity vanishes rather than moving to the callers), and one adapter is a hypothetical seam while two are a real one. A test adapter counts as the second where [DEEPENING.md](../improve-codebase-architecture/DEEPENING.md) gives the seam an adapter (a remote dependency the project owns, a third-party service, other code it does not control): there, an interface with one production implementation and a fake that tests use is a real seam. A double for one of the project's own in-process modules does not count, since tdd's mocking guide rules it out; the interface and the double are both excess. When the two rules disagree, the deletion test decides: an interface that breaks a dependency cycle or keeps a lower layer from importing a higher one (the usual fix for dimension 1's findings) brings the cycle back when deleted, so it is not speculative. Neither is a shape the project's framework or ABI requires (the framework's dependency-injection conventions, COM interfaces, pimpl). Report the construct a class or function at a time; whether a whole module should merge into its callers is the architecture review's question. Where `ARCHITECTURE_AUDIT.md`'s Fine as is names a module, do not recommend removing its indirection. A published library's public API has callers and implementations outside the repository, so an extension point there is not speculative.
    - **Idioms older than the toolchain**: code written below the language level the project declares, for no reason the repository records. Examples are owning raw `new` and `delete`, `NULL`, C casts, macros for constants and functions, and `char*` buffers with hand-kept lengths in a C++20 project; `typing.List` and `%` formatting under `requires-python >= 3.10`; `interface{}` in a module whose `go` directive is 1.18 or later. Read the declared level and the compilers the CI builds with ([STACK-TOOLS.md](STACK-TOOLS.md)), and recommend only what every one of them supports: a `-std=c++20` flag on a compiler without `<format>` does not make `std::format` available. Measure against the declared level, never the newest standard, and never recommend raising the level; if the friction justifies it, ask under Open questions. Where old and new idioms for the same thing are mixed, it is dimension 2's finding. A memory-safety hazard in the old code (an unchecked length, ownership that leaks on an early return) is a dimension 8 finding; cite it from this one. Legitimate reasons exist (a C ABI or a header shared with C, an OS or plugin interface that takes raw pointers, a measured hot path). With the reason written at the site, the code goes under Looks bad but is fine. With a reason the context shows but nobody wrote down (the header is also included from C files), it is the Documentation drift finding that section's rules describe. With no reason at all, it is this finding.

    Every recommendation names what replaces the excess: the merged condition, the helper's signature, the construct, the standard facility. If you cannot name it, there is no finding. When the same handling (a fallback, edge-case checks) is copied into the callers of one module whose failures they all carry, or a helper would need a parameter per call site, the fix is to deepen that module, which is the architecture review's question: name the module in the recommendation, and cite the review's candidate when `ARCHITECTURE_AUDIT.md` has one. Recommend one pattern in one module at a time, and prefer changes a tool applies mechanically or the existing tests cover; never a rewrite. Report by pattern and module as for comments (the count and up to five `file:line` examples); a single over-built construct may be its own finding. Severity is Low, or Medium in a file from the Phase 1 intersection of size and churn, where every change pays for the excess.

## Phase 3: Deliverable

Write `TECH_DEBT_AUDIT.md` in the repository root, in the language of the repository's documentation, with these sections in order.

- **Header**: repository, date, commit, mode (interactive or CI), scope, and the baseline (its date and commit, or "none").
- **Executive summary**: at most 10 bullets ranked by impact, with counts by severity and, when there is a baseline, by status.
- **Architectural mental model**: the system as it actually is.
- **Findings table**: `ID | Status | Category | File:Line | Severity (Critical/High/Medium/Low) | Effort (S/M/L) | Description | Recommendation`. Aim for 30 to 80 findings on a substantial repository; on a small one report only what is material. Padding past the real findings is noise.
- **Resolved since the baseline**: one line per baseline finding that no longer applies, with the evidence (the code as it is now, or the commit that changed it). Omit the section when there is no baseline.
- **Top 5 "if you fix nothing else, fix these"**: concrete diff sketches or refactor outlines, not vague advice.
- **Quick wins**: Low effort with Medium or higher severity, as a checklist.
- **Looks bad but is fine**: see the rules below.
- **Open questions for the maintainer**: what you could not tell was debt or intent, and disagreements with recorded decisions.

### IDs and status

IDs have the form `TD-01`, `TD-02`, and so on. A finding the baseline already had keeps the baseline's ID and gets status `OPEN`, updated if its location or severity changed. A new finding gets the next unused number and status `NEW`. Never reuse the ID of a resolved finding. Stable IDs let code comments and commits cite an audit finding, and let a later audit tell whether that finding was fixed.

### Looks bad but is fine

This section shows the calls you considered and dropped, so the maintainer can check your judgement. It is not a quota.

- **Cite the evidence.** Each entry names the code (`file:line`), why it looks wrong, and the evidence in the repository that makes it right: a comment at the site, a test that pins the behaviour, an ADR or decision record, an earlier audit ID cited in the code.
- **No evidence, no entry.** If the call is right but its reason is written nowhere in the repository, it does not go here. It is a **Documentation drift** finding (Low severity, S effort) whose recommendation is to write the reason at the site, citing the audit ID if the project cites them. A reason that only a reviewer can reconstruct will be questioned again by the next reader and the next audit, and once it is written the code no longer looks wrong to anyone who reads it.
- **Do not repeat the baseline.** Leave out entries the baseline already lists, unless the code they rest on has changed since the baseline commit. Say in one line how many baseline entries still hold.
- **Empty is allowed.** If there is nothing new, say so in one line. Never invent entries to fill the section.

## Rules

- Cite `file:line` for every concrete finding.
- If unsure whether something is debt or intentional, ask under Open questions; do not assert.
- Do not recommend rewrites. Recommend specific, scoped changes.
- Do not pad. If a dimension has nothing material, write "Nothing material" and move on.
- Do not silently contradict a recorded decision. If an ADR or a decision record blocks a fix you think is needed, say which decision and why the friction justifies reopening it.
- No sycophancy. Say what is broken.

## Large repositories

If the repository is over 50k LOC or has more than 5 top-level modules, audit the modules in parallel when the session can run subagents: one per module, each given its scope, the ten dimensions, the citation requirement, the baseline's findings for that module, and a cap of 200 findings. The main agent merges, deduplicates, assigns IDs and ranks. Without subagents, audit module by module and say in the header that the run was serial.
