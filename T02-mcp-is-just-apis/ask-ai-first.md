# Ask AI first: what's underneath?

Use this before asking AI to "fix the connection" for the tenth time.

## Short version

```text
Before you suggest fixes: explain what's underneath this tool, and tell me which layer is failing.
```

## Long version (copy-paste)

```text
I'm trying to connect [TOOL / MCP SERVER] to [CLIENT], and it doesn't work.
Error / what I see: [PASTE ERROR OR DESCRIBE]

Don't give me fixes yet. First explain what's underneath:
1. What is this tool actually made of? (server, API, client, auth provider)
2. What are the possible routes to use it? (e.g. remote/hosted vs local, API vs app vs plugin)
3. For each route: how does auth work, what transport does it use, what has to be running, what has to be configured?

Then diagnose. Which layer is failing?
- Auth (login, token, SSO, permissions, seat/plan)
- Transport (URL, port, HTTP vs stdio, proxy, firewall)
- Server (is it running and listening?)
- Client config (right entry, reloaded, tools visible?)
- Policy (something my company blocks on purpose)

Output:
- The layers as a short list, with how to check each one (a command, a setting, a screen).
- Your best guess of the failing layer, with the evidence for it.
- Alternative routes that skip the failing layer, if any exist.
- Only then: concrete next steps.

Rules:
- If you're not sure, say "not sure" and tell me what to check. Don't guess.
- Don't repeat a fix I already said didn't work. Change the layer, not the wording.
- Point to the official docs for any setup step you give me.
```
