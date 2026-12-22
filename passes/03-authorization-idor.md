# Pass 03 - Authorization & IDOR sweep

Assume authentication works; audit only WHO may do WHAT. For every operation that touches a resource owned by a user/tenant/org: is ownership or role verified server-side, before the action, on every path (including bulk, batch, export, and admin variants)? Flag any object ID accepted from the client and used without an ownership check (IDOR). Flag privilege checks done client-side, after the effect, or only on the happy path. Presence of a client-supplied ID is never proof of ownership: every submitted ID (formsets, inline and list-editable forms, bulk endpoints) must resolve inside a principal-scoped query, and an unresolved ID must be rejected, never created. Treat every Server Action, RPC handler, MCP tool and test/preview/lint/debug/dry-run endpoint as public: it needs the same authorization as the action it simulates and an explicit anonymous branch that defaults to deny; process-spawning or config-executing endpoints need an admin role plus a server-side command allowlist. Flag auth helpers that reject only when a user is present and invalid. In transfers (points, credits, shares, invitations, ownership moves) the source account must come from the session; a source account or owner ID in the request body is a finding even when the destination is checked. Per-principal limits on personal data and quotas are authorization: every endpoint that returns the same records or fields (search, autocomplete/suggest, typeahead, export, preview, count, bulk lookup) must go through the same accounting and the same field filter; list each side endpoint and whether it does. Database-enforced authorization is in scope: every table created or exposed in an API-reachable schema needs row-level security, per-operation policies and per-table grants in the same migration. Flag USING (true) / WITH CHECK (true), policies reading user_metadata, WITH CHECK weaker than USING, `GRANT ... ON ALL TABLES` or `ALTER DEFAULT PRIVILEGES ... GRANT` to anon/authenticated/PUBLIC, views without security_invoker, and SECURITY DEFINER functions without `SET search_path = ''` or executable by anon. Shared caches are an authorization surface: for every response cache (page cache middleware, CDN, reverse proxy, framework directives such as `use cache`, memoization, HTTP-client caches), confirm the key includes every input that changes the output (viewer identity and authorization, draft/preview mode, locale, the final origin after redirects) or that authenticated responses are not stored at all; flag cached responses that carry Set-Cookie, keys built from truncated tokens, and hand-written Cache-Control/Vary strings where a framework helper exists. List every endpoint/operation you inspected with its verdict.

## Output contract

One block per finding:

```
[P03] <SEVERITY> <file>:<line>
Claim: one-sentence concrete defect
Evidence: the code or trace that shows it
Failure: the concrete bad outcome, and who observes it
Fix: the missing defense, named
```

SEVERITY: CRITICAL / HIGH / MEDIUM / LOW / NIT. If a finding depends on unseen code or config, tag it `NEEDS-CONTEXT` and name exactly what is missing.

Then the endpoint list: EVERY endpoint/operation inspected, each with its verdict (clean ones included).

End with one line: `P03: CLEAN | N-A (<reason>) | FINDINGS(<n>)`
