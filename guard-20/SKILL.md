---
name: guard-20
description: 'The write-time companion to audit-20: the same twenty failure classes, applied as rules WHILE writing code instead of hunted afterwards. Load before touching code on any coding task (feature, fix, refactor, generated code). Not an audit; spawns no agents and no fleet, costs no extra tokens; its job is to make the final audit-20 run come back mostly CLEAN. Trigger: writing code, implement, fix, refactor, "guard-20", "coding rules".'
---

# guard-20: don't find the bug, never write it

audit-20 hunts defects in finished code; that is expensive. guard-20 turns the same
twenty defect classes into writing discipline: rule numbers map one-to-one to the audit
passes, so when the final audit runs, it passes clean.

This skill launches no agents, workflows, or scans. It is a set of rules you follow
while writing, plus a two-minute self-check at the end.

## Before writing (30 seconds)

Answer five questions; the answers tell you which rules are hot for this task:

1. Where does external data enter, and is it processed before auth? (params, headers,
   body, files, queues, third-party responses, LLM/tool output, files in a cloned repo,
   binary formats, archives, URLs a desktop view may navigate to, deep links and custom
   protocol URLs, postMessage and IPC messages, environment variables of a privileged
   helper) → G1, G4
2. Which stores / external services does this touch? → G8, G11, G12, G13
3. Any multi-step writes or shared state? → G5, G6, G7, G10
4. Who calls this code, and what do they see on failure? → G3, G16, G17, G18
5. Does it touch dependencies/lockfiles, a Dockerfile, CI workflows, DB migrations,
   server config, agent/IDE config, a local daemon or socket, or a privileged or
   container helper? → G3, G14, G15

## The 20 rules (while writing)

**Security (G1-G4)**
- G1 Validate or context-encode external input before it reaches a sink (query,
  exec/argv, file path, HTML, CSS, redirect, regex compilation, deserializer, URL
  opener, the path of an outbound request, a generated source file, a spreadsheet
  export, a terminal). Validate in the representation the sink consumes: require an
  exact string type on token/code/key fields (truthiness and `!empty` only check
  presence); parse a value once so the check and the use see the same object, and filter
  the shape the consumer converts (a list of pairs becomes a dict; `__proto__` becomes a
  prototype). A value that fails to parse is rejected, never stored raw with a default
  in its place. Use allowlists at trust boundaries; a denylist is a finding. A lexical
  classifier (SQL starts with `SELECT`, a shell-command parser) is not a security
  boundary: enforce read-only or no-exec in the executor (read-only transaction,
  database role, sandbox). SQL identifiers (table, column, sort key) come from a fixed
  list, never from escaped input. Outbound URL path segments are percent-encoded and
  reject `/`, `..` and absolute URLs. Spreadsheet cells starting with `=`, `+`, `-`, `@`
  are escaped. Untrusted text written to a terminal has its control and escape sequences
  removed. Uploads are served as `attachment` with `nosniff`, ideally from a separate
  origin, and the filename in Content-Disposition loses quotes and CR/LF. Identifiers,
  cache keys and MAC inputs built by joining parts with a separator the parts may
  contain collide: use a tuple or length-prefixed encoding, and fail on collision
  instead of overwriting. Never compile a regex from input; a filename passed to an
  external binary must not start with `-` or `@`. Headers are input too: the first
  element of x-forwarded-for, Host, user-agent, and referer are text the client wrote;
  never key a trust decision on them, and never build an emailed or redirect link from
  Origin or Host (use the configured base URL). Data read back from a store is input
  too: no native deserialization. URLs: compare the parsed scheme, host and port against
  an exact allowlist; prefix and suffix string matches
  (`startsWith("https://app.example")`, `endsWith("example.com")`) and userinfo
  (`https://app.example@evil.test`) are findings. In desktop shells (Electron, webviews,
  embedded browsers) the same policy runs on will-navigate, will-redirect, new windows
  and in-page links; an external URL opens in the system browser through a scheme
  allowlist (`https`, `mailto`; never `javascript:` or `file:`), never in the privileged
  view; frames and webviews get no permissions they don't need. An allowlisted endpoint
  that itself redirects (an OAuth authorize URL, a link shortener) is an open door
  unless every redirect hop is re-checked. A privileged action fires only on a
  top-level, main-frame navigation whose parsed URL equals the expected one, never on a
  substring match inside a request or response hook that also sees subresources. Message
  channels are entry points: a `message` listener checks `event.origin` against an exact
  allowlist and `event.source` against the window it expects; an IPC handler checks the
  sender frame's origin before it hands out a token or changes state. Deep links and
  custom protocol URLs are attacker-written: no side effect without a confirmation the
  page cannot click for you, parameters validated by allowlist, and a file opened with
  the system's default handler is decided by an allowlist of document types on the
  resolved, non-symlink target, never by an extension denylist on the link's name. State
  reported through an output channel (terminal escape sequences, a page title, a log
  line) never picks the directory or arguments of a local tool. Values written into a
  config file, unit, env file or generated script reject CR/LF and the format's own
  delimiters: one value must stay one line (a newline in a key field becomes a second
  directive that runs as root). Generated source files hold no user data; if one must,
  encode it for every nested context (a `*/` ends the comment it sits in). Quote for the
  shell that will actually run the line, or skip the shell; quoting for bash does not
  hold in fish or PowerShell. Values that look structural (interface names, IPv6 scope
  ids, ports) are still strings an attacker wrote. File paths from input are
  canonicalized and then checked to stay under the base directory, in every mode (a
  confinement helper that is a no-op by default is no confinement); a sanitizer that
  returns an empty name never falls back to the raw one; `\`, drive letters and
  case-only variants on case-insensitive file systems are separate cases. Archive
  entries with `..`, an absolute path, a symlink or a device node are rejected before
  extraction. A privileged or setuid helper reads paths and libraries from
  `secure_getenv` or fixed config, never from plain environment variables its caller
  controls. Untrusted binary or line formats: every parse and load entry point takes the
  input's length (a pointer-only API trusts the size field inside the data); check every
  count, index, offset, size and alignment field against the section count and the real
  buffer length before use, with overflow-checked unsigned arithmetic; a signed or "-1"
  alignment, an index past the table, and a short or CR-terminated line are the cases to
  reject. A file that passes the format validator still carries hostile field values:
  acceptance is not a bounds proof. A `-1` or other error sentinel is checked before it
  becomes an index or a length, and an allocation sized by a count field is capped
  before the allocation. Never write out a buffer a missing field left uninitialized.
- G2 If it's auth code: token generation needs entropy + expiry + rotation; logout must
  actually revoke, and you verify the effect (rows deleted > 0); carry cookies with
  their attributes (Secure/SameSite/Max-Age), never reduce them to name+value. One
  purpose per key (separate keys or an HKDF label), no `KEY = A || B` fallbacks; a
  successful decrypt is not proof of identity, verify the typ/purpose claim. Validate
  exp/iat with a library that type-checks them. Bind identity to immutable IDs
  (issuer+sub, repository_id); email and slugs are never authorization keys. Read the
  role from the store on each request, not from a snapshot in the session, and end
  sessions when it changes. A password change, recovery or revocation ends every
  credential family (sessions, refresh tokens, API keys, app passwords) and is enforced
  on the server, not only in local state; destructive account actions ask for fresh
  authentication. Test bypass values (a fixed OTP, a magic session id) never reach a
  production build; a verification session is server-issued, bound to its subject and
  expiry, and single use. Challenges and nonces are consumed atomically and tracked in
  their canonical decoded form (a lenient decoder accepts one value under many
  spellings); attempt counters reset only on success. Cookie-authenticated state changes
  need a CSRF token or a custom header plus SameSite, and GET never writes; OAuth needs
  state or PKCE, an exact `redirect_uri` and a consent step. Authenticate first, commit
  second: no session, peer address, replay window or allocation changes before the
  message is verified. Signatures: build the signed input from the received bytes with
  exactly the signer's canonicalization, check the required signed headers by exact name
  in the parsed list, bind the recipient (audience, host, tenant), take the verification
  key from config, never from the unverified body, reject unknown `crit` entries, and
  make the signed or hashed form cover every field the consumer reads. A token minted
  for a caller carries the resource and purpose it is for, and never more scope than the
  caller has.
- G3 Every operation touching a resource checks ownership/role server-side, BEFORE the
  action, on every path (bulk/export/admin included). Never use a client-supplied ID
  unchecked. Server Actions and test/preview/lint/debug endpoints need the authorization
  of the action they simulate. Limits on personal data and quotas are authorization too:
  every endpoint that returns the same data (search, autocomplete/suggest, export,
  preview, count) goes through the same accounting and the same field filter. In a
  transfer (points, credits, shares, invites) the source account comes from the session,
  never from the request. Updates bind an allowlist of editable fields (a DTO);
  `update(**body)` lets the client set its own role. A missing or empty token maps to an
  anonymous principal with the lowest role, never to the creator or moderator of
  something it just opened. Scores, prices, enum states and "step completed" flags that
  carry value are computed on the server; skipping a client-side step must not skip the
  check. Scope the lookup by the viewer so "not found" and "not yours" give the same
  answer. A CSRF token or nonce is not authorization; check the capability too. Every
  new resource type, content type and route gets an explicit capability map instead of
  the framework default, and a sub-tenant admin acts only inside its own scope. Content
  that embeds another object by reference (includes, macros, link previews) runs the
  referenced object through the same visibility check. In delegated or proxied flows the
  check applies to the end user the request is for, not the proxy. A tunnel or overlay
  accepts an inner source address only if it is the one assigned to the authenticated
  peer. Agent tool policies (allow, ask, deny) match the canonical name of the tool the
  dispatcher actually runs, not a wrapper or alias; unknown names are denied; no
  wildcard arguments on interpreters. An unknown or sentinel value in a permission list
  ("none", empty) grants nothing, never everything. A shared fallback object handed to a
  caller (a default record or buffer) is read-only or per caller. A viewer-dependent
  response never enters a shared cache without the principal in the key (default
  `private, no-store`). A migration that creates a table carries its row-level security,
  per-operation policies, and per-table grants in the same file; no `USING (true)` and
  no `ON ALL TABLES` grants.
- G4 Secrets and PII never enter code, logs, test fixtures, or example env files. No
  secrets in client-visible names (NEXT_PUBLIC_* and friends). Error responses must not
  leak stacks, queries, or internal paths. Don't log LLM/agent/tool bodies; if you must,
  redact before writing (gho_, ghp_, sk-, sk-ant-, AKIA, JWT, PEM). A secret committed
  to history has leaked even after deletion: rotate it. Files derived from a secret keep
  the source's mode (a password copied from a 0600 config into a 0644 file has leaked);
  create them 0600 under an explicit umask, never `umask(0)`. Secrets never go on argv.
  A daemon sends its clients a view of the settings without secret fields; response
  objects are their own type, not the stored record. Status codes and error bodies on
  unauthenticated endpoints don't tell apart states the caller may not know.

**Failure and concurrency (G5-G7)**
- G5 Empty catch blocks are forbidden. If step N fails, name the state steps 1..N-1 left
  behind: roll back, compensate, or degrade deliberately + log. Don't swallow the
  framework's control-flow errors (e.g. Next's dynamic bail-out); rethrow them. Build an
  object fully in local scope and publish it to shared structures last, in one step;
  cleanup deletes only what it created. Security checks fail closed: an async error,
  rejection, or timeout is never an allow, and a failing helper (`|| return 0`, a
  swallowed exception that returns the default) is never read as "allowed". In a parser,
  invalid input is not "need more data". Diagnostic, dump and timeout paths re-check the
  preconditions of the main path and release its locks; a non-local jump (longjmp) needs
  its recovery context set up on every entry point. Nothing is persisted on behalf of a
  sender (audit row, queue entry) before the sender is authenticated.
- G6 Don't write check-then-act; pick the atomic equivalent (unique constraint, upsert,
  CAS). The file system is shared state: never create a file at a predictable path in a
  shared or attacker-writable directory (`/tmp`, a cloned repository); use
  mkdtemp/mkstemp or `O_CREAT|O_EXCL|O_NOFOLLOW`, then work on the descriptor (fstat,
  fchmod), not the path. The same holds for consuming a fixed path someone else can
  create first (a socket, a pid file, a directory a root helper binds or opens): keep it
  in a directory only the owner can write, open it with `O_NOFOLLOW` or `openat2`
  `RESOLVE_NO_SYMLINKS` and check the descriptor; a hand-written `readlink` loop skips
  the kernel's symlink protections. Writes, backups, reads, exports and deletes inside a
  tree someone else controls refuse symlinks on every component, not only the last one,
  and every function that writes into that tree goes through the same guard (count
  them). No fire-and-forget on calls with side effects. Freeze UI inputs while a long
  async job runs. In long-lived workers, request data never lives in module/global/
  singleton state; carry it in request context. If you must, clear it on every exit path
  (errors included) and make sure no hook that runs before per-request init reads it.
- G7 Release every resource you acquire (connection, handle, timer, listener, lock) via
  finally/defer/cleanup; if you write an effect, write its cleanup in the same moment.
  Register the cleanup right after the acquisition. Give every stream/emitter an 'error'
  listener and use `pipeline` instead of `.pipe()`; check limits before creating the
  resource. Before freeing an object, unlink it from every list, map and registry that
  points to it, under the same lock; an object taken from a pool or free list is fully
  re-initialized.

**Data and scale (G8-G10)**
- G8 No queries inside loops; batch. No unbounded query against a table that grows.
  Filtering and sorting are the store's job, not application memory's.
- G9 No unbounded nested loops on hot paths; hoist loop invariants. On collections an
  attacker sizes (form fields, header tokens, JSON arrays), no linear lookup inside a
  loop: build a Map once; a byte limit does not bound CPU, so cap count and depth. A
  fixed regex with nested or overlapping quantifiers backtracks on attacker input too.
  Equally: don't optimize paths that will never see scale.
- G10 If you write a module-scope collection or cache that grows, write its
  TTL/eviction/cap in the SAME change; "I'll add it later" is an audit finding. When
  expanding external input (decompression, multipart, charset/codec, archives, images),
  apply limits to the decoded output, while streaming and cumulatively (empty elements
  and depth included); a client-chosen codec comes from an allowlist. A count field in a
  file never sizes an allocation unchecked, and error lists for rejected elements keep
  the first N and count the rest.

**External dependencies (G11-G13)**
- G11 Every out-of-process call gets an explicit timeout. Retries, if needed: bounded,
  with backoff, only on idempotent operations. Choose deliberately what the user sees
  when the dependency is down. For calls whose destination comes from outside: host
  allowlist, resolve DNS once and connect to that IP, re-validate every redirect, and
  never attach the server's credentials; no `file:`, `php:` or other stream wrappers,
  and media tools don't follow references inside the file (playlists, includes). The
  client side follows the same rules: attach a bearer token only to the exact origin
  that consumes it, never to a wildcard host pattern, and don't let one user's data (an
  avatar URL) make other users' clients fetch from a host nobody allowlisted.
- G12 Write every state-changing operation as if it will be delivered twice: if it is
  not naturally idempotent, add an idempotency key or constraint. Key it on the
  canonical decoded value, not on the spelling that arrived.
- G13 Don't write an operation that updates more than one thing (two tables, DB+cache,
  DB+event) without a transaction/saga/outbox. Never update the cache before the commit.

**Environment and supply chain (G14-G15)**
- G14 No dangerous defaults (debug on, permissive CORS, TLS verification off). Missing
  required config never runs silently wrong: fail fast, or degrade deliberately with a
  warning log. Turn off default-on features you don't use; heavy parsing (multipart,
  decompression, deserialization) comes after auth. Dev servers and admin routes need a
  token plus an Origin/Host check on every method, GET and WebSocket upgrade included
  (DNS rebinding reads through GET); bind to 127.0.0.1 by default, never 0.0.0.0, and no
  CORS `*` on a loopback server that has no auth. Never silence an error by loosening
  security (a bulk GRANT to fix a 42501, verify=false, CORS `*`). First-run setup on a
  local server (claim the first admin, mint the first API key) needs a one-time secret
  printed to the console; "first caller wins" lets any web page the user visits win. A
  local daemon's Unix socket authorizes by peer credentials (SO_PEERCRED uid/gid) with a
  narrow socket mode, never by the client's executable path. A service listening on a
  shared gateway address checks which interface a request came in on, and an isolated
  network has no side channel out (DNS forwarding included). Desktop shells:
  `contextIsolation` and `sandbox` on, `nodeIntegration` off, a permission handler that
  grants only what a known origin needs (one that always answers yes is the same as
  none). Security settings never come from the URL (hash or query): consent screens and
  permission prompts are not overridable by a link. A missing scope or permission field
  means the narrowest scope or an error, never full access; an internal endpoint carries
  its own auth instead of living under a public prefix and trusting the network.
  Project-local config (a repo's settings file, a workspace override) may only narrow
  what the user configured, never widen paths, tools, hosts or credentials, and is read
  only after the trust decision. Search paths: `LD_LIBRARY_PATH=/x:$LD_LIBRARY_PATH`
  leaves an empty entry that means the current directory when the variable was unset
  (use `${VAR:+:$VAR}`); privileged chains don't inherit search-path variables.
  Sandboxes and container hooks mount the narrowest path they need (no host sockets or
  device nodes in the bound tree) and run hooks with an empty or allowlisted
  environment. Native code that parses untrusted input builds with stack protector,
  FORTIFY_SOURCE, RELRO, NX and PIE.
- G15 A new dependency is the last resort (the ladder: stdlib > platform > existing
  dep). If you add one, check its advisories; pin exact versions on security-critical
  paths (auth/crypto/untrusted-input parsing) and check the version the lockfile
  actually resolves. Install-time surface: scripts, `binding.gyp` `<!(`, `.pth`/
  `sitecustomize`, release age. Pin actions by SHA and base images by digest; workflows
  get narrow `permissions:`, the checkout ref never comes from an input, and no
  `pull_request_target` checks out PR code, no `workflow_run` trusts artifacts from a
  fork run, and no self-hosted runner takes fork PRs. Workflows, `.claude/`,
  `.vscode/tasks.json`, `AGENTS.md`, `CLAUDE.md` and a repository's `.git/config` are
  executable code: touch them only when the task asks, as a separate change. A tool that
  opens an untrusted tree runs nothing in it (git, linters, language servers) before the
  trust decision; when it must, git runs with `core.fsmonitor` and hooks disabled,
  Python runs with `-I`, and binaries are not resolved from the tree. A fork records,
  for each upstream security fix, whether it was taken or does not apply.

**Observability and contracts (G16-G18)**
- G16 Leave no silent failure points: every error branch gets ONE log line with context
  (correlation/IDs yes, PII/secrets no). Security events (login failures, permission
  denials, secret reads/decrypts, bulk exports, token creation) leave a trail with actor
  and IP.
- G17 When touching an API surface, copy the existing contract: same error shape, same
  status codes, same naming. Never create a second shape for the same concept.
- G18 At module boundaries, assign each responsibility to ONE side and make it visible
  (who validates, who retries, who owns the transaction). If both sides do it, delete
  one; if neither does, close the gap. The same check (expiry, type, authorization,
  limit, integrity) goes through one shared function on every entry path (REST/WS,
  sync/async, sibling APIs, every load path of a bundle or plugin). A threshold, flag or
  limit is defined once; two flag sets of the same integer type get distinct types so
  one can't be written where the other belongs. Lists that are paired by position are
  ordered by the same trusted key, or paired by explicit ID. Every security option the
  docs or `--help` promise has the code that enforces it and a test that shows it
  refusing; a parsed but unused option is worse than none.

**Tests and closing (G19-G20)**
- G19 If you wrote a branch/parser/money/security path, write the smallest failing test
  in the same session; at least one non-happy-path assert. No tests for trivial
  one-liners (YAGNI applies to tests too). In a security fix, the original PoC becomes a
  regression test and you search sibling APIs for the same pattern. Parsers get one test
  with a structurally valid file carrying a hostile field (index, offset, alignment).
  Send `[0]`, `0`, `true`, `null`, `{}` and an empty string as a credential: the DB
  lookup must never be called and no role may come back. Message handlers get a message
  from a foreign origin; deep-link handlers get a symlinked or unusual file type; local
  servers get a GET with a foreign Origin and Host; archive extractors get a `../` entry
  and a symlink entry; filters get the same data in a different shape (a list of pairs
  instead of a dict); trust checks get a case-variant path on a case-insensitive file
  system. A crash found under a sanitizer is checked again in a release build.
- G20 Before finishing, self-scan (≤2 min, no tools): look at your diff, pick the rules
  it touches, and give each a one-line "applied/clean". The report is a single line:
  `guard-20: [G1,G5,G11] applied; rest N-A`.

## Relationship to lazy-coding styles

A minimalism skill says shorten; guard-20 says what may never be shortened away:
validation at trust boundaries, failure paths, timeouts, resource release, idempotency.
On conflict, guard-20 wins; these are the classic "never simplify away" items.

## Relationship to audit-20

guard-20 does not replace the audit; run audit-20 ONCE at the final milestone (when the
user declares the project final, or asks for it). Code written to these rules makes most
passes come back CLEAN, so the audit closes cheap. Between iterations, don't run the
fleet: typecheck + tests + build + smoke are enough.
