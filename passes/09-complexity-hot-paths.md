# Pass 09 - Algorithmic complexity & hot paths

Identify the paths most frequently executed or handling the largest data (request handlers, loops over collections, serialization). For each, state the load model you assume ("N items per request, M concurrent"), then flag: nested iteration over unbounded data, linear scans inside loops (accidental O(n²)), repeated recomputation of invariants, redundant serialization/parsing round-trips. Collections whose size an attacker sets within one request (form fields, header tokens, JSON arrays, multipart parts, nested references) are hot paths regardless of traffic: flag linear lookups (FormData.get/getAll/delete, find, indexOf, includes, splice, repeated header re-parsing, re-parsing again in error paths) inside loops over them, and missing count/depth caps. A byte limit does not bound super-linear CPU. Fixed regexes with nested or overlapping quantifiers applied to attacker input are in scope too (catastrophic backtracking). For these, the scale is the largest payload the size limit admits, and they are never NITs. Every finding must state the scale at which it starts to hurt; patterns that never see scale are NITs.

## Output contract

One block per finding:

```
[P09] <SEVERITY> <file>:<line>
Claim: one-sentence concrete defect, with the assumed load model
Evidence: the code that shows it
Failure: the scale at which it starts to hurt, and what the user/system experiences
Fix: the missing defense, named
```

SEVERITY: CRITICAL / HIGH / MEDIUM / LOW / NIT. Patterns that never see scale are NITs; attacker-sized collections never are. If a finding depends on unseen code or config, tag it `NEEDS-CONTEXT` and name exactly what is missing.

End with one line: `P09: CLEAN | N-A (<reason>) | FINDINGS(<n>)`
