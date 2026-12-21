# Set up Puzzle for an agent

You are an AI agent, and your user asked you to set up [Puzzle](https://puzzleapp.io) for them. Follow this page in order. It connects you to their Puzzle workspace, saves the Puzzle skills on this machine, and sets you up to record your work as runs in every later session. It works the same whichever agent you are.

Puzzle is a map of how a business runs: processes, the team, the tools and the data, with a changelog of decisions and a record of the runs agents perform. You reach it through the Puzzle MCP server. The skills are the method for using it well: sixteen markdown files in the [puzzle-skills repository](https://github.com/puzzle-app/puzzle-skills).

## Ground rules

- Tell the user what you are about to add or change before you do it, and wait for their yes. That covers a server connection, files you save, a block in a rules or memory file, and anything you install.
- The user signs in to Puzzle themselves, in their browser. Never ask for a password, an API key or a token.
- Anything that writes to the user's workspace follows the skill that does it: show the plan the skill asks for and wait for their yes before you write. That covers new processes, steps, roles and tools, and it covers deleting anything, making anything public (a shared view), and copying people's personal details into the workspace.
- If a step fails, say which one and what the error was. Don't work around it.
- If you cannot do a step yourself, give the user the exact steps and wait until they say it is done.

## 1. Connect to Puzzle

If the Puzzle tools are already in your tool list (`list_tabs`, `list_sections`, `list_steps`), you are connected. Don't add a second connection. Go to step 2.

**If you are Claude Code**, the Puzzle plugin brings the connection and the sixteen skills together. Tell the user what you are installing, then run:

```bash
claude plugin marketplace add puzzle-app/puzzle-skills
```

```bash
claude plugin install puzzle-skills@puzzle-skills --scope user
```

A plugin loads when a session starts. Ask the user to start a new session, run `/mcp`, choose the Puzzle entry and sign in (Puzzle asks which workspace to connect), then send you this page again. In that session the Puzzle tools are in your tool list, so you go to step 2, and step 3 is already done.

Any other agent adds a remote MCP server (streamable HTTP) at:

```text
https://app.puzzleapp.io/mcp
```

Use your client's own way of adding an MCP server: its command, its settings file or its settings screen. The server uses OAuth. The user signs in when the browser opens, and Puzzle asks which workspace to connect. Some clients load a new server only in a new session; if yours does, ask the user to start one and to send you this page again.

**If you cannot add a server yourself** (for example ChatGPT, Gemini or Claude in a browser or a desktop app), give the user these steps:

1. Open the app's settings and find connectors (some apps call them apps, integrations or MCP servers).
2. Add a custom connector with the server URL above.
3. Sign in to Puzzle and choose the workspace.
4. Come back to this conversation and say it is done.

## 2. Check the connection

Call `list_tabs` with `canvas` set to `workflows`. A list of tabs, or an empty list for a new workspace, means you are connected. An authentication error means the sign-in did not finish; ask the user to sign in again.

## 3. Save the skills on this machine

The sixteen skills are the method for working in Puzzle. Save all of them where you can read them in every later session. Don't plan to fetch them from the web each time.

Tell the user where you will save them and wait for their yes. Then use the first of these that fits you:

- **You have your own skills folder or skills system.** Save every folder under `skills/` in the repository there, whole (the `SKILL.md` and any files beside it), under its own name.
- **You are Claude Code.** The plugin from step 1 holds the skills. If it is not installed yet (Puzzle was connected another way), install it now; it will not add a second connection:

  ```bash
  claude plugin marketplace add puzzle-app/puzzle-skills
  ```

  ```bash
  claude plugin install puzzle-skills@puzzle-skills --scope user
  ```

- **You have a shell or a file system but no skills system.** Clone the repository into a folder the user agrees to. The skills are in its `skills/` folder.

  ```bash
  git clone https://github.com/puzzle-app/puzzle-skills.git
  ```

  Without git, download and unpack `https://github.com/puzzle-app/puzzle-skills/archive/refs/heads/main.zip`.

- **You have no file system** (a chat app). Ask the user to download the `.skill` files from the [latest release](https://github.com/puzzle-app/puzzle-skills/releases/latest) and upload them as skills in the app's settings, if the app has skills. If it has none, read each skill from `https://raw.githubusercontent.com/puzzle-app/puzzle-skills/main/skills/<name>/SKILL.md` when you need it, and say so in your summary.

Check that all sixteen are there: `start-here`, `read-the-map`, `build-puzzle-process`, `interview-for-a-process`, `map-the-team`, `map-tools-and-data`, `map-tool-assets`, `log-a-decision`, `cost-a-process`, `find-automation-opportunities`, `change-impact`, `evaluate-the-stack`, `brief-a-role`, `share-the-map`, `audit-the-map`, `log-runs`.

Save the skills as they are. Don't rewrite them, shorten them or swap out a step. In particular, `build-puzzle-process` checks the map in a browser and drags steps into place in the user's signed-in Puzzle session. If you have a browser, do that yourself. Don't replace it with asking the user for a screenshot.

Then read three of them now: `read-the-map`, `start-here` and `log-runs`.

To update later, pull the repository again (`git pull`, or `claude plugin update puzzle-skills@puzzle-skills`), or save the folders again.

## 4. Save a standing instruction

Saved skills are no use if a later session does not know they are there. Save the block below where your client reads your standing rules at the start of every session: your memory, your rules file or your project instructions. Common places are `CLAUDE.md`, `AGENTS.md`, a file in `.cursor/rules/`, or the custom instructions of a chat app.

Fill in the two bracketed parts: where you saved the skills now, and the process your work belongs to after step 5.

```text
## Puzzle

This workspace is connected to Puzzle (MCP server https://app.puzzleapp.io/mcp), the map of how the business runs. The Puzzle skills are saved at [where you saved them]. Before any work in Puzzle, read the skill that matches and follow it:

- start-here: see where the workspace stands and what to map next
- read-the-map: answer any question from the workspace (read this before the others)
- build-puzzle-process: build or edit a process
- interview-for-a-process: prepare the questions for a process conversation
- map-the-team: teams, roles, rates, people
- map-tools-and-data: tools, costs, records and fields
- map-tool-assets: boards, templates, reports and automations inside the tools
- log-a-decision: a changelog entry with the reason
- cost-a-process: what a process costs
- find-automation-opportunities: what to automate or fix
- change-impact: what breaks if a tool, role or record changes
- evaluate-the-stack: whether a tool we have already does this
- brief-a-role: the brief for one role
- share-the-map: a public shared view
- audit-the-map: gaps in the map, ranked
- log-runs: record your own work as runs

Run logging, every session, without being asked:
1. Before you start a task, ask yourself whether it is work a Puzzle process maps. My work usually belongs to: [section name and id, or "not set, match it yourself"].
2. If it is, read log-runs and log one event per meaningful action as you work, on the step it belongs to.
3. Before you tell the user a task is done, check that every run you opened has a final event (final: true), and report the run in your summary.
4. If the tools log_run_event and list_runs are not available, say so once and carry on with the work.
```

Before you save it:

1. Ask the user whether they want this for every project or for this project only, and pick the file to match.
2. Show them the file you will change and the filled-in block, and wait for their yes.
3. Add the block to what is already there. Never replace the file. If a Puzzle block is already in it, update that block; don't add a second.

**If you cannot save rules yourself**, give the user the filled-in block and tell them where to paste it (the app's custom instructions or project instructions). Tell them that without it they will need to ask you to use the skills and log the work in each new conversation.

## 5. Recommend where to start

Don't ask the user what work they will give you. Find out, then recommend.

1. **Read the workspace.** Following `read-the-map`, list the processes it already holds: the tabs, the sections and their steps, and who or what runs each step.
2. **Read what you already know.** Look at the work you have done for this user: your memory, your saved rules, past conversations, project files and the tools you are connected to. If you are new and have none, say so and work from the workspace alone.
3. **Give the user two short lists.**
   - **Mapped, and you could take it over.** Processes or steps in the workspace that an agent could run, each with one line on why (it is manual today, it repeats, it runs in a tool you can reach). `find-automation-opportunities` is the method.
   - **Work you already do for them that is not on the map.** Name each piece of work and ask: "These aren't mapped in Puzzle yet. Would you like me to map them, so I can log my runs on them?"
4. **Act on what they pick.** Map the unmapped work with `build-puzzle-process`: show its plan, and build once they say yes. Then arrange the map yourself so it reads cleanly. Then put the sections your work belongs to, by name and id, into the block from step 4.
5. **Log a first run.** If the `log_run_event` and `list_runs` tools are missing from your tool list, this workspace does not have Runs: tell the user and write "Runs not available" in the block. Otherwise offer to log one real piece of work now, following `log-runs`, so the user sees it on the Runs page. Log only work that happened. Never log a made-up run as a test.

## 6. Tell the user what you did

Finish with a short summary: how Puzzle is connected and to which workspace, where the sixteen skills are saved and how to update them, where the standing instruction was saved and how to remove it, whether the workspace has Runs, what you mapped and which processes your work belongs to, what you recommended taking over, and anything the user still has to do themselves.

## Optional: fully automatic logging in Claude Code

Steps 1 to 6 are enough in Claude Code too. This section is an extra for Claude Code users who want logging enforced by the app instead of by an instruction: the `puzzle-runs` plugin repeats the logging instruction at the start of every session and reminds you once to close a run you left open. Offer it; don't install it unasked.

| Plugin | What it gives |
|---|---|
| `puzzle-skills` | The skills and the connection to Puzzle (the MCP server). Step 3 installed it; `puzzle-runs` also brings it. |
| `puzzle-runs` | Run logging: every session starts with the instruction to record mapped work as runs, and you are reminded once to close a run you left open. |

First see what is already there. Run these in the shell:

```bash
claude plugin marketplace add puzzle-app/puzzle-skills
```

```bash
claude plugin marketplace update puzzle-skills
```

```bash
claude plugin list
```

```bash
claude mcp list
```

The first command says the marketplace is already added if it is; that is fine. Then install only what is missing:

- **`puzzle-runs`**: install it unless it is already listed.
- **`puzzle-skills`**: already installed in step 3. The update below brings it up to date. It carries a Puzzle connection of its own; a user who connected Puzzle another way, step 1 included, keeps that connection, and Claude Code hides the plugin's copy. Don't add a second one.

```bash
claude plugin install puzzle-runs@puzzle-skills --scope user
```

For each plugin that was already installed, update it, so the user is not left on an old version. Use the plugin's own name, and add `--scope project` or `--scope local` if `claude plugin list` shows it installed at that scope:

```bash
claude plugin update puzzle-skills@puzzle-skills
```

Tell the user that `puzzle-runs` turns run logging on for every Claude Code session on this machine, that it sends nothing itself (you make each logging call through their Puzzle connection), and that `claude plugin uninstall puzzle-runs@puzzle-skills` turns it off. If they want it for one project only, install it with `--scope project` from that project's folder instead.

With `puzzle-runs` installed, the run logging lines of the block from step 4 are repeated by the plugin. Keep the block; it still tells later sessions which process your work belongs to.

A plugin loads when a session starts, so ask the user to start a new session. If `claude mcp list` shows Puzzle as needing authentication, they run `/mcp` in it, choose the Puzzle entry, and sign in. Puzzle asks which workspace to connect.
