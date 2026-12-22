# audit-20 + guard-20

Two skills built on the same twenty failure classes, covering both ends of a code change:

- **guard-20** loads *before* writing: the twenty classes as write-time rules, so the defects never get written. No agents, no extra tokens.
- **audit-20** runs *after*, at the final milestone: a twenty-pass verification gate that refuses to call the work done until every pass has executed and every confirmed finding is fixed.

The idea is simple: a code change is not finished when the code compiles. It is finished when someone has looked for the twenty ways it tends to break, one category at a time, and either found nothing or fixed what they found. guard-20 makes most of that looking unnecessary by construction; audit-20 does the looking anyway, once, and gates on 20/20.

## Why it is built this way

The twenty passes come from [a prompt Ersin Koç posted on X](https://x.com/ersinkoc/status/2074552091826413695). Each pass hunts one category: injection, auth, IDOR, secrets, error handling, races, resource leaks, N+1, hot-path complexity, unbounded memory, external-call resilience, idempotency, transaction consistency, config, supply chain, observability, API contracts, cross-module contracts, and test gaps.

Pass 20 is the load-bearing one. It runs last and does nothing but try to falsify the findings from passes 1 through 19: relocate every citation, look for a guard or type constraint that already prevents the problem, merge duplicates, and re-score severity conservatively. Findings that survive go in CONFIRMED. This is what lets the first nineteen passes stay aggressive without drowning you in false positives, since a separate skeptic filters them.

Turning the prompt into a skill set adds three things on top of the raw text:

- **A standard finding format** so pass 20 can consume the output of the other passes mechanically instead of parsing prose.
- **A fan-out harness.** For anything substantial, one subagent runs each pass in parallel, then a barrier hands all findings to pass 20 at once.
- **A gate with real teeth.** 20/20 means all twenty passes executed (a pass that does not apply finishes as N-A with a reason, which still counts as executed) and zero confirmed findings remain unfixed. Only an explicit, recorded user waiver can close a confirmed finding without a code fix.

## guard-20: the write-time half

Running a twenty-pass fleet after every change is powerful but expensive: on a busy day it can burn a serious share of your token quota. Most of what the audit finds is also predictable: unchecked query errors, missing timeouts, trust decisions keyed on client-controlled headers, module-scope state that only grows, empty catch blocks. If the code is written with those defenses in place, the final audit comes back mostly CLEAN and closes cheap.

That is guard-20 ([`guard-20/SKILL.md`](guard-20/SKILL.md)): one compact file with the twenty classes as imperative writing rules (G1-G20, numbered one-to-one with the audit passes), a 30-second pre-flight to spot which rules are hot for the task, and a two-minute self-scan at the end that reports a single line:

```
guard-20: [G1,G5,G11] applied; rest N-A
```

The recommended workflow: guard-20 on every coding task, plain typecheck + tests + build + smoke between iterations, and one audit-20 run when the project is declared final.

## Hardened after Black October 2026

Between October 19 and 22, 2026 a cluster of disclosures landed at once: PHP2Shell (CVE-2026-109618/109619), Node2Shell (CVE-2026-111497), a CVSS 10 GitLab regex-compiler overflow (CVE-2026-110264), eMudhra intermediate CA keys with fewer than 256 possible values, the backdoored LiteLLM 1.107.0 release, and secret leaks at Railway and Zeabur, plus Laravel, Supabase, Next.js/React, nginx and GitHub Actions issues around them. Each incident was researched, checked by two independent skeptics, mapped to the twenty classes, and fed back into the existing rules and passes. No pass was added; the one-to-one G1-G20 / P01-P20 mapping holds.

What changed, grouped by the lesson behind it:

- **Validate the representation the sink consumes.** A truthiness check on a token field is not a type check (Laravel TokenGuard; MySQL matches `VARCHAR = 0`). Regex compiled from input, denylists on trust boundaries, filenames reaching an external binary's argv, and values checked in one encoding and used in another are now explicit P01/G1 targets. P01 also lists which parsers run before the authentication decision.
- **Authorization lives in more places.** Server Actions, MCP tools and test/preview/lint endpoints are treated as public. Row-level security, per-operation policies and grants belong in the migration that creates the table. Shared caches are an authorization surface: the key must carry the viewer (P03/G3).
- **Failure paths and long-lived workers.** Half-built state published before a fallible step, security checks that fail open on async errors, parsers that read "invalid" as "need more input", and request data left in worker globals after a fatal error (P05, P06, G5, G6).
- **Decoded size, not wire size.** Limits on decompression, multipart, images and header compression apply to the decoded output, cumulatively, with element and depth caps. Attacker-sized collections are never NITs in P09 (P09, P10, G9, G10).
- **Streams and destinations.** Every Node stream gets an error listener and `pipeline`. Calls with an attacker-influenced destination need an allowlist, one DNS resolution pinned to the vetted IP, and no server credential attached (P07, P11).
- **Supply chain is CI and agent config too.** Lockfile-resolved versions, install-time execution (`.pth`, `binding.gyp`), actions pinned by SHA, least-privilege `permissions:`, and agent/IDE files (`.claude/`, `.vscode/tasks.json`, `CLAUDE.md`) reviewed as executable code. P15 runs osv-scanner, npm audit or pip-audit when one is installed instead of always deferring version claims (P15, G15).
- **Pass 20 got stricter about rejections.** A guard only refutes a finding if it checks the same representation the sink consumes and exists in the resolved version. High attack complexity alone no longer downgrades severity.
- **Process.** The scope brief now records a runtime inventory (resolved versions, runtime and base-image pins, bundled native libraries and CA bundles, worker model). A new sweep mode answers "does this CVE affect us" across the whole repository for one bug class. The fix loop searches sibling APIs for the same pattern and tries once to bypass the new guard. Fixes that only operations can deliver (restart workers, rebuild images, rotate credentials) go to an OPS-ACTION list instead of blocking the gate or being marked fixed.

The changes were checked against a fixture repository with planted defects: passes 01, 03, 07, 09, 14, 15 and 19 caught every planted defect, and pass 20 kept the truthiness finding while rejecting a fabricated SQL-injection claim.

## Hardened after December 2026 field work

November and December 2026 went into coordinated disclosure and bug bounty work: desktop apps, native parsers, self-hosted servers and web APIs, each defect reproduced locally before it was reported. The published ones include Electron's macOS ASAR integrity bypass (CVE-2026-154811), Avalonia.Browser running `javascript:` URIs in the app origin (GHSA-mw7g-69rw-4282), wg-portal peer keys injecting commands into exported WireGuard configs (GHSA-9cq9-v3vc-552f), any web page claiming the first admin key of a default oMLX server (GHSA-fg8r-qhxx-w47c), hashcat's restore line escaping its quoting in fish and PowerShell (GHSA-26fr-2x73-c3wr), Rufus heap overflows from CR line endings and short lines (GHSA-hcpc-vq8c-923h, GHSA-877g-r8h5-fq8p), three rounds of lean-ctx symlink fixes (GHSA-3w2f-2427-9258, GHSA-mq5c-rjv9-2fc3, GHSA-x992-2945-crwx), and Magic building a reset link from the Origin header (GHSA-5rxf-pwv4-5fm9). Lessons from reports that are not public yet are folded in without naming the product. As before, no pass was added; the one-to-one G1-G20 / P01-P20 mapping holds.

What changed, grouped by the lesson behind it:

- **A URL check is an origin comparison.** Prefix and suffix string matches and userinfo (`https://trusted@evil`) are findings. In Electron and other embedded browsers the policy covers will-navigate, will-redirect, window.open and webviews alike; external URLs go to the system browser through a scheme allowlist and never load in the privileged view; frames and webviews get no permissions they don't use. An integrity check that is not enforced on every load path is no check (P01, P14, P18, G1, G18).
- **One value stays one line.** Values written into config files, units and generated scripts reject CR/LF and the format's delimiters; quote for the shell that actually runs the line; interface names and IPv6 scope ids are attacker strings too. Emailed and redirect links come from the configured base URL, never Origin or Host (P01, P02, G1).
- **The file system is shared state.** No predictable paths in `/tmp` or a cloned repository: mkstemp/mkdtemp or `O_EXCL|O_NOFOLLOW`, then work on the descriptor. Writes inside a tree someone else controls refuse symlinks on every component, not only the last (P01, P06, G6).
- **Passing the validator is not a bounds proof.** Every count, index, offset and alignment field of an untrusted binary or line format is checked against the section count and the real buffer length, with overflow-checked arithmetic. Tests include a structurally valid file with one hostile field (P01, P19, G1, G19).
- **Limits are authorization, on every endpoint.** Personal-data and quota accounting applies to search, autocomplete, export, preview and count alike. In transfers the source account comes from the session, never the request body. First-run setup on a local server needs a one-time console secret, since "first caller wins" includes any web page the user visits (P02, P03, P14, P18, G3, G14).
- **Pass 20 checks the field and the endpoint.** A "validated" rejection needs the validator to bound the exact field the sink uses; a "limited" rejection needs the limit on the same endpoint, not a sibling.
- **Check upstream before you score and after you fix.** For vendored and upstream code, the fix loop and the CVE sweep look at the default branch, release branches and unreleased tags: the fix may already exist, or a published fix may cover the functions it names and miss their siblings. Long-standing upstream code is often already reported privately, so findings there say "may be known upstream" instead of claiming novelty (SKILL.md, P20).

The changes were checked against a new fixture repository with thirteen planted defects (an Electron shell, a `/tmp` and cloned-repo backup helper, a section-table loader in C, a people API with a daily data budget and a points transfer, a WireGuard exporter): passes 01, 03, 06, 14, 18 and 19 caught all thirteen, a correctly bounded string-table reader came back clean, and pass 20 confirmed the planted findings while rejecting three fabricated ones (SQL injection on a parameterized query, a missing budget charge that was present, an over-read the bounds check prevents). The first-run bootstrap, Origin-built links and the upstream-branch checks were not exercised by the fixture.

## Install

Clone into your Claude Code skills directory, then link guard-20 next to it:

```bash
git clone https://github.com/kasparovabi/claude-audit-20.git ~/.claude/skills/audit-20
ln -s ~/.claude/skills/audit-20/guard-20 ~/.claude/skills/guard-20
```

The folder names matter. Claude discovers each skill by the `name:` field in its `SKILL.md`, and the fleet prompts point at `~/.claude/skills/audit-20/passes/`, so keep the clone named `audit-20` and expose `guard-20` as its own top-level skill directory (the symlink above, or a copy).

## Use

guard-20 triggers when coding work starts (or say "guard-20"); it costs nothing to keep always-on. audit-20 you invoke deliberately at final milestones:

```
/audit-20
```

or just say "audit this", "verify the change", "denetle", or "20/20". If you prefer the original always-audit behavior (every change gated before it is called done), that still works; it is simply the expensive mode.

Default audit scope is the change plus its blast radius (the diff, plus what calls into and out of the changed code). Say "full" to sweep the whole codebase. Name a bug class or an advisory ("sweep for dynamic regex", "does this CVE affect us") to run a sweep: the whole repository, restricted to that class's sinks, with only the owning pass plus 15, 19 and 20.

For P15, install an advisory scanner ([osv-scanner](https://github.com/google/osv-scanner), `npm audit`, `pip-audit`) so version claims are verified instead of left as NEEDS-CONTEXT. If your shell runs behind an allowlist, allow the scanner there too.

By default it runs in fleet mode, one subagent per pass in parallel, which finishes fast even on large diffs. Small single-module diffs run inline in one context.

## What you get back

Every run ends with a fixed report skeleton:

```
# audit-20 report - <scope>, <date>

## Scoreboard
| # | Pass | Verdict |   (CLEAN / N-A / FIXED(n) / WAIVED(n) / BLOCKED(n))

## Confirmed and fixed
## Unverified   (findings that need context you could not see)
## Rejected     (false positives pass 20 threw out, with reasons)
## OPS-ACTION   (fixes only operations can deliver; never block the gate)

## Gate
PASSED 20/20  |  BLOCKED (what remains)
```

## The twenty passes

| # | Pass | Hunts for |
|---|------|-----------|
| 01 | Injection & untrusted input | untrusted data reaching sinks unvalidated or unencoded |
| 02 | Authentication & session | identity establishment and maintenance flaws |
| 03 | Authorization & IDOR | missing server-side ownership or role checks, RLS gaps, viewer-blind shared caches |
| 04 | Secrets & sensitive data | hardcoded secrets, PII in logs, leaky errors and responses |
| 05 | Error handling & failure paths | swallowed errors, partial writes, corrupt-state continuation |
| 06 | Concurrency & races | races, check-then-act, file-system TOCTOU, missing awaits, deadlocks |
| 07 | Resource lifecycle & leaks | unreleased connections, handles, timers, listeners, locks |
| 08 | Data access & N+1 | N+1, unbounded queries, in-app filtering, lock contention |
| 09 | Complexity & hot paths | accidental O(n²), recomputation, redundant round-trips |
| 10 | Memory & unbounded growth | evictionless caches, growing globals, retained graphs |
| 11 | External calls & resilience | missing timeouts, unbounded retries, undefined failure behavior |
| 12 | Idempotency & retry safety | duplicate effects under retry or redelivery |
| 13 | Transactions & consistency | multi-write operations with no transaction, saga, or outbox |
| 14 | Config & environment | dangerous defaults, env divergence, missing fail-fast |
| 15 | Dependency & supply chain | unused, duplicated, or abandoned deps, install-time execution, typosquats, CI and agent config |
| 16 | Logging & observability | diagnostic blind spots, missing audit trail, log noise |
| 17 | API contract consistency | inconsistent naming, errors, status codes, pagination |
| 18 | Cross-module contracts | responsibility gaps and double effects across boundaries |
| 19 | Test gap & assertion quality | missing failing-path tests, assertion-free tests |
| 20 | Verification & false-positive filter | false positives in passes 1-19, produces the final verdict |

## Layout

```
audit-20/
├── SKILL.md              orchestration, scope rules, the gate, the report format
├── guard-20/
│   └── SKILL.md          the write-time rules (G1-G20), installed as its own skill
└── passes/
    ├── 01-injection-untrusted-input.md
    ├── ...                each pass is self-contained: a subagent runs it with
    └── 20-verification-filter.md   only its own file plus the code under review
```

## Credit

The twenty-pass audit prompt is by **Ersin Koç ([@ersinkoc](https://x.com/ersinkoc))**: [original post](https://x.com/ersinkoc/status/2074552091826413695). This repository packages that prompt as an installable Claude Code skill with a fan-out harness and a hard gate. Thanks to him for the prompt.

## License

[MIT](LICENSE).
