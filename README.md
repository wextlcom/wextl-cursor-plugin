# WEXTL for Cursor (Grok Build)

WEXTL runs workflows: a trigger, then steps (nodes) that work with your apps. This plugin connects Cursor (Grok Build) to the WEXTL MCP server at https://wextl.com/api/mcp. Ask Cursor (Grok Build) to build a workflow from your goal, connect your apps through a sign-in link, test it with real runs, schedule it and Go Live after you say yes. When a run fails, it finds the cause and fixes it with you.

Test runs show in your run history and use run credits. You don't need a plan to connect, build or test. Turning a workflow on needs a paid plan that includes MCP access.

## What it can do in your name

Cursor (Grok Build) acts with your WEXTL rights, in the one organization you pick, and only with the groups you allow when you connect. Its WEXTL tools can:

- **Send**: run your workflows and test their steps. A run sends data to the apps the workflow uses, for example a message, an email or a new record. It can also email an invitation to people you name.
- **Publish**: put a workflow live, turn it on or off, set when it runs, or go back to an earlier live version.
- **Delete**: delete workflows and their steps, credentials, databases and their rows, functions, structures, variables, webhooks, folders, tags and teams, or replace a draft. It can stop a run and cancel an invitation or an import.
- **Pay**: no tool pays or charges anyone. A workflow you build can use an app that moves money, such as a payment app, and a run does what its steps say.
- **Change access**: share a workflow or end a share, move items to another team, invite people, change organization and team roles, and remove members.

Some answers are written by another AI model, not by Cursor (Grok Build): Auto-fix (`fix_workflow`) writes a proposed fix for a failed run, and an AI Agent step set to the built-in model writes its output when a run or a test runs it. WEXTL runs these on models from Anthropic and OpenAI, uses your workspace AI credits, and a person approves a fix before it goes live.

The tools that delete or change access are marked as destructive, so Cursor (Grok Build) can ask you first. The server tells Cursor (Grok Build) to go live only after your yes. Connected apps in WEXTL shows what was done, and you can disconnect it at any time.

## Install

Install WEXTL from the Cursor (Grok Build) marketplace, or add the server by hand in mcp.json:

```json
{
  "mcpServers": {
    "wextl": {
      "url": "https://wextl.com/api/mcp"
    }
  }
}
```

1. Open ~/.cursor/mcp.json (every project) or .cursor/mcp.json (this project only).
2. Add the wextl entry and save.
3. In Cursor settings, under MCP, press the sign-in button next to wextl. Your browser opens WEXTL.

You sign in to WEXTL in your browser and pick the organization. You never paste a key.

## What is inside

- The WEXTL address. No keys, no tokens.
- Skills:
  - `wextl`: what WEXTL is and the rules your AI follows with it.
  - `build-workflow`: Build, test and put live a WEXTL workflow from a goal, and prove it works.
  - `connect-app`: Connect an app to WEXTL through a sign-in link, without any secret in the chat.
  - `fix-failed-run`: Find why a run failed, fix the workflow with the person, and prove the fix.
  - `review-pending-changes`: Show what changed in the draft of a workflow and put it live, or drop it, as the person decides.

Every file here is generated from WEXTL. A change made here is overwritten by the next release.

## Links

- Setup guide: https://wextl.com/docs/mcp
- Privacy policy: https://wextl.com/policy
- Terms: https://wextl.com/terms
- Support: support@wextl.com

## License

MIT, see LICENSE.
