# T02 · MCP is just APIs

> AI gives you answers. Understanding the tech gives you options.

## The story

A developer on my team lost a whole day to one connection: he couldn't connect the Figma MCP server. Our Figma login goes through Active Directory (SSO), so he had no token for the remote connection. He asked AI again and again. After a full day he came to me: "We need to talk to security." I asked one question: why not run the MCP server locally? So I ran it locally, through the MCP server the Figma desktop app serves on your own machine. It worked.

## Why this matters

- **MCP isn't magic.** An MCP server is a described set of tools sitting on top of normal APIs. Know that, and you know where to look.
- **There's often more than one route.** The remote route can be blocked by SSO or company policy while a local route (here: the Figma desktop app) still works.
- **Asking the same question harder doesn't help.** Asking a better question about the layer underneath does.

## Try it: Figma's local (desktop) MCP server

Steps from Figma's official docs (checked 2026-12-18). If anything looks different, the docs win.

**You need:** the Figma desktop app (up to date) and a **Dev or Full seat** on a Professional, Education, Organization, Government or Enterprise plan.

1. **Open the Figma desktop app** and make sure it's up to date.
2. **Open (or create) a Figma Design file.**
3. **Switch to Dev Mode** with nothing selected: toolbar toggle or `Shift` + `D`.
4. **In the right sidebar, under "MCP server", click "Enable desktop MCP server".** A confirmation shows when it's running. The server lives at:

   ```text
   http://127.0.0.1:3845/mcp
   ```

5. **Connect your client** (pick one):

   **Claude Code**: run this, restart Claude Code, then type `/mcp` to confirm it's listed.

   ```bash
   claude mcp add --transport http figma-desktop http://127.0.0.1:3845/mcp
   ```

   **VS Code**: Command Palette → `MCP: Add Server` → `HTTP` → enter `http://127.0.0.1:3845/mcp` → server ID `figma-desktop` → save globally or for the workspace. Open chat in **Agent** mode and type `#get_design_context` to check the tools show up.

   **Cursor**: Command Palette → **Cursor Settings** → **Tools & MCP** → **Add Custom MCP**, paste the config below, save.

   **Other clients** (generic config from the docs):

   ```json
   {
     "mcpServers": {
       "figma-desktop": {
         "url": "http://127.0.0.1:3845/mcp"
       }
     }
   }
   ```

6. **Refresh or restart the server in your client.** If it fails or no tools appear, check the server is still enabled in the Figma desktop app (VS Code: restart both Figma and VS Code).

**Good to know (from the docs):**

- Figma recommends the **remote** server (`https://mcp.figma.com/mcp`) for most users; it has the most features. The desktop server is meant for specific organization and enterprise needs.
- The remote server asks you to **sign in with your Figma account** in the browser the first time. The desktop server runs inside the desktop app; its setup page lists no separate sign-in step.
- The desktop server has fewer tools (e.g. no writing to the canvas). Core read tools like `get_design_context`, `get_metadata`, `get_screenshot` and `get_variable_defs` work on both. Full list in the docs.
- The Figma app must stay open with the server enabled while you use it.

## Debug checklist when MCP won't connect

Find the failing layer first. Then fix that layer.

1. **Server:** is it actually running? (Desktop: app open, file open, server enabled.) Something listening on the URL?
2. **URL & transport:** exact URL, including the path (`/mcp`)? Client set to HTTP, not stdio?
3. **Client config:** did you reload/restart the client after adding it? Does the client list the server and its tools (`/mcp`, tool picker)?
4. **Auth model:** remote = account sign-in / token through the browser. Local = runs inside the Figma desktop app (its setup page lists no separate sign-in step). If remote auth is what fails, try the local route.
5. **Access:** right seat and plan for the feature you're using?
6. **Corporate policy:** proxy, firewall, blocked plugins or SSO rules. Go to security **after** you know which layer fails, with that layer named.

Stuck? Use [`ask-ai-first.md`](./ask-ai-first.md) to make the AI explain the layers before it guesses fixes.

## MCP in 30 seconds

MCP is a dictionary for AI. The server says: "Here are my tools. Call this with these inputs, expect this back." Behind each tool is a plain API call.

> Illustrative only. A made-up tool definition to show the idea, **not** Figma's real schema.

```json
{
  "name": "get_frame",
  "description": "Return the layout and styles of one frame.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "frameId": { "type": "string", "description": "ID of the frame" }
    },
    "required": ["frameId"]
  }
}
```

The AI reads this, decides to call `get_frame` with a `frameId`, and the server turns that into a normal API request. No magic, just a contract.

## Sources

Official Figma developer docs, checked 2026-12-18:

- Figma MCP server overview: https://developers.figma.com/docs/figma-mcp-server/
- Set up the desktop server: https://developers.figma.com/docs/figma-mcp-server/local-server-installation/
- Set up the remote server: https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/
- Tools and prompts: https://developers.figma.com/docs/figma-mcp-server/tools-and-prompts/

## Tell me what happened

What tech are you treating like magic? Tried it, got it connected, or found the layer that was failing?
👉 [Tell me what happened](https://github.com/brackydev/brackydev/issues/new?template=tried-it.yml)
