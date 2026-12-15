# Sidekick Hero — demo videos and help-center guides from your coding agent

**Free to use, not open source.** You can install and run it at no cost. The
code is proprietary and you may not redistribute it (see [Licence](#licence)).

## Video tool

Ask Claude Code, Codex or Cursor for a demo video of a feature. The agent opens
your running app, does the task, and gives you a 1920×1080 MP4 with captions,
zooms and a cursor. **Recording is free and needs no Sidekick account**, and so
does `--mask`, which covers your users' data on every frame. It runs on your
machine; only a masked video sends each frame's layout to Sidekick to decide what
to cover.
[sidekickhero.co/video-tool](https://www.sidekickhero.co/video-tool)

**Claude Code**

```sh
claude plugin marketplace add SideKickHero/mcp
claude plugin install sidekickhero@sidekickhero
```

**Cursor**: `.cursor/mcp.json`

```json
{
  "mcpServers": {
    "sidekickhero": {
      "command": "npx",
      "args": ["-y", "@sidekickhero/mcp@latest"]
    }
  }
}
```

**Codex**: `~/.codex/config.toml`

```toml
[mcp_servers.sidekickhero]
command = "npx"
args = ["-y", "@sidekickhero/mcp@latest"]
tool_timeout_sec = 600
```

Recording needs Playwright in the project
(`npm i -D playwright && npx playwright install chromium`). Then ask your agent:

```
Use Sidekick Hero to record a video of the export flow.
```

In Claude Code you can also type
`/sidekickhero:video "export last month's closed orders" --url http://localhost:3000`.
Options are in [Tutorial videos](#tutorial-videos).

## Free without an account

| Free, no sign-up | Needs a free Sidekick account |
|---|---|
| `video`: record and render tutorial videos | `video --guide` and `--attach`: follow a saved guide, put the video in it |
| `video --mask`: cover names, emails and other user data on every frame | `analyze_app`'s writing brief |
| `help`, `login`, `logout`, `problem-reports` | Every other command: guides, help center, in-app agent, messages, release notes |
| `analyze_app`: the routes, labels and form fields it reads from your code | |
| `verify_ui_strings`, `browser_setup` | |

## Help-center guides

Write and record your help center from inside Claude Code, Codex, Cursor or
VS Code. The agent reads your codebase for the real routes and on-screen
labels, records each flow in a browser window you can watch, and saves the
result as step-by-step guides in your Sidekick Hero workspace — ready to publish
as a help center or an in-app agent.

It also turns **Codex Capture** screenshots into guides, and writes **in-app
messages** and **release notes**. These need a Sidekick Hero account.

Install it in your coding agent first (see [Setup](#setup) below). Then, in the
project you want documented:

```
/sidekickhero:login
/sidekickhero:explore http://localhost:3000
```

## Setup

One install gives you every command, the video tool included.

**Claude Code, Cursor, Codex**: use the snippets in [Video tool](#video-tool).
For Cursor, `~/.cursor/mcp.json` instead of `.cursor/mcp.json` installs it for
every project. The npm snippets use `@latest`, so the editor starts the newest
release each time it launches it.

**VS Code**: `.vscode/mcp.json`:

```json
{
  "servers": {
    "sidekickhero": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@sidekickhero/mcp@latest"]
    }
  }
}
```

> **No tools and no error?** Almost always `npx` not being on PATH — an editor
> launched from the Dock or Spotlight does not read your shell profile, and a
> version manager puts `npx` there. Use the absolute path, which `which npx`
> prints.

## Requirements

- Node 20 or later.
- No account for `video`, `help`, `login`, `logout` and `problem-reports` (see
  [Free without an account](#free-without-an-account)). Everything else needs a
  free Sidekick Hero account with a verified email. Those commands' instructions
  are served by Sidekick, so they need a network connection; `video` carries its
  own.
- Playwright, only for the commands that drive a browser (`explore`, `flow`,
  `redo-flow`, `video`):

  ```sh
  npm i -D playwright && npx playwright install chromium
  ```

## Commands

Every command is `/sidekickhero:<name>`. `/sidekickhero:help` prints this list
from the plugin you have installed, so it is always right for your version.

| Command | Arguments | Needs | What it does |
|---|---|---|---|
| `help` | — | — | Show every Sidekick command and what it needs |
| `login` | — | — | Sign in to your Sidekick account (in a browser) |
| `logout` | — | — | Sign out of Sidekick on this machine |
| `problem-reports` | `[on\|off]` | — | Show or set whether problem reports are sent to the Sidekick team |
| `explore` | `<url>` + options | account, browser | Open the app in a browser and learn how it works |
| `flow` | `"<task>"` + options | account, browser | Create one flow by doing it in the browser |
| `redo-flow` | `"<flow title or id>"` + options | account, browser | Record a saved flow again, replacing its steps in place |
| `update-flow` | `"<flow title or id>" "<what to change>"` | account | Change a saved flow from an instruction, without recording it again |
| `audit` | `[path \| <url>]` + options | account (browser with a URL) | Compare the code or the running app with current flows and check for gaps. With a URL it opens the app, waits for you to sign in, maps it, and lists the pages no guide covers |
| `intro` | `[name]` | account | Write the "What is X?" and "Why X?" guides for this application |
| `features` | `[name]` | account | Write the "Key Features" guide for this application |
| `import` | `<file\|folder\|url>` | account | Import a markdown file, a folder of them, or a web page as guides |
| `welcome-guide` | `[faq\|bot]` | account | Generate the Help Center's Welcome guide |
| `build-help-center` | `[--all] [--template <name>] [--no-brand] [--overwrite-brand] [--style <pack>] [--no-organize] [--context "<how to group>"] [--welcome-guide\|--no-welcome-guide]` | account | Publish the workspace's flows so the help center goes live |
| `organize-help-center` | `[--force] [--apply] [context…]` | account | Organize the help center's flows into categories with AI |
| `build-agent-widget` | `[--apply] [--agent-page [<name>]] [--no-brand] [--overwrite-brand] [--no-organize] [--context "<how to group>"] [--welcome-guide\|--no-welcome-guide]` | account | Build the agent and add its widget to the app's layout |
| `organize-agent-widget` | `[--apply] [context…]` | account | Organize the agent widget's flows into categories with AI |
| `redo-enhance-images` | `<flow-id>\|--all [--keep-style]` | account | Redraw the placeholders on saved flows with the workspace's current style |
| `backoffice` | `[flows\|help-center\|agent\|home]` | account | Open the Sidekick backoffice (dashboard) in the browser |
| `workspaces` | — | account | List the workspaces on your Sidekick account |
| `workspace` | — | account | Show the current Sidekick workspace |
| `use-workspace` | `<workspace id or name>` | account | Switch to another Sidekick workspace |
| `create-workspace` | `[name]` | account | Create a new Sidekick workspace (if the plan and your role allow it) |
| `writing-style` | `[pack\|default]` | account | Show or set the writing style guides and captions are written in |
| `workspace-memory` | `[on\|off]` | account | Use or ignore the workspace memory when writing guides |
| `safety-level` | `[read-only\|safe-forms\|full-auto]` | account | Set what the agent may do while exploring an application |
| `focus-level` | `[original\|highlight\|focus]` | account | Set how much of each screen is masked in recorded flows |
| `logo-rule` | `[on\|off]` | account | Show or set the logo rule (keep the app's logo readable) |
| `use-account` | `[account-id-or-name]` | account | Switch to another Sidekick account you belong to |
| `message` | `[type] <what to show, to whom, where and how>` | account | Create an in-app message (announcement, tour, survey, hotspot…) from a plain description |
| `release-note` | `[version] [--since <git ref or date>]` | account | Write a release note from what changed since the last one |
| `video` | `"<task>" --url <start url>` + options | browser (account for `--guide`, `--attach`) | Record a tutorial video of a task in your app — see [Tutorial videos](#tutorial-videos) |

### Options for the recording commands

`explore`, `flow` and `redo-flow` take these; your editor shows them as you type.

| Option | What it does |
|---|---|
| `--url <url>` | Where the flow starts (`flow`, `redo-flow`) |
| `--hint "<text>"` | Where to find the feature, or what changed (`flow`, `redo-flow`) |
| `--window <width>x<height>` | Browser window size; every screenshot is taken at that size |
| `--mobile [device]` | Record the app as a phone shows it (default iPhone 15) |
| `--user-agent "<ua>"` | Send this user agent instead of the device's own |
| `--headless` | Run the browser without a window — it still opens one if the app needs a login (`explore`) |
| `--safety read-only\|safe-forms\|full-auto` | What the agent may do in the app, for this run |
| `--style <pack>` | The writing style for this run's captions |
| `--voice-over [voice]` | Narrate each saved guide — spends AI credits |
| `--memory` / `--no-memory` | Whether the guides' articles use the workspace memory |
| `--no-welcome-guide` | Skip the Welcome guide at the end (`explore`) |
| `--ignore-code` | Explore from the browser alone, without reading the source (`explore`) |

## Tutorial videos

```
/sidekickhero:video "export last month's closed orders" --url http://localhost:3000
```

The agent does the task in its own browser window and you get a 1920×1080 MP4:
a title card, then for each step a smooth zoom onto the control, a cursor that
moves to it and clicks, the **real footage** of what happens next (menus
opening, pages changing, text being typed — with a badge showing what is typed
or pressed), the step's caption on screen, and sound effects — a click as the
cursor clicks, key taps in time with the typing, a soft whoosh on each zoom. It
runs on your machine with
public Playwright. Nothing is sent to Sidekick except, with `--mask`, each
frame's layout (see [What leaves your machine](#what-leaves-your-machine)), and
**no Sidekick account is needed**, not even for `--mask`.

| Option | What it does |
|---|---|
| `--url <start url>` | Where the task starts |
| `--mask` | Cover your users' data — names, emails, amounts, table cells, typed values — on every frame, before it is taken; the interface and each step's control stay readable. No account needed. A masked video does not film actions: each step fades from its masked screen to the masked result, and typed text shows as dots |
| `--out <file.mp4>` | Where to save the MP4 (default: a temporary folder; the path is shown) |
| `--guide "<flow title or id>"` | Follow a saved guide's steps, with its captions (needs an account) |
| `--attach` | Put the video at the top of that guide, so your help center and agent play it (needs an account) |
| `--no-sound` | A silent video. By default it has click, typing and zoom sound effects, made on your machine (no music or voice) |
| `--safety read-only\|safe-forms\|full-auto` | What the agent may do in the app (default read-only) |

**Without `--mask`, whatever the app shows is in the video.** Use `--mask`, or a
demo account with demo data, and watch the video before you share it.

## Codex Capture screenshots

Codex's Capture plugin (`$capture:capture-screenshot`) leaves annotated
screenshots and a `steps.md` in a folder. Turn them into a guide:

```
Call import_screenshots with folder "./capture-out" and dryRun true
Call import_screenshots with folder "./capture-out", title "<guide title>" and video "<file name>"
```

The dry run lists the steps, the caption found for each, any videos in the folder,
and whether the folder looks like a Capture run — and asks the agent to check each
screenshot for personal data still readable before anything is saved. Ask Capture
to apply its privacy masks when it captures: Sidekick saves imported screenshots as
they are. A demo video in Markdown (`![Demo](demo.mp4)`) is carried by `import` too.

## Tools

The commands are what you type. These are the tools behind them, which the
agent may also call directly.

| Tool | Needs | What it does |
|---|---|---|
| `analyze_app` | account (for the brief) | Reads the local source: routes, sign-in boundaries, navigation labels, form fields, button text, data the app manages. Signed out, it returns these facts without the brief |
| `verify_ui_strings` | — | Checks a quoted label against the source before it goes into a caption |
| `audit_docs` | account | Compares the workspace's guides, and the repository's markdown, against the code — and, with `runningApp: true`, against the pages `browser_crawl` mapped in the running app |
| `browser_setup` | Playwright | Install the browser |
| `browser_open`, `browser_await_login` | account, Playwright | Open the app, wait while you sign in to it |
| `browser_snapshot`, `browser_act`, `browser_crawl` | account, Playwright | See the controls, perform a step, map the app's pages |
| `browser_capture`, `browser_close` | account, Playwright | Photograph a step with its target marked; end the session |
| `browser_brand` | account, Playwright | Read the app's logo, favicon, name and colours off the open page; with `apply`, set them on the help center and agent |
| `video_open`, `video_look`, `video_step`, `video_finish` | Playwright (account for `attachToFlowId`) | Tutorial videos: open the app in its own window, read the page, record a step (frame, then act), render the MP4 |
| `save_flow`, `list_flows_created` | account | Save a recorded flow to the workspace; list what this session made |
| `list_flows`, `get_flow`, `rename_flow` | account | Find, read and rename saved flows |
| `get_flow_document`, `update_flow_document`, `improve_flow` | account | Read a saved flow's document, save an edited one over it, or have its article rewritten |
| `delete_flow_step`, `delete_flow` | account | Remove one step from a flow; send a flow to the Trash |
| `write_guide`, `import_source`, `welcome_guide` | account | Write a guide from the source, import existing docs (pictures and MP4/WebM videos included), write the Welcome guide |
| `import_screenshots` | account | Save a folder of screenshots — a Codex Capture run — as a step-by-step flow |
| `list_messages`, `save_message`, `agent_status` | account | List and save in-app messages (a local MP4/WebM in a video element is uploaded for you); check the workspace's agent exists |
| `build_help_center`, `organize_help_center` | account | Publish the help center; group its flows into categories |
| `build_agent_widget`, `organize_agent_widget` | account | Build the agent and install its widget; group its flows |
| `redo_enhance_images` | account | Redraw a flow's placeholders in the workspace's current style |
| `sidekick_login`, `sidekick_logout`, `sidekick_whoami` | — | Sign in (in a browser), sign out, show who is signed in |
| `sidekick_login_password` | — | Sign in with email and password, for a machine that cannot open a browser |
| `sidekick_use_account` | account | Switch to another Sidekick account you belong to |
| `sidekick_workspaces`, `sidekick_workspace`, `sidekick_use_workspace`, `sidekick_create_workspace` | account | List, show, switch and create workspaces |
| `sidekick_focus_level`, `sidekick_safety_level`, `sidekick_logo_rule` | account | How much is masked, what the agent may do, whether the logo stays readable |
| `sidekick_workspace_memory`, `sidekick_writing_style` | account | Workspace memory and writing style settings |
| `sidekick_help`, `sidekick_backoffice`, `sidekick_prompt` | — / account | The command list, the dashboard, and a command's instructions |
| `report_problem`, `sidekick_problem_reports` | account / — | Send the Sidekick team a problem in a Sidekick tool; whether that is allowed |

**Labels are quoted, never paraphrased.** Every label `analyze_app` reports
comes with the file and line it was read from, and the agent checks each quoted
string with `verify_ui_strings` before writing it into a guide. What the source
cannot settle is reported as unknown — for instance, a route with no sign-in
check in the source is "unknown", never "public".

## What leaves your machine

- **Reading your code stays local.** `analyze_app` and `verify_ui_strings` read
  the repository on your machine and send none of it anywhere. The brief
  `analyze_app` hands the agent is fetched from Sidekick and filled in on your
  machine.
- **Instructions come from Sidekick.** Each command (except `help`, `login`,
  `logout` and `problem-reports`) fetches its instructions from your Sidekick
  server when it runs, and the browser tools fetch the script they run inside
  the page.
- **What you record goes to your workspace.** Screenshots, captions, the
  addresses of the pages recorded and the guides written from them are saved to
  the Sidekick workspace you are signed in to.
- **Tutorial videos stay on your machine.** `video` records and renders locally
  and writes the MP4 to disk; it is uploaded only with `--attach`. With `--mask`,
  each frame's measured layout — the position, kind and visible text of each area
  on screen — is sent to Sidekick to decide what to cover (it is not stored),
  signed in or not; the screenshots themselves never leave your machine.
- **Each editor gets its own key.** Signing in stores an editor key in
  `~/.sidekick/`, readable only by you — not your web session. It reaches only
  what the plugin needs (flows and workspace settings, never billing, users or
  API keys), lasts 90 days, and is listed under **Account → Coding agents**,
  where you or an admin can disconnect it. `logout` disconnects it too. The app session the browser uses is kept
  in the project's `.sidekick/` folder, which is added to the project's
  `.gitignore` automatically.
- **Problem reports are off until you say yes.** When something goes wrong
  inside Sidekick, the agent asks you once. If you agree (or later run
  `/sidekickhero:problem-reports on`), it sends the tool, a one-line summary, the
  technical detail (sizes, positions, error text), the plugin and editor
  versions, and the page's address without its query string. Never screenshots,
  never what is typed into forms, and nothing when you are not signed in.
  Reports are kept for 90 days. `SIDEKICK_MCP_TELEMETRY=0` (or `1`) in the
  server's environment decides for every machine without asking.

**Application code is changed in one place only:** `build-agent-widget` adds the
widget to your app's layout file, and it shows you the edit and asks before
making it.

## Configuration

| Variable | What it does |
|---|---|
| `SIDEKICK_SERVER_URL` | Your Sidekick server, for a self-hosted install (default `https://api.sidekickhero.co`) |
| `SIDEKICK_APP_URL` | Your Sidekick web app, for a self-hosted install (default `https://app.sidekickhero.co`) |
| `SIDEKICK_CDP_URL` | Drive your own Chrome instead of launching one (see [Troubleshooting](#troubleshooting)) |
| `SIDEKICK_MCP_TELEMETRY` | `0` or `1`: decide problem reports for every machine |

## Troubleshooting

### When Claude Code blocks a browser step

In auto mode, Claude Code's safety check can deny a click or a typed value in
the recorded app, sometimes without giving a reason. The recording stops at
that step, because every flow (and every video) needs the browser. To let Sidekick drive the
browser without asking, while every other tool still asks, add the browser
tools to `permissions.allow` in `~/.claude/settings.json` (or the project's
`.claude/settings.local.json`):

```json
{
  "permissions": {
    "allow": [
      "mcp__plugin_sidekickhero_sidekick__browser_open",
      "mcp__plugin_sidekickhero_sidekick__browser_snapshot",
      "mcp__plugin_sidekickhero_sidekick__browser_act",
      "mcp__plugin_sidekickhero_sidekick__browser_capture",
      "mcp__plugin_sidekickhero_sidekick__browser_await_login",
      "mcp__plugin_sidekickhero_sidekick__browser_crawl",
      "mcp__plugin_sidekickhero_sidekick__browser_close",
      "mcp__plugin_sidekickhero_sidekick__browser_setup",
      "mcp__plugin_sidekickhero_sidekick__video_open",
      "mcp__plugin_sidekickhero_sidekick__video_look",
      "mcp__plugin_sidekickhero_sidekick__video_step",
      "mcp__plugin_sidekickhero_sidekick__video_finish"
    ]
  }
}
```

`/permissions` in Claude Code adds them too. Then tell the agent to continue.
To approve each step yourself instead, leave auto mode.

### When an identity provider blocks the browser

Google and some other providers refuse sign-in from an automated browser ("this
browser or app may not be secure"). Attach Sidekick to your own Chrome instead:

```sh
google-chrome --remote-debugging-port=9222 --user-data-dir=/tmp/sk-chrome
```

Sign in to the app in that window, set `SIDEKICK_CDP_URL=http://localhost:9222`
and run the command again. Sidekick drives that session and never closes it.

## Licence

Free to use, not open source. Proprietary — Copyright (c) 2026 Sidekick Hero. All rights reserved. You may
install and run the plugin; you may not redistribute it, deobfuscate it, or
build a competing product with it. See [LICENSE](./LICENSE) for the terms, and
your Sidekick Hero agreement for the hosted service the account-based tools
reach. The open-source packages bundled in `dist/` are listed, with their
licences, in [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).
