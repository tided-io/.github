## Summary

- What changed and why (one concise bullet per logical change).

## Gate

- Command run: `sh hack/ci.sh`, or, in a repository without a gate script, how you checked the change
- Result: `PASS` / `Not run (why)`
- Every number here has a command run this session behind it.

## Merge preconditions

- Base branch up to date, DCO sign-off on all commits, no `.github/workflows/`.

## Review

- Independent review status (or `Not yet reviewed`).

## Ledger

- Design, phase or changelog rows updated (or `No ledger change`).

## Checklist

- [ ] Conventional Commits (`git commit -s`), explicit staging, no attribution trailers
- [ ] No private terms, and the name is written TIDED in prose (the gate checks both where there is one)
- [ ] Clean-room rule upheld (no partner, sponsor, or employer names)
- [ ] Claims marked verified, reported, or inferred
