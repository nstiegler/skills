# Skills shortlist: mohitagw15856/pm-claude-skills

Source: https://github.com/mohitagw15856/pm-claude-skills at commit `961a2b0` (main, 2026-12-04). Paths below are relative to that repo.

**28 skills shortlisted out of 1433 inventoried.** Ranked best first for this repo, which holds skills for coding agents: orchestration, review, planning, validation and docs discipline.

## How to read this

- **Inventory.** The repo has 3,229 `SKILL.md` files, but only 1,433 are distinct skills: 1,431 masters under `skills/` plus 2 strays (`org/private-skills/example-internal-skill`, `examples/promoter/drafted-skill`). The other 1,796 are copies: 1,474 byte-identical bundle copies under `plugins/` and `templates/`, 317 translations under `skills-i18n/` and `i18n/`, and 5 old release snapshots under `skill-releases/`. Every copy maps to a master, so I triaged the 1,433.
- **Coverage.** Sixteen agents each gave a verdict to about 90 skills from a digest (description, headings, first 22 lines, extra files) and fully read the promising ones. A second pass of ten agents then fully read 354 of the skips most likely to be wrong (agent, engineering and AI bundles, anything shipping a script, anything marked a duplicate of yours). That pass added 15 nominations, 12 of which are on this list.
- **Verification.** I opened every shortlisted `SKILL.md` myself. Each "Evidence" line is quoted verbatim from the file at the line number given, and a script confirmed each quote is present.
- **Not done.** No bundled script was executed: the repo is untrusted third-party code. Scripts were parsed and import-checked (all are Python standard library only, none calls the network or a subprocess). "Works" below means it reads as working, not that it ran.
- **Common to all.** Every skill ends with a "Run this skill in your browser" link to the source repo's site, and most name sibling skills. Both need stripping before a skill stands alone; per-skill blockers below list only what is specific.

## Shortlist

### 1. context-crusher

- **Path:** `skills/context-crusher/SKILL.md`
- **What it does:** Compresses bulky tool output, logs and JSON structurally (schema, samples, stats; error lines always kept) before it enters context.
- **Why test it:** None of your skills touch context hygiene; efficient-fable and stay-within-limits manage who spends tokens and when, not how many a tool result costs. It ships a real 134-line script and a rule for where the step belongs.
- **Evidence (line 32):** “Deterministic, stdlib-only, no API. JSON arrays → `{count, schema, head samples, tail, numeric min/max/mean}`”
- **Blockers:** Needs Python 3 and shell access. Script path is relative (`scripts/context_crush.py`), so the agent must resolve it from the skill folder. Token figures are a chars-based estimate. Script parsed and import-checked (stdlib only) but not executed.

### 2. repo-map

- **Path:** `skills/repo-map/SKILL.md`
- **What it does:** Generates a compact repo tree with line counts and top-level symbols, then makes the agent shortlist files from the map before opening any.
- **Why test it:** Gives your orchestration skills a cheap exploration step they currently lack: a 97-line script plus a navigation discipline, where your skills only say to delegate the reading.
- **Evidence (line 35):** “1. **Map before open, every exploration:** the first act in an unfamiliar repo is the map, not a file read”
- **Blockers:** Needs Python 3. Symbols come from regexes for 8 file extensions (.py .js .ts .go .rs .java .rb .sh), so other languages get tree and line counts only. Default cap of 500 files. Relative script path. Not executed.

### 3. promoter-scan

- **Path:** `skills/promoter-scan/SKILL.md`
- **What it does:** Scans Claude Code transcripts and claude.ai exports, redacts secrets, clusters recurring requests and scores each 0-100 for promotion into a skill.
- **Why test it:** Nothing in your repo finds what should become a skill; this mines your own usage for candidates with a 231-line script and a stated scoring rule.
- **Evidence (line 42):** “`scripts/promoter_scan.py` does the reading, redaction, clustering and scoring. Stdlib only.”
- **Blockers:** Example commands hard-code `skills/promoter-scan/scripts/…` and `~/.claude/projects/<project>/`. Refers to a `/promote` command and sibling steps (draft, test, publish) that would not travel. Reads private transcripts, so check the redaction regexes before trusting the report. Not executed.

### 4. verified-security-audit

- **Path:** `skills/verified-security-audit/SKILL.md`
- **What it does:** Runs a security audit as map, hunt, independent verify, report: each candidate finding is re-checked from only the claim and the code, then emitted as a report plus findings.json.
- **Why test it:** Closest in spirit to agent-watchdog but pointed at code security; the find-then-disprove split and the rejected-candidates table are a method your skills do not have.
- **Evidence (line 30):** “3. **Verify, independently.** Take each candidate with only its claim and the code. Try to disprove it”
- **Blockers:** Prose only, no script. "Independent" verification is only real if the harness gives it a fresh subagent; the skill does not say how. Requires stated authorisation before it starts. Trailing "Run this skill in your browser" link points at the source repo's site.

### 5. incremental-implementation

- **Path:** `skills/incremental-implementation/SKILL.md`
- **What it does:** Makes an agent land a multi-part change as thin vertical slices, each verified green, with fix-or-revert on red.
- **Why test it:** The implementation-time counterpart to plow-ahead: your skills say keep going, this says how to keep the last five minutes the only suspect.
- **Evidence (line 22):** “5. **When an increment goes red: fix or revert, within the increment.**”
- **Blockers:** None found beyond needing a runnable test or build command. Trailing "Run this skill in your browser" link points at the source repo's site.

### 6. executing-plans

- **Path:** `skills/executing-plans/SKILL.md`
- **What it does:** Carries out a written plan step by step: re-validate assumptions, run each step's check, classify every divergence as detail, deviation or invalidation, and log it.
- **Why test it:** plan-arbiter chooses a plan and agent-watchdog audits afterwards; nothing of yours governs the execution in between. The three-way divergence rule is the useful part.
- **Evidence (line 20):** “3. **Classify every divergence out loud.** When reality disagrees with the plan, stop and classify:”
- **Blockers:** Assumes the plan already has per-step verifications, stop conditions and a done test (the shape its sibling `writing-plans` produces). Its stop-and-replan rule pulls against plow-ahead, so the boundary needs stating. Trailing "Run this skill in your browser" link points at the source repo's site.

### 7. writing-plans

- **Path:** `skills/writing-plans/SKILL.md`
- **What it does:** Writes an executable plan before complex work: goal as an outcome test, independently verifiable steps, risks with tripwires, explicit stop conditions.
- **Why test it:** Your plan skills start once a plan exists (plan-arbiter merges, visual-plan renders); this covers authoring one, with the rule to front-load whatever could kill the plan.
- **Evidence (line 19):** “3. **Order by information value.** Front-load the steps that could invalidate the plan: the risky unknown, the dependency check, the spike.”
- **Blockers:** Names siblings `executing-plans` and `interview-me` that would not travel unless you take them too. Overlaps harness plan modes. Trailing "Run this skill in your browser" link points at the source repo's site.

### 8. long-running-task-plan

- **Path:** `skills/long-running-task-plan/SKILL.md`
- **What it does:** Plans a multi-hour or multi-session agent run: checkable end state, milestones with checks, a PROGRESS.md checkpoint format, stop rules, an unattended permission boundary and a resume procedure.
- **Why test it:** plow-ahead governs behaviour during a run; this produces the up-front plan and the externalised state that lets a fresh session resume, which none of your skills write down.
- **Evidence (line 37):** “4. **Write state to a file, not to memory.** At every milestone the agent updates a progress note”
- **Blockers:** Hard-codes the file name `PROGRESS.md` and assumes a branch-and-commit workflow. Points at siblings `session-handoff` and `executing-plans`. Stop rules partly overlap plow-ahead's. Trailing "Run this skill in your browser" link points at the source repo's site.

### 9. verification-before-completion

- **Path:** `skills/verification-before-completion/SKILL.md`
- **What it does:** A six-step self-review an agent runs on its own deliverable before saying done, ending in a short record of what was checked, fixed and left open.
- **Why test it:** The first reviewer called it a duplicate of agent-watchdog; it is not. agent-watchdog audits another agent, quick-recap is a status block, and neither makes the agent re-read the original ask and attack its own work.
- **Evidence (line 18):** “1. **Re-read the ORIGINAL ask — not your memory of it.**”
- **Blockers:** Written for any deliverable, not code specifically. Step 3 assumes deliverables may come from skills with a Quality Checks section. Would sit next to quick-recap, so decide which one owns the closing block. Trailing "Run this skill in your browser" link points at the source repo's site.

### 10. promoter-test

- **Path:** `skills/promoter-test/SKILL.md`
- **What it does:** Writes should-fire and should-not-fire phrases for a skill, scores its description for precision and recall with a script, and proposes a rewrite below 0.8 precision.
- **Why test it:** You have an adding-a-skill guide but no way to measure whether a description triggers correctly; this gives a repeatable number.
- **Evidence (line 32):** “- **The match** is keyword overlap: a phrase fires when at least a third of its content terms appear in the description.”
- **Blockers:** The matcher imitates the source repo's own suggestion hook, not how Claude Code or Codex actually select skills, so scores are a proxy. Writes an `evals/cases.json` entry for that repo's coverage check (drop it). Paths hard-coded to `skills/<name>/`. Not executed.

### 11. database-migration-plan

- **Path:** `skills/database-migration-plan/SKILL.md`
- **What it does:** Produces a zero-downtime schema-change plan on expand/contract: per-phase SQL, validation queries, per-phase rollback, a lock table and a runbook.
- **Why test it:** No database coverage in your repo, and this carries specifics agents get wrong (concurrent index outside a transaction, batched backfill with commits, NOT VALID then VALIDATE).
- **Evidence (line 458):** “- [ ] NOT NULL constraints use the NOT VALID + VALIDATE pattern on tables with >100k rows”
- **Blockers:** The SQL is PostgreSQL-only although MySQL and SQLite are offered as inputs. The 481-line body is one worked example (`users.org_id`) the agent must adapt. The phase overview and the detailed phases disagree on where dual-write and the column drop happen. Placeholder Jira ticket and Slack channel. SQL read, not run.

### 12. mcp-server-spec

- **Path:** `skills/mcp-server-spec/SKILL.md`
- **What it does:** Designs an MCP server's tool surface for agents: task-shaped tools, descriptions written as routing text, context-sized returns, instructive errors, gated and never-exposed actions, and an agent test plan.
- **Why test it:** Nothing of yours covers tool or MCP design, and it has numeric rules (at most 10 tools, about 2k tokens per response) rather than a blank template.
- **Evidence (line 35):** “2. **Keep the toolset small.** Every tool dilutes selection accuracy on every call. Target ≤10; past ~15, split into separately-loadable servers by workflow.”
- **Blockers:** Frontmatter carries a `metadata.permissions` block and line 14 refers to it; that is the source repo's own convention and should be removed. Produces a spec, not a server. The limits are the author's rules of thumb, unsourced. Trailing "Run this skill in your browser" link points at the source repo's site.

### 13. readonly-mcp-wrapper

- **Path:** `skills/readonly-mcp-wrapper/SKILL.md`
- **What it does:** Generates a read-only MCP server over a folder of Markdown or JSON, from a bundled Node template, with a client config snippet, a safety statement and a refusal test script.
- **Why test it:** Pairs with mcp-server-spec as the buildable half: a 5.6 KB server template with realpath containment, where your repo has no MCP material at all.
- **Evidence (line 26):** “- the served root resolved once with `realpath`; every requested path resolved and checked to stay inside it, so `..` and symlinks cannot escape”
- **Blockers:** Needs Node; a Python runtime is offered but only the Node template ships. The template hand-rolls JSON-RPC rather than using the MCP SDK, so check it against the current protocol version. I read SKILL.md and confirmed the template file exists; I did not run it.

### 14. ai-code-review

- **Path:** `skills/ai-code-review/SKILL.md`
- **What it does:** Reviews AI-written code for its typical failures (plausible-but-wrong logic, hallucinated APIs, tests that test nothing, reinvention, dead scaffolding), with a check to run for each.
- **Why test it:** agent-watchdog asks whether the agent did what was asked; this asks whether the code it wrote is right, with a verification attached to every failure mode.
- **Evidence (line 32):** “3. **Tests that test nothing.** Asserting mocks return what they were mocked to return; happy-path-only suites with confident names; tests copied from the implementation (tautological).”
- **Blockers:** Prose only. Points to a sibling `code-review-guide`. Overlaps any general code-review skill or command you already run, so test it for what it adds on top. Trailing "Run this skill in your browser" link points at the source repo's site.

### 15. code-simplification

- **Path:** `skills/code-simplification/SKILL.md`
- **What it does:** A behaviour-preserving simplification pass: an ordered hunt list plus a safety discipline (suite before and after, pinning tests first, history check before deleting odd code) and a removal ledger.
- **Why test it:** No cleanup pass in your repo. The safety rules are what a bare "simplify this" skips.
- **Evidence (line 40):** “- **Chesterton's fence check** on anything weird: `git log`/`blame` the strange bit before deleting it.”
- **Blockers:** Assumes git history and a runnable test suite. Names siblings `incremental-implementation` and `ai-code-review`. Overlaps Claude Code's built-in /simplify. Trailing "Run this skill in your browser" link points at the source repo's site.

### 16. skill-security-auditor

- **Path:** `skills/skill-security-auditor/SKILL.md`
- **What it does:** Audits a SKILL.md and its bundled scripts for injection, exfiltration, dangerous commands, secrets and obfuscation, and returns a three-way install verdict.
- **Why test it:** Directly useful for exactly this exercise (vetting third-party skills before adopting them) and absent from your repo. Ships an injection-pattern reference and a scoring rubric.
- **Evidence (line 38):** “1. Read the skill body **and** every bundled script — scripts are where real harm hides.”
- **Blockers:** Step 4 recommends `node scripts/skill-audit.mjs`, a source-repo script that does not ship with the skill. Has a near-twin, `skills/skill-vetting/SKILL.md`, which adds a blast-radius audit; test one and borrow from the other. Trailing "Run this skill in your browser" link points at the source repo's site.

### 17. tool-permission-review

- **Path:** `skills/tool-permission-review/SKILL.md`
- **What it does:** Audits an agent's granted tools by blast radius, cuts what the task does not need, flags dangerous combinations and tiers the rest allow / ask / deny.
- **Why test it:** Your skills push agents to run longer and more autonomously; none reviews what they are allowed to do while doing it. The combination check is the non-obvious part.
- **Evidence (line 29):** “3. **The dangerous combinations — the non-obvious risk:** capabilities safe alone become exploits together.”
- **Blockers:** Prose only. Links to sibling `blast-radius-drill` by relative path. Output is advice; applying the tiers to a real settings file is left to you. Trailing "Run this skill in your browser" link points at the source repo's site.

### 18. package-health

- **Path:** `skills/package-health/SKILL.md`
- **What it does:** Checks an npm or PyPI package before adoption using keyless registry calls, then reads release age against what the package is for.
- **Why test it:** Complements read-the-damn-docs: that one checks how to use a dependency, this checks whether to take it. The curl endpoints and the typosquat rule are concrete.
- **Evidence (line 28):** “3. **Interpret age against purpose:** no-release-in-3-years = abandoned for an API client (upstream APIs moved), plausibly *finished* for a pure algorithm.”
- **Blockers:** Needs outbound access to registry.npmjs.org, api.npmjs.org, pypi.org and pypistats.org, which a restricted network policy will block. npm and PyPI only. Links to sibling `github-repo-vitals` by relative path. Trailing "Run this skill in your browser" link points at the source repo's site.

### 19. github-repo-vitals

- **Path:** `skills/github-repo-vitals/SKILL.md`
- **What it does:** Reads a GitHub repo's health from a handful of API calls (archived flag, last push, release cadence, a sample of how recent issues were treated, contributor spread) into an alive-to-abandoned verdict.
- **Why test it:** Same gap as package-health at the repo layer, and the sampling rule beats the usual star-count read.
- **Evidence (line 28):** “3. **Sample responsiveness, don't just count:** open_issues_count alone is noise (popular ≈ many open issues); the tell is the *sample*”
- **Blockers:** Built on anonymous calls to api.github.com at 60 requests an hour; in a session whose GitHub access is scoped to named repos those calls are refused, so it needs rewriting around `gh api` or a token. Links to sibling `package-health`. Trailing "Run this skill in your browser" link points at the source repo's site.

### 20. context-bankruptcy

- **Path:** `skills/context-bankruptcy/SKILL.md`
- **What it does:** Resets a long-lived agent's memory deliberately: extract beliefs as claims, sort keep / correct / purge, trace the stale sources that fed bad beliefs, rewrite a dated ground-truth file.
- **Why test it:** Nothing of yours audits CLAUDE.md, AGENTS.md or memory files for stale beliefs, and quick-recap installs text into exactly those files.
- **Evidence (line 57):** “3. **Find the feeders.** For each purged belief worth the trouble: where did it”
- **Blockers:** Depends on you exporting or pasting the memory; it has no harness-specific knowledge of where memory lives. Wiki-style links to siblings `agent-severance`, `session-handoff`, `context-budget`. Trailing "Run this skill in your browser" link points at the source repo's site.

### 21. interview-me

- **Path:** `skills/interview-me/SKILL.md`
- **What it does:** Interviews the requester one question at a time, in decision-weight order, plays back a brief for explicit confirmation, then builds.
- **Why test it:** The deliberate opposite of plow-ahead, for when ambiguity is not ordinary and a wrong brief is expensive. Worth testing as the other half of that pair.
- **Evidence (line 31):** “5. **Know when to stop.** 3-6 questions settles most briefs. Stop when a new answer wouldn't change what you'd build.”
- **Blockers:** Needs a present requester, so it cannot run unattended. Conflicts with plow-ahead unless the trigger boundary between them is written down. Trailing "Run this skill in your browser" link points at the source repo's site.

### 22. failure-pattern-library

- **Path:** `skills/failure-pattern-library/SKILL.md`
- **What it does:** Checks a plan, migration or architecture against 18 named failure patterns, each with an observable early sign, and reports matches with the plan line that shows them.
- **Why test it:** A ready critique lens for plan-arbiter and visual-plan output; the catalogue is inline, so it travels whole.
- **Evidence (line 38):** “5. **The one-way migration.** A data or schema change with no rollback. Sign: the rollback section says "restore from backup" and no restore has been rehearsed.”
- **Blockers:** Prose only. The Owner column and "observable by a named role" assume a team. Mentions siblings `pre-mortem-panel` and `incident-postmortem` as complements. Trailing "Run this skill in your browser" link points at the source repo's site.

### 23. current-practice-check

- **Path:** `skills/current-practice-check/SKILL.md`
- **What it does:** Audits a document or draft answer claim by claim for staleness: how fast that kind of fact changes, where the claim came from, what must be verified, and a review date.
- **Why test it:** First reviewer marked it a duplicate of read-the-damn-docs. Having read both, it is the review-mode counterpart: yours makes the agent read docs before coding; this checks existing text for aged claims.
- **Evidence (line 34):** “4. **Apply the rule.** A fast-changing claim that is only remembered is **unverified**, however confident.”
- **Blockers:** Only labels claims unless a search or docs tool is available. Refers to sibling `fact-check-pass`. Would need positioning next to read-the-damn-docs so the two do not both fire. Trailing "Run this skill in your browser" link points at the source repo's site.

### 24. schedule-monte-carlo

- **Path:** `skills/schedule-monte-carlo/SKILL.md`
- **What it does:** Simulates project completion over a task dependency graph from three-point estimates and reports P50/P90 plus which tasks sit on the critical path.
- **Why test it:** Outside your repo's subject but the strongest of the computed-method skills: a 153-line script does work a model cannot do by reasoning.
- **Evidence (line 24):** “Ships `scripts/schedule_sim.py` — **zero dependencies**, cycle-detecting, deterministic:”
- **Blockers:** Needs Python 3 and a tasks.json you write by hand. The script's required first argument is an output .xlsx path, so it always writes a workbook. No resource or calendar modelling (the skill says so). A first-pass agent reported running it; I parsed it but did not execute it.

### 25. decision-tree-solver

- **Path:** `skills/decision-tree-solver/SKILL.md`
- **What it does:** Turns a fork-in-the-road decision into a JSON tree, rolls back expected value with a script, and reports the probability at which the choice flips.
- **Why test it:** Could back plan-arbiter with arithmetic when two plans differ on risk; the break-even scan is the part a prose comparison lacks.
- **Evidence (line 36):** “3. **Read the break-even before the recommendation.** The scan reports where the choice flips.”
- **Blockers:** Needs Python 3 and probabilities and payoffs the user must supply. Framed around legal and financial choices, so examples need rewording for engineering use. Script parsed (171 lines, stdlib only), not executed.

### 26. experiment-readout

- **Path:** `skills/experiment-readout/SKILL.md`
- **What it does:** Analyses a finished A/B test with scripts for significance, confidence interval, sample-ratio mismatch and required sample size, then writes a ship / no-ship readout.
- **Why test it:** A model eyeballing lift is the failure this prevents; two stdlib scripts compute it. Useful if you ever compare skill or prompt variants by outcome counts.
- **Evidence (line 62):** “A sample-ratio mismatch means assignment or logging is broken, and the result should not be read until it is explained.”
- **Blockers:** Needs Python 3. Covers conversion-rate tests; continuous metrics are named as an input but neither script's documented commands handle them. Frequentist only. Scripts parsed, not executed.

### 27. receipts-audit

- **Path:** `skills/receipts-audit/SKILL.md`
- **What it does:** Grades every factual claim in a document against its supplied sources as evidenced, partial, unsupported or contradicted, ranks the failures by how load-bearing they are, and computes a score from a stated formula.
- **Why test it:** agent-watchdog checks an agent's claims against what changed; this does the same for a written document against its sources, with a fixed grading table.
- **Evidence (line 35):** “| Unsupported | No provided source addresses it — even if it is probably true |”
- **Blockers:** Prose only; the score is arithmetic the model does itself, so check it. Useless without supplied sources (it says so). Has a sibling `evidence-lock` that writes in this mode instead of auditing. Trailing "Run this skill in your browser" link points at the source repo's site.

### 28. product-knowledge-graph

- **Path:** `skills/product-knowledge-graph/SKILL.md`
- **What it does:** Builds a graph of a Markdown docs folder from real links and listed terms with a script, then answers questions by walking it (neighbours, orphans, hubs).
- **Why test it:** Does for a docs folder what repo-map does for code; nothing of yours indexes documentation, and read-the-damn-docs would benefit from knowing which repo docs connect.
- **Evidence (line 28):** “2. **Build.** Run the script. An edge exists only where a link or a listed term is present in the text.”
- **Blockers:** Needs Python 3. Markdown only. Term edges depend on a terms file you must write; without it you get link edges only. Framed for PRDs and specs, so wording needs adapting. Script parsed (163 lines, stdlib only), not executed.

## Nominated but not shortlisted

These 35 have real substance (most ship a working-looking script) but are off-subject for this repo or lower value than a shortlisted neighbour. They are counted as skipped. Say the word if any group matters to you.

- **Regional statutory calculators:** `cn-citation-gbt7714`, `cn-iit-reconciliation`, `cn-severance-calculator`, `cn-year-end-bonus`, `hk-mpf-explainer`, `kr-severance-pay`, `tw-labour-standards`
- **Startup and business models:** `cohort-curve-model`, `exit-waterfall`, `fair-split`, `pricing-sensitivity-model`, `runway-monte-carlo`, `support-staffing-model`, `tornado-sensitivity`, `outcome-tracker`, `salary-negotiation`
- **Office file builders (stdlib .xlsx/.docx/.pptx writers; Anthropic's own document skills cover this):** `excel-model`, `word-document`, `slide-deck`
- **Media and design:** `pixel-gif-maker`, `demo-video-kit`, `design-system-generate`, `explorer-viewer-builder`
- **Agent and AI design documents:** `human-in-the-loop-design`, `prompt-regression-suite`, `token-cost`
- **Security, web and release checks:** `the-vibe-check`, `site-check`, `licence-notice-auditor`, `demo-data-generator`
- **Document grounding and other domains:** `evidence-lock`, `annual-report-tutor`, `brand-impersonation-response`, `carbon-accounting-check`, `data-cleaning-pass`

## Reconciliation

- Inventoried: 1433 distinct skills
- Shortlisted: 28
- Skipped: 1405
- 28 + 1405 = 1433, which equals the inventory.

Skipped 1405: 1299 thin wrappers around a generic instruction, 62 near-duplicates of a stronger skill in the same repo, 35 substantive but off-subject or lower value for this repo, 8 near-duplicates of a skill already here, 1 placeholder.
