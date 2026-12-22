---
name: audit-20
description: Twenty-pass verification gate for a code change. Covers injection, authentication, authorization/IDOR, secrets exposure, error handling, concurrency, resource leaks, data access/N+1, algorithmic hot paths, unbounded memory growth, external-call resilience, idempotency, transaction consistency, config hardening, supply chain, observability, API contracts, cross-module contracts, test gaps, and a mandatory final false-positive filter. Run ONLY when the user explicitly asks or declares the project final - when they say audit, verify, review, harden, "denetle", "doğrula", "20 doğrulama", "20/20", "audit-20", "final" or "proje net" - or asks whether a CVE or advisory affects the code ("does this CVE affect us", "bu CVE bizi etkiler mi"), which runs the targeted sweep. Do not auto-run on ordinary wrap-ups; day-to-day discipline is guard-20's job (write it right the first time), and Claude 5 models already self-verify.
---

# audit-20: the 20-pass gate

No coding deliverable is done until all 20 passes have run over it and every CONFIRMED finding is fixed. The pass definitions live in `passes/` next to this file (one file per pass, self-contained so a subagent can run a pass with only its file plus the code). Pass text is authoritative; do not soften or skip parts of it.

## 1. Establish scope

Default scope = the change plus its blast radius:

- In a git repo: uncommitted work plus the branch diff against the default branch, plus files that call into or are called by the changed code.
- No git: files modified in this session plus their direct dependents.
- User says "full", or this is the first audit of a project: the whole codebase.
- User names a bug class or an advisory ("sweep for X", "does this CVE affect us", "bu CVE bizi etkiler mi"): the whole repository restricted to that class's sinks (grep them first), the owning pass(es) plus 15, 19 and 20, inline mode; the other passes are reported `N-A (sweep)`. A sweep never replaces the gate for a code change. Old untouched code holds new bug classes. A sweep for an upstream advisory also checks whether the upstream fix covered every sibling function and transport, and whether a newer fix sits on an unreleased tag or branch: list every function that writes to or reads from the same sink, mark which ones the fix touched, and check the rest one by one. A fix that names two writers and misses a third is how one advisory becomes three.

Before running any pass, write a short scope brief that every pass receives: language(s), framework(s), how requests/inputs enter the system, which data stores and external services are touched, the file list, and a runtime inventory: lockfile-resolved versions (never manifest ranges) of dependencies on security-critical paths; runtime pins (Dockerfile FROM tag and digest, .nvmrc/engines, Python/PHP/Ruby version, CI runtime versions); native libraries bundled inside packages (e.g. sharp-libvips, Pillow wheels, certifi or other embedded CA bundles); the worker model (persistent workers, serverless, V8 snapshots/SEA, static binaries); where it is hosted; and which proxy, CI, migration and agent-config files exist. For distro packages, record the package version, since a patched package can carry an unpatched upstream version string. Building this once keeps 20 passes from re-discovering the same facts.

## 2. Run passes 1-19, then 20

guard-20 governs writing; this gate runs once, at the final hand-off. Intermediate iterations of the same piece of work do not run it (guard-20 plus typecheck, test, build and smoke cover them).

All 20 passes always run. A pass that does not apply finishes in seconds with verdict `N-A` plus a one-line reason (example: pass 06 concurrency on a single-threaded script with no shared state). N-A with a reason counts as executed; a skipped pass does not. Pass 20 ALWAYS runs last and receives every finding from passes 1-19.

Pick an execution mode by size:

**Inline mode** (only when the diff is under ~300 lines AND confined to a single module): run the passes yourself, in order, grouping related ones: 01-04 (security), 05-07 (failure/concurrency/resources), 08-10 (performance/memory), 11-13 (resilience/consistency), 14-15 (config/supply chain), 16-19 (observability/contracts/tests), then 20. Read each pass file before running it.

**Fleet mode** (the default; when in doubt, fleet): one subagent per pass, launched in parallel. Prompt template per agent:

```
Read ${CLAUDE_SKILL_DIR}/passes/<NN>-<name>.md and execute that pass
over this scope: <scope brief + file list>.
Follow the pass file's output contract exactly. Your final message is raw
data for a verification stage, not prose for a human.
```

Claude Code substitutes the skill-directory variable in that template with the absolute path of this skill's directory, so it works whether the skill is installed per user (`~/.claude/skills/audit-20/`) or per project (`.claude/skills/audit-20/`). If the template still shows an unexpanded variable, use the absolute path of the `passes/` directory next to this SKILL.md instead (the Read tool does not expand `~`). The template covers passes 1-19 only; the pass-20 agent's prompt replaces the file list with the deduped findings list plus the scope brief, since pass 20's input is findings, not files.

A barrier after passes 1-19 is correct here: pass 20 genuinely needs ALL findings at once. Before pass 20, dedup findings that cite the same file:line and defect (pass 18 findings dedup on their location pair), keeping the best writeup. Then run pass 20 as one verifier agent (or several, splitting the findings list, when there are many). When the Workflow tool is available and the task is substantive, use it for this fan-out; otherwise parallel Agent calls work.

Model choice: mechanical sweeps (04, 14, 15, 16) tolerate a smaller model; passes 01-03, 06, 13, 18 and 20 need a strong one. When unsure, inherit the session model.

## 3. Standard finding format

Every finding from every pass uses this block (the pass files repeat it; passes 17 and 18 extend the header to a location pair, since their findings always name both sides):

```
[P<NN>] <SEVERITY> <file>:<line>
Claim: one-sentence concrete defect
Evidence: the code or trace that shows it
Failure: the concrete bad outcome, and who observes it
Fix: the missing defense, named
```

SEVERITY is CRITICAL, HIGH, MEDIUM, LOW or NIT. A finding that depends on code, schema or config you cannot see gets tagged `NEEDS-CONTEXT` with the exact files/facts needed. Passes that demand per-item verdicts (01 entry points, 03 endpoints, 11 call-site table, 12 classification, 18 coverage list) must report clean items too; "clean" is a result, not an omission.

## 4. Pass 20 and the gate

Pass 20 may not add findings. It re-locates every citation, tries to falsify each finding against existing guards, merges duplicates, re-scores severity conservatively, and outputs three sections: CONFIRMED (sorted by severity), UNVERIFIED (with the exact context needed), REJECTED (one-line reasons).

**20/20 means both of:**

1. All 20 passes executed (CLEAN and N-A verdicts count as executed).
2. Zero CONFIRMED findings remain unfixed or unwaived (a waiver is user-granted, explicit, and recorded in the report).

Report-only requests: when the user asked for a review or a report and not for changes (someone else's pull request, "just report", read-only access), run all 20 passes, do not edit files, and end with the report: CONFIRMED findings stay open with their named fix and the gate reads BLOCKED. Apply fixes only when the user asked for the gate or for the fixes.

Fix loop: fix CONFIRMED findings in severity order. For every security fix, before re-running: (a) search the codebase for the same pattern in sibling functions, fields, transports and variants (sync/async/promises, REST/WebSocket, single/bulk, other parsers or admin paths) and fix them in the same change; (b) try once to bypass the guard you just added (another JSON type such as `[0]` or `true`, an alternate encoding, a comment or whitespace inside the payload, a split at a chunk boundary, a symlink one directory higher, a URL with userinfo, a newline inside the value, a structurally valid file with one hostile field) and keep the original reproducer as a regression test; (c) when the defect sits in vendored or upstream code, check the upstream default branch, release branches and unreleased tags first: the fix may already exist and only need an upgrade, or a published fix may cover some siblings and miss others; separate a regression that exists only on an unreleased branch from one that shipped; (d) run a variant analysis: grep the whole repository for the root-cause shape (the same missing helper call, the same API pattern, the same unchecked field), not only the siblings of the function you fixed, and send each hit through pass 20 as its own finding. Reproducers run locally, against a local build or container of the code under review, never against a live system you do not own; a defect that only shows under a sanitizer or a debug build says so. Re-run the originating pass over the fixed code, then pass 20 over any new findings. Repeat until CONFIRMED is empty. UNVERIFIED items do not block the gate but must appear in the final report with what is needed to resolve them. Only the user can waive a CONFIRMED finding, explicitly; record the waiver in the report. Never waive one yourself to reach 20/20.

A CONFIRMED finding whose only remedy is operational (restart workers, rebuild an image from a freshly pulled base, regenerate a V8 snapshot/SEA or a static binary, rotate a credential, delete stale preview deploys, change a platform or org setting) moves to OPS-ACTION: it does not block the gate and is never reported as fixed. Out of scope for findings, at most one OPS line each: CA/HSM key ceremonies, PaaS control-plane security, organization/platform settings (branch-protection admin bypass, release immutability, run approval), WAF rules, SIEM and alert routing, incident-response runbooks.

## 5. Report

ALWAYS end with this structure (conversation language for prose, keep the section skeleton):

```
# audit-20 report - <scope>, <date>

## Scoreboard
| # | Pass | Verdict |
(verdict per pass: CLEAN / N-A (reason) / FIXED(n) / WAIVED(n) / BLOCKED(n))

Verdict mapping: a pass whose findings were all REJECTED by pass 20 scores CLEAN
(the rejections still appear in the Rejected section); all-UNVERIFIED scores
CLEAN + UNVERIFIED(n) annotation; pass 20's own row records its summary counts
(CONFIRMED/UNVERIFIED/REJECTED) instead of a verdict.

## Confirmed and fixed
(each finding + how it was fixed; impact stated as shown: what a trace or local reproducer
demonstrated, with "not demonstrated" for anything only inferred, such as code execution
from a memory corruption, and the preconditions it needs)

## Unverified
(finding + exact missing context)

## Rejected
(one line each, from pass 20)

## OPS-ACTION
(each action code cannot complete, one line with the exact command or the owner; never blocks the gate, never marked done by the agent)

## Gate
PASSED 20/20  |  BLOCKED (list what remains)
```

## Pass index

| # | File | Hunts for |
|---|------|-----------|
| 01 | `passes/01-injection-untrusted-input.md` | untrusted data reaching sinks unvalidated/unencoded |
| 02 | `passes/02-authentication-session.md` | identity establishment and maintenance flaws |
| 03 | `passes/03-authorization-idor.md` | missing server-side ownership/role checks, IDOR |
| 04 | `passes/04-secrets-exposure.md` | hardcoded secrets, PII in logs, leaky errors/responses |
| 05 | `passes/05-error-handling-failure-paths.md` | swallowed errors, partial writes, corrupt-state continuations |
| 06 | `passes/06-concurrency-races.md` | races, check-then-act, file-system TOCTOU, missing awaits, deadlocks |
| 07 | `passes/07-resource-lifecycle-leaks.md` | unreleased connections, handles, timers, listeners, locks |
| 08 | `passes/08-data-access-n-plus-1.md` | N+1, unbounded queries, in-app filtering, lock contention |
| 09 | `passes/09-complexity-hot-paths.md` | accidental O(n²), recomputation, redundant round-trips |
| 10 | `passes/10-memory-unbounded-growth.md` | evictionless caches, growing globals, retained graphs |
| 11 | `passes/11-external-calls-resilience.md` | missing timeouts, unbounded retries, undefined failure behavior |
| 12 | `passes/12-idempotency-retry-safety.md` | duplicate effects under retry/redelivery |
| 13 | `passes/13-transactions-consistency.md` | multi-write operations without transaction/saga/outbox |
| 14 | `passes/14-config-environment-hardening.md` | dangerous defaults, env divergence, missing fail-fast |
| 15 | `passes/15-dependency-supply-chain.md` | unused/duplicated/abandoned deps, install scripts, typosquats |
| 16 | `passes/16-logging-observability.md` | diagnostic blind spots, missing audit trail, log noise |
| 17 | `passes/17-api-contract-consistency.md` | inconsistent naming, errors, status codes, pagination |
| 18 | `passes/18-cross-module-contracts.md` | responsibility gaps and double effects across boundaries |
| 19 | `passes/19-test-gap-assertion-quality.md` | missing failing-path tests, assertion-free tests |
| 20 | `passes/20-verification-filter.md` | false positives in passes 1-19; produces the final verdict |

Source: the 20-pass audit prompt by Ersin Koç ([@ersinkoc](https://x.com/ersinkoc/status/2074552091826413695)), converted into this skill set.
