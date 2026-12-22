# Pass 15 - Dependency & supply chain review

From manifests and lockfiles: flag dependencies that are unused (declared but never imported), duplicated across the tree in conflicting versions, abandoned or archived upstream, or pulled in for one trivial function. Check for install-time script execution and typosquat-suspicious names. Identify which dependencies sit on security-critical paths (auth, crypto, parsing untrusted input); these deserve version pinning and priority updates. If an advisory tool is available (osv-scanner, npm audit, pip-audit, composer audit, GHSA lookup), run it keyed on GHSA/OSV; CVE-keyed feeds lag and miss silent fixes. For dependencies on security-critical paths, confirm the fix is actually present in the resolved vendor code instead of trusting advertised version ranges. Mark version-vulnerability claims NEEDS-CONTEXT with the exact package@version only when no tool is available.

Check resolved versions in the lockfile, not manifest ranges, against the runtime inventory in the scope brief (runtime and base image versions, bundled native libraries such as sharp-libvips or Pillow wheels, vendored trust stores such as certifi). Install-time execution includes lifecycle scripts, binding.gyp `<!(`/`<!@(` (implicit node-gyp rebuild), wheel `*.data/purelib` .pth or sitecustomize files, prepare scripts of git dependencies, and lockfile entries with non-registry resolved URLs or integrity changes without a version change. Hash pins must be stored independently of the release; a checksums file inside the same mutable release proves nothing.

CI/CD and agent configuration are code in scope whenever present or touched. In .github/workflows: actions pinned by commit SHA, a top-level least-privilege `permissions:` block, checkout repository/ref never taken from inputs or vars, no pull_request_target that checks out PR code, no untrusted data written to $GITHUB_ENV/$GITHUB_PATH, publish secrets only in reviewer-protected environments or OIDC trusted publishing bound to immutable IDs, no curl-to-shell, no plain-HTTP or bare-IP endpoints, no `workflow_run` job that trusts artifacts from a fork run, no label-gated job that checks out a ref which can change after labeling, no self-hosted runner reachable from fork PRs. Dockerfiles and release scripts get the same review. Agent/IDE files (.claude/, .cursor/, .vscode/tasks.json with runOn folderOpen, CLAUDE.md, AGENTS.md, .npmrc): any diff to these paths gets a content review whoever the author is, and a file whose content does not match its extension (a 'font' executed by node) is a finding. A repository's own `.git/config` is executable too: flag code that runs git, linters, language servers or interpreters inside an untrusted tree before the trust decision, git invoked there without `core.fsmonitor` and hooks disabled, Python run there without `-I`, and binaries resolved from that tree. For forks and vendored copies, list the upstream security fixes since the fork point and whether each was taken. Restarts, image rebuilds, snapshot regeneration and credential rotation go to the report's OPS-ACTION list, not into findings.

## Output contract

One block per finding:

```
[P15] <SEVERITY> <manifest/lockfile>:<line or package>
Claim: one-sentence concrete defect
Evidence: what shows it (import search result, version tree, upstream status)
Failure: the concrete risk this creates
Fix: the action, named (remove / dedupe / pin / replace / audit)
```

SEVERITY: CRITICAL / HIGH / MEDIUM / LOW / NIT. Version-vulnerability claims: verified with an advisory tool when one is available; otherwise `NEEDS-CONTEXT` with the exact `package@version` to check.

Then: the list of dependencies on security-critical paths (auth, crypto, untrusted-input parsing).

End with one line: `P15: CLEAN | N-A (<reason>) | FINDINGS(<n>)`
