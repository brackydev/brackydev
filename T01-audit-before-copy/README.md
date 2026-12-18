# T01 · Audit before you copy

> Running in production doesn't mean correct.

## The story

A frontend dev on my team asked AI to write his first backend service and gave it an old internal repo as the "best practice" example. The AI copied everything, bugs included. In code review, the AI flagged the email retry: the queue lived in memory, so a server restart would wipe every pending email. He checked, and the AI was right. That repo had been running in production for two years. Its last commit was two years ago, and nobody owned it.

## Why this matters

- **Running in prod ≠ correct.** "It works" often just means "nobody looked."
- **Copied patterns copy bugs.** When you hand AI a reference repo, it reproduces the mistakes too.
- **In-memory retry queues lose work.** Restart, deploy or crash, and every pending job is gone without an error.

## Try it

1. **Pick the repo** you're about to copy or use as a reference.
2. **Run the prompt** from [`audit-prompt.md`](./audit-prompt.md) with that repo in context (short version for a quick pass, long version for a real audit).
3. **Verify the top findings yourself.** Open the file, reproduce it, read the code. Prove the AI right, or prove it wrong. Don't dismiss it.
4. **Decide what NOT to copy.** Write the list down before you start building.

## The bug pattern (illustrative)

> Generic example of the pattern, not the code from the story.

```ts
// ❌ Pending work lives only in process memory
const retryQueue: Email[] = [];

async function sendEmail(email: Email) {
  try {
    await mailer.send(email);
  } catch {
    retryQueue.push(email); // restart = gone
  }
}

setInterval(async () => {
  const batch = retryQueue.splice(0);
  for (const email of batch) await sendEmail(email);
}, 60_000);
```

**Fix direction:**

- **Persist pending jobs** before you try to send: a DB table (`status`, `attempts`, `next_retry_at`) or a durable queue.
- **Make retries idempotent** (e.g. an idempotency key per email) so a retry after a crash doesn't double-send.
- **Cap and surface failures:** max attempts, backoff, and a dead-letter state someone actually looks at.

## Tell me what happened

Tried it? Found something real, found nothing, or it didn't work for you?
👉 [Tell me what happened](https://github.com/brackydev/brackydev/issues/new?template=tried-it.yml)
