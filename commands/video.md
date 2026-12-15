---
description: Record a tutorial video of a task in your app, no Sidekick account needed
argument-hint: "\"<task>\" --url <start url>  [--mask] [--out <file.mp4>] [--guide \"<flow title or id>\"] [--attach] [--no-sound] [--safety read-only|safe-forms|full-auto]"
---

Make a tutorial video of a task in the user's app. It opens its own browser window with
Playwright (`npm install playwright && npx playwright install chromium` if it is missing) and
needs no Sidekick account: everything runs on this machine and nothing is sent to Sidekick
(with `--mask`, each frame's measured layout is sent to decide what to cover; it is not stored).

The user's arguments, as typed after the command: $ARGUMENTS

- `"<task>"` — what to show, in plain words.
- `--url <start url>` — where the task starts (e.g. http://localhost:3000). Ask if it is missing.
- `--mask` — cover the user's data (names, emails, amounts, table cells, typed values) on every
  frame. Free, no Sidekick account needed; pass `mask: true` to `video_open`.
  A masked video does not film actions: each step fades from its masked screen to the masked
  result. Offer it whenever the app shows real data.
- `--out <file.mp4>` — where to save the MP4. Omitted: a temporary folder; say the path.
- `--guide "<title or id>"` — follow a saved Sidekick guide's steps (read them with `get_flow`;
  this needs a Sidekick account).
- `--attach` — put the finished video at the top of that guide (needs a Sidekick account).
- `--no-sound` — a silent video: pass `sound: false` to `video_finish`. By default the video has
  sound effects: a click when the cursor clicks, key taps in time with what is typed, a soft
  whoosh on each zoom (made on this machine, no music or voice).
- `--safety` — what you may do in the app. Default **read-only**: links, tabs, menus, filters and
  search only; never submit a form, create, update, delete, pay, send or log out.
  `safe-forms` also allows non-destructive forms with obvious demo data; `full-auto` anything
  except the catastrophic, and only on a throwaway account.

**Without `--mask` the video is NOT masked.** Whatever the app shows — names, emails, amounts — is
in it. Before starting, tell the user that in one line, and recommend `--mask` or a demo
account with demo data.

## The loop

1. `video_open` with the start URL and a short title (it is the opening card). If the app asks
   the user to sign in, ask them to do it in the window and wait until they say so.
2. For each step:
   - `video_look` to read the page (roles and names, e.g. `button "Export CSV"`).
   - `video_step` with a caption, the `target` (`{role, name}` from `video_look`; or `{text}`,
     or `{selector}`), and the `action` (`click` by default; `fill` with `value`; `press` with
     `key`; `none` for a screen to read). The frame is taken BEFORE the action, so it shows
     what to click.
   - The caption is what the viewer reads on screen: one short imperative sentence with the
     control's real label — "Click Export CSV to download the list." Never invent a label.
3. Keep it tight: 4–10 steps. Leave out steps that do not move the task forward.
4. `video_finish` (with `output` for `--out`, `attachToFlowId` for `--attach`). It renders a
   1920×1080 MP4 — title card, a zoom onto each control, a cursor and click, the real footage
   of each action (menus opening, pages changing, text being typed) with a badge showing what
   is typed or pressed, the captions on screen, and sound effects unless `--no-sound` — reports progress, closes the browser and
   returns the file.
5. Show the user `video_finish`'s `message` as it is written (it says where the file is — and,
   for someone without a Sidekick account, one short note on what else Sidekick does). Do not
   mention Sidekick's paid features before this point. Then say how long the video is and, if it
   is not masked, to watch it before sharing. If the task failed half-way, call `video_finish` with `discard: true`.
