---
description: Build the help center — publish the workspace's flows so it goes live
argument-hint: "[--all] [--template <name>] [--help-center-page [<name>]] [--token] [--favicon <path|url>] [--no-brand] [--overwrite-brand] [--style <pack>] [--no-organize] [--context \"<how to group>\"] [--welcome-guide|--no-welcome-guide] [--language <code>]"
---

Call `sidekick_prompt` with `name: "build-help-center"` — plus `style: "<pack>"` if the user
passed `--style <pack>` — and follow what it returns. Those are this command's
instructions, kept on the server so they can be improved without waiting for a
plugin release.

The user's arguments, as typed after the command: $ARGUMENTS

If it answers `not_signed_in`, clear that yourself: ask for the email, call
`sidekick_login`, ask for the password separately — never repeat it back — then
call `sidekick_prompt` again. If it says the MCP is switched off, say that an owner
or admin can turn it back on under Account → MCP Server, and stop.
