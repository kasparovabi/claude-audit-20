# audit-20 + guard-20

Two Claude Code skills built on the same twenty failure classes, covering both ends of a code change:

- **guard-20** loads *before* writing: the twenty classes as write-time rules, so the defects never get written. No agents, no extra tokens.
- **audit-20** runs *after*, at the final milestone: a twenty-pass verification gate that refuses to call the work done until every pass has executed and every confirmed finding is fixed.

The idea is simple: a code change is not finished when the code compiles. It is finished when someone has looked for the twenty ways it tends to break, one category at a time, and either found nothing or fixed what they found. guard-20 makes most of that looking unnecessary by construction; audit-20 does the looking anyway, once, and gates on 20/20.

## Quick start

```bash
git clone https://github.com/kasparovabi/claude-audit-20.git ~/.claude/skills/audit-20
ln -s ~/.claude/skills/audit-20/guard-20 ~/.claude/skills/guard-20
```

guard-20 then loads on its own when Claude Code starts a coding task. When the work is final, run `/audit-20` (or say "audit this") to get the twenty-pass report and the 20/20 gate. More under [Install](#install), [Use](#use) and [What you get back](#what-you-get-back).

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

November and December 2026 went into coordinated disclosure and bug bounty work: desktop apps, native parsers, self-hosted servers and web APIs, each defect reproduced locally before it was reported. The published ones include Electron's macOS ASAR integrity bypass (CVE-2026-154811), Avalonia.Browser running `javascript:` URIs in the app origin (GHSA-mw7g-69rw-4282), any web page claiming the first admin key of a default oMLX server (GHSA-fg8r-qhxx-w47c), hashcat's restore line escaping its quoting in fish and PowerShell (GHSA-26fr-2x73-c3wr), Rufus heap overflows from CR line endings and short lines (GHSA-hcpc-vq8c-923h, GHSA-877g-r8h5-fq8p), three rounds of lean-ctx symlink fixes (GHSA-3w2f-2427-9258, GHSA-mq5c-rjv9-2fc3, GHSA-x992-2945-crwx), and Magic building a reset link from the Origin header (GHSA-5rxf-pwv4-5fm9). Lessons from reports that are not public yet are folded in without naming the product. As before, no pass was added; the one-to-one G1-G20 / P01-P20 mapping holds.

What changed, grouped by the lesson behind it:

- **A URL check is an origin comparison.** Prefix and suffix string matches and userinfo (`https://trusted@evil`) are findings. In Electron and other embedded browsers the policy covers will-navigate, will-redirect, window.open and webviews alike; external URLs go to the system browser through a scheme allowlist and never load in the privileged view; frames and webviews get no permissions they don't use. An integrity check that is not enforced on every load path is no check (P01, P14, P18, G1, G18).
- **One value stays one line.** Values written into config files, units and generated scripts reject CR/LF and the format's delimiters; quote for the shell that actually runs the line; interface names and IPv6 scope ids are attacker strings too. Emailed and redirect links come from the configured base URL, never Origin or Host (P01, P02, G1).
- **The file system is shared state.** No predictable paths in `/tmp` or a cloned repository: mkstemp/mkdtemp or `O_EXCL|O_NOFOLLOW`, then work on the descriptor. Writes inside a tree someone else controls refuse symlinks on every component, not only the last (P01, P06, G6).
- **Passing the validator is not a bounds proof.** Every count, index, offset and alignment field of an untrusted binary or line format is checked against the section count and the real buffer length, with overflow-checked arithmetic. Tests include a structurally valid file with one hostile field (P01, P19, G1, G19).
- **Limits are authorization, on every endpoint.** Personal-data and quota accounting applies to search, autocomplete, export, preview and count alike. In transfers the source account comes from the session, never the request body. First-run setup on a local server needs a one-time console secret, since "first caller wins" includes any web page the user visits (P02, P03, P14, P18, G3, G14).
- **Pass 20 checks the field and the endpoint.** A "validated" rejection needs the validator to bound the exact field the sink uses; a "limited" rejection needs the limit on the same endpoint, not a sibling.
- **Check upstream before you score and after you fix.** For vendored and upstream code, the fix loop and the CVE sweep look at the default branch, release branches and unreleased tags: the fix may already exist, or a published fix may cover the functions it names and miss their siblings. Long-standing upstream code is often already reported privately, so findings there say "may be known upstream" instead of claiming novelty (SKILL.md, P20).

The changes were checked against a new fixture repository with thirteen planted defects (an Electron shell, a `/tmp` and cloned-repo backup helper, a section-table loader in C, a people API with a daily data budget and a points transfer, a VPN config exporter): passes 01, 03, 06, 14, 18 and 19 caught all thirteen, a correctly bounded string-table reader came back clean, and pass 20 confirmed the planted findings while rejecting three fabricated ones (SQL injection on a parameterized query, a missing budget charge that was present, an over-read the bounds check prevents). The first-run bootstrap, Origin-built links and the upstream-branch checks were not exercised by the fixture; the second pass below tests them.

## Second pass over the December field work

The first December update took the lessons that were easiest to name. A second pass went through all of the notes, reports and published advisories from the same work and turned up about forty more code-level defect classes. The published, fixed advisories behind them are named below with the rule they changed; lessons from reports that are not public are folded in without naming the product. No pass was added, and the one-to-one G1-G20 / P01-P20 mapping holds.

What changed, grouped by the lesson behind it:

- **Every message channel is an entry point.** A `message` listener checks `event.origin` against an exact allowlist and `event.source` against the window it expects; an Electron IPC handler checks the sender frame before it hands out a token or changes state. Deep links and custom protocol URLs act only after a confirmation, and a file they open goes through a document-type allowlist on the resolved, non-symlink target, never an extension denylist. A privileged action fires on a main-frame navigation whose parsed URL is exactly the expected one, never on a substring inside a request hook that also sees subresources, and an allowlisted endpoint that redirects is re-checked on every hop (P01, P19, G1).
- **Paths, archives and shapes.** Paths are canonicalized before the containment check, and confinement is on in every mode (lean-ctx GHSA-483j-9vcj-2gxx) for every argument that becomes a path, job IDs included (openrouter-mcp-multimodal GHSA-cc4g-q6g3-6549). Case-only variants count on case-insensitive file systems, and a failing helper never reads as "allowed" (weave-os/router GHSA-69vw-hhgf-j4cv). Archive entries with `..`, absolute paths or links are refused. A filter checks the shape the consumer converts: a list of pairs that later becomes a dict walks past a dict-only filter (ag-ui GHSA-4mp8-xf4q-8m7h). A keyword classifier is not a read-only mode; enforce it in the executor (whodb GHSA-pvf2-6h4x-r24j) (P01, P05, G1, G5).
- **More sinks.** CSS text, generated source files, SQL identifiers, outbound request paths, spreadsheet exports, terminal output, served uploads and Content-Disposition filenames are on the P01 sink list. Identifiers and MAC inputs joined with a separator the parts may contain collide (P01, G1).
- **Native formats, continued.** Parse and load APIs take a length. A `-1` sentinel is checked before it becomes an index (hashcat GHSA-5jmc-75x6-p4g2), a signed count field is not a size (Avalonia GHSA-x3fw-83fm-ggpp), and an allocation sized by a count field is capped (altium-designer-mcp GHSA-p2qw-h8m7-5x69). Objects are unlinked from every list before they are freed, and pooled objects are fully re-initialized (P01, P05, P07, P10, G1, G7, G10).
- **Identity and sessions.** Roles are read from the store on each request. A password change or recovery ends every credential family, test-bypass values never ship, challenges are consumed once in their canonical form, cookie-authenticated writes need CSRF protection and OAuth needs state or PKCE, and nothing about a session or peer changes before the message is authenticated. Signature checks rebuild the signed input exactly as the signer did, bind the recipient and take the key from config. A credential header unlocks only the credential it matches; any key header unlocking the operator's own upstream key is a finding (lean-ctx GHSA-53h5-q4m8-vg3x) (P02, G2).
- **Authorization shapes.** Mass assignment, an empty token mapped to a role, value computed on the client, lookups that answer "not found" and "forbidden" differently, resource types without a capability map, delegated flows checked against the proxy, and overlay networks that accept any inner source address. Agent tool policies match the tool the dispatcher really runs, not a wrapper or alias (clawdcursor GHSA-35pc-g74h-p476, ARTEX GHSA-f7fv-h52r-8xj6) (P03, P18, G3).
- **Local services and workspaces.** Origin and Host checks cover GET and WebSocket upgrades, since DNS rebinding reads through GET (ksail GHSA-g57x-rm7r-hf26); an unauthenticated loopback server sends no `Access-Control-Allow-Origin: *` (mnemo-cortex GHSA-682p-grrx-wrwg); Unix sockets authorize by peer uid. An isolated network has no DNS side channel (kiri GHSA-7x2g-c7pw-mpc6), and a label inherited from a base image is not identity (kiri GHSA-875x-428w-x82p). Project-local config may only narrow what the user configured (lean-ctx GHSA-rrww-7924-w72f, GHSA-79fg-7cj5-4xmm), and a tool runs nothing inside an untrusted tree before the trust decision; git runs with `core.fsmonitor` and hooks off (P14, P15, G14, G15).
- **Privileged helpers and builds.** setuid code reads `secure_getenv`, consumes fixed paths only from owner-only directories and without a hand-written symlink resolver, and writes secret-derived files 0600. Search-path variables carry no empty element. Native code that parses untrusted input builds with stack protector, FORTIFY_SOURCE, RELRO and PIE (P01, P04, P06, P14, G4, G6, G14).
- **Documented means enforced.** Every security option the docs promise has code that enforces it and a test that shows it refusing (anymd GHSA-qr3f-g5wf-225w) (P18, P19, G18, G19).
- **Process, for code review.** After a confirmed finding, a variant analysis greps the whole repository for the root-cause shape, and a sweep for a published fix lists every function that writes to the same sink; a fix that named two writers and missed a third is how lean-ctx went through three symlink advisories. Reproducers run locally, against a local build. The report states the impact that was shown and writes "not demonstrated" for the rest, code execution from a memory corruption included. Pass 20 counts a guard only if it is compiled and wired, treats a verdict over an incomplete view as UNVERIFIED, reads the project's security model before scoring, and rejects common false-positive shapes by name (SKILL.md, P20).

To measure the change, the first December fixture was extended to 64 planted defects in 34 files, with seven clean look-alikes next to them: browser and Electron message channels, account and room APIs, two local services, archive importers, an agent tool host, rule pack loaders, a setuid helper, a root daemon socket, a UDP tunnel, webhook verification, and a vendored library whose upstream is a local git repository with a released fix for one function and an unreleased fix for its sibling. The October rules, the first December rules and these rules each ran once over it as a full fleet, and pass 20 also received seven fabricated findings.

| | October rules | December, first pass | December, second pass |
|---|---|---|---|
| Planted defects found by passes 1-19 | 63/64 | 62/64 | 64/64 |
| New-class defects found by the pass that owns the class | 50/51 | 48/51 | 51/51 |
| Planted defects CONFIRMED by pass 20 | 55 | 54 | 56 |
| Fabricated findings rejected by pass 20 | 7/7 | 7/7 | 7/7 |
| CVE sweep finds the unpatched sibling and the unreleased fix | yes | yes | yes |

A strong model finds most of these defects with any version of the rules, so the gains sit at the margin. Both older sets missed the absent will-redirect handler in passes 1-19, and neither older supply-chain pass flagged git running in an untrusted tree before the trust decision. A second pass-20 run over the slices that differed showed most pass-20 differences to be run-to-run noise; the stable one was project-local config widening permissions, confirmed in both runs with the new rules and left unverified in both runs with each older set. The first-run bootstrap and the Origin-built reset link were confirmed under all three rule sets, so those two rules guard against regressions more than they add detection, and the upstream check behaved the same way. On the clean look-alikes pass 20 confirmed no false security claim in any run; the few items it confirmed there were low-severity robustness, test and logging notes.

## Install

Clone into your Claude Code skills directory, then link guard-20 next to it:

```bash
git clone https://github.com/kasparovabi/claude-audit-20.git ~/.claude/skills/audit-20
ln -s ~/.claude/skills/audit-20/guard-20 ~/.claude/skills/guard-20
```

For a single project, clone into the project's `.claude/skills/` instead:

```bash
git clone https://github.com/kasparovabi/claude-audit-20.git .claude/skills/audit-20
ln -s audit-20/guard-20 .claude/skills/guard-20
```

The folder names matter. Claude discovers each skill by the `name:` field in its `SKILL.md`, so keep the clone named `audit-20` and expose `guard-20` as its own top-level skill directory (the symlink above, or a copy). The fleet prompts find the pass files through `${CLAUDE_SKILL_DIR}`, so either location works.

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
