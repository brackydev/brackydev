# Audit prompt: before you copy a repo

## Short version (from the video)

```text
Before I copy this repo: audit it. What is outdated, risky or wrong? Rank by impact.
```

## Long version (copy-paste)

```text
I'm about to copy this repo (or use it as a reference) for a new project.
Before I do, audit it. Be skeptical: "it runs in production" does not mean it is correct.

Check:
1. Activity & ownership: when was the last meaningful commit? Is there a clear owner or maintainer? Signs it's abandoned?
2. Outdated dependencies & APIs: old or unmaintained packages, deprecated APIs, known-vulnerable versions, patterns that are no longer recommended.
3. State kept in memory that should be durable: queues, retries, scheduled jobs, sessions, caches, counters. What is lost on restart, deploy, crash or when running more than one instance?
4. Error handling & retries: swallowed errors, retries without limits or backoff, non-idempotent retries (double sends / double writes), missing timeouts.
5. Security: hardcoded secrets or keys, weak or missing auth/authorization, missing input validation, injection risks, sensitive data in logs.
6. Tests: do they test real behaviour and failure paths, or just exist? What important paths have no tests?

Output:
- A table ranked by impact (highest first) with columns:
  | # | Finding | Category | Impact (High/Med/Low) | Evidence (file:line) | How to verify | Copy? (Yes / Fix first / Don't copy) |
- Then a short list: "Safe to copy as-is" and "Do NOT copy".

Rules:
- Every finding needs evidence (file:line). No evidence, no finding.
- If you're not sure, write "not sure" and say what I should check. Don't guess.
- "How to verify" must be something I can actually do (a command, a test, a restart, a file to read).
```
