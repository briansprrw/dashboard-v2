# Worker report (150 words max)

```
STATUS: done | partial | blocked
BRANCH: agent/<name> @ <short sha>
FILES: <list, or count + dirs>
CHECKS: <command> PASS|FAIL|NOT RUN (reason)   one per line
NEEDS_HOT_FILE_CHANGE: <file: what and why> | none
QUESTION: (zero or more)
  - q: <one sentence>
    options: A) ... B) ...
    recommend: A  because <short>
    blocks: <what cannot proceed>
    category: <naming|test-layout|scope|schema|auth|money|secrets|production|dependency|other>
NOTES: <only surprises>
```

Never include code, logs or file contents unless a check failed. Then only the failing lines.
