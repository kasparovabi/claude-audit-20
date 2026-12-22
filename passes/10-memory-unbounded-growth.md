# Pass 10 - Memory & unbounded growth

Hunt for state that only grows: caches without eviction or TTL; collections appended to per-request at module/global scope; unbounded queues/buffers; loading entire datasets or files into memory to process a fraction; large object graphs retained by closures, listeners, or static references; per-user/per-session state never cleaned up. Also audit per-request expansion: for every decoder of untrusted input (decompression, multipart, base64, JSON/XML/YAML, image decode including multi-frame formats, header compression, decoding driven by a client-supplied charset or codec name), confirm that limits apply while decoding, cumulatively, to the decoded output size, element count (empty elements included) and nesting depth, including when Content-Length is absent; wire size or declared length alone is a finding. Allocations sized by a count or length field read from the input without a cap, and error lists that grow by one entry per rejected element, are findings. Also flag peer-fed queues that ignore backpressure. For each, state the growth driver (per request? per user? per day?) and the eventual failure mode.

## Output contract

One block per finding:

```
[P10] <SEVERITY> <file>:<line>
Claim: one-sentence concrete defect
Evidence: the code that shows it
Failure: growth driver (per request / per user / per day) and the eventual failure mode
Fix: the missing defense, named
```

SEVERITY: CRITICAL / HIGH / MEDIUM / LOW / NIT. If a finding depends on unseen code or config, tag it `NEEDS-CONTEXT` and name exactly what is missing.

End with one line: `P10: CLEAN | N-A (<reason>) | FINDINGS(<n>)`
