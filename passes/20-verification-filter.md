# Pass 20 - Verification & false-positive filter (always run last)

Input: all findings from previous passes plus the code. For each finding:

- Locate the citation; a mismatch means REJECTED unless you can relocate it.
- Attempt to falsify it: an existing guard, validation, type constraint, or framework behavior that already prevents the problem means REJECTED, with the disproving location cited. A rejection holds only if you can show both (a) the guard checks the same representation the sink consumes (decoded size, not wire size; compiled program, not source pattern; exact type, not truthiness or presence; every entry point, not one) and (b) any framework guard you rely on exists in the resolved version, at or above its fix floor. If you cannot show both, the finding is UNVERIFIED.
- Findings that depend on unseen code remain UNVERIFIED, with the exact files needed.
- A "the input is validated" rejection needs the validator to bound the specific field the sink uses (this index against this table, this offset against this buffer, this host against the parsed URL); a file or request that passes a format or schema validator can still carry a hostile field. A "the limit already applies" rejection needs the limit on the same endpoint, not on a sibling that returns the same data.
- For findings in vendored or third-party code, check the upstream default branch, release branches and unreleased tags before scoring: a fix that exists upstream turns the remedy into an upgrade (still CONFIRMED for the resolved version); a released fix that covers only the functions it names leaves the siblings CONFIRMED. Long-standing upstream code is often already reported privately; record "may be known upstream" instead of claiming the defect is new.

Merge duplicates across passes; keep the best writeup. Re-score severity conservatively: CRITICAL only if you can articulate the concrete failure yourself. High attack complexity alone (memory exhaustion, error-path timing, an unusual but reachable configuration, no public exploit) is not a reason to downgrade. You may not add new findings.

## Output contract

Exactly three sections:

```
## CONFIRMED (sorted by severity)
[P<NN>] <SEVERITY> <file>:<line> - claim + why falsification failed

## UNVERIFIED (with required context)
[P<NN>] <file>:<line> - claim + the exact files/facts needed

## REJECTED (one-line reasons)
[P<NN>] <file>:<line> - reason, with the disproving location cited
```

End with one line: `P20: CONFIRMED(<n>) UNVERIFIED(<n>) REJECTED(<n>)`

The gate downstream of this pass: the work reaches 20/20 only when all 20 passes executed AND this CONFIRMED section is empty (after fixes and re-runs). Do not soften a finding to empty the section; findings leave CONFIRMED only through a code fix or an explicit user waiver recorded upstream.
