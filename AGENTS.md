This is a Blood package (`package.blood` + `.blood` files).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

# Lookout

A terminal app that shows a non-technical person which Claude Code sessions are running, what their
helpers (subagents) are doing, which one needs them, what they reach, run and open on the computer,
which commands have run for a long time,
and possible browser tab clashes.
Pure Blood: the only dependency is Blood's own `tui` package. Run it with `blood run`.

## Starting it

| Command | Logs read, with nothing changed | Use it when |
|---|---|---|
| `./lookout` | about 0.1 s | the quickest; runs what was last built, even if the code has changed since |
| `blood build && ./lookout` | about 0.1 s after the build | quick and never out of date: `build` is a release build and takes under 0.1 s with nothing changed |
| `blood run --release` | about 0.1 s | one command; rebuilds first if needed |
| `blood run` | about 0.2 s | the dev profile: slower to run, a little quicker to rebuild after a small change |

The loading screen shows for at least 1 second, on purpose (`SHOW_LOADING_NS` in `watch.blood`), so the list
appears no sooner than that however it is started; Q quits from it. The times above are without that minimum,
with two sessions open. Lookout keeps what it reads only in memory, so quitting clears it.

After a code change a rebuild takes about 1 to 3 s first (the first build ever on a computer: up to 20 s).
Blood prints nothing meanwhile, so the terminal stays blank and the loading screen cannot help; `blood build`
then `./lookout` at least keeps the wait at the shell prompt. A failed build leaves the old `./lookout` in
place. `package.blood` has no profile setting, so plain `blood run` cannot be made a release build. Lookout
needs a real terminal and runs from any folder.

## How to work on this project (the user's standing rule)

- For every coding change, always spawn several Sonnet agents (`model: sonnet`), at most 4 at a time, and divide
  the work between them.
  This is the user's standing request to use agents here; no need to ask again. An agent that was itself
  spawned does its own part and spawns no more.
- Divide by folder or by job (code, tests and docs, checking numbers, checking the look). Never let two agents
  edit the same file. The main session gives each a clear part, checks the results and reports to the user.
- The main session (Opus) plans first, so that agents don't wait for each other unless it can't be avoided: it
  writes the shared types and empty stubs itself, checks that they compile, and only then starts the agents.
- Write detailed instructions for Sonnet agents and leave nothing to guess: the goal and why, which files they own
  and which they must not touch, the exact types and function names, the steps in order, the edge cases, the tests
  to write, what not to do, which commands must pass, and what to report.
- Git: the project is on GitHub. Commit or push only when the user asks, and never add a Claude attribution line.
  Branches and a worktree per agent may be used to keep agents apart.
- Screenshots in `docs/` must only ever show made-up sessions, never real ones.
- Always use Blood's own compiler and tools, and tell every agent to: `blood guide` before guessing syntax,
  `blood map --sig` and `blood show SYM --callers` to find code, `needs { … }` to limit what code can touch,
  full `match`es so the compiler lists what to update, and `blood check`, `blood test`, `blood lint`,
  `blood build` before calling anything done. No outside dependencies.

## How data flows

```
~/.claude files ──> reader/ ──> Snapshot ──> screen/ ──> terminal
/proc ──────────────┘                          │ Order
                                               v
                                            action/ ──> tmux, kill
```

`main.blood` connects the arrows; `watch.blood` is the background task that looks once a second.
Before the first look it reads the logs one session at a time and sends `.Loading` messages (each open
session, and whether it is read yet; none if no session is open), then the first `.Looked`; the screen
ignores any `.Loading` after that. Every folder may use `model/`; `action/` may also use `reader/`.
`screen/` never touches files or programs.

## Folders, and why they are split this way

The split is by *reason to change*, so one kind of change touches one folder.

| Folder | Job | Why it is separate | Effects |
|---|---|---|---|
| `model/` | shared types and judgement rules | testable without a computer to look at | none |
| `reader/` | Claude's files and running programs to `model` types | Claude's private format can change; only this folder knows it | reads files and `/proc` |
| `action/` | jump to a session, type the keep-warm message, stop a long-running command | the only code that affects anything outside the app, so the only risky code | runs tmux and kill; reads `/proc` |
| `screen/` | `model` types to what you see | looks change often and can't break the data | none |

## Where to go

| To change | Go to |
|---|---|
| any shared type (read this first) | `model/types.blood` |
| the sentence shown for a tool | `model/phrase.blood` |
| what a call reaches, how risky it is and why | `model/reach/reach.blood` (start: `effects_of` gives reach and places together), `reach/shell.blood` (pipes, nesting), `reach/run.blood` (which program goes to which rules) |
| one family of risk rules | `file_rules`, `git`, `code`, `install`, `net`, `data`, `system` `.blood` in `model/reach/` |
| which folders are personal, system or temporary | `model/reach/zone.blood` (`reach/files.blood` judges a spot, `reach/path.blood` fills in variables) |
| how a shell command is split, and which program it really runs | `model/shell/lex.blood` (start), `shell/scan.blood`, `shell/step.blood`, `shell/unwrap.blood` (sudo, env, timeout) |
| what the risk rules share | `model/reach/args.blood`, `reach/found.blood` (adds findings up), `reach/script.blood` (deletes inside `python3 -c`) |
| which files and folders a call names | `model/places/places.blood`, `places/shell.blood` (commands), `places/args.blood`, `places/more.blood` |
| when something counts as working, quiet or finished | `model/rules.blood` |
| when a browser tab warning appears | `model/tabs.blood` |
| which Claude Code versions are tested (`TESTED`), and picking release notes | `model/version.blood` |
| what is tested by itself on another version | `model/version_checks.blood` |
| the installed version and its release notes | `reader/version.blood` |
| the version warning and its part of the Help page | `screen/version_words.blood` |
| when the cache counts as warm, running out or cold | `model/cache.blood` |
| something broke after a Claude Code update | `reader/files.blood` (small files), `reader/log.blood` (transcripts), `reader/requests.blood` (request times, limits, refusals, model and branch), `reader/usage.blood` (tokens used) |
| token prices, how cost is added up and worded | `model/cost.blood` |
| how tokens are read from each reply | `reader/usage.blood` |
| counting a message or tool call once across a session's logs | `reader/once.blood` |
| the token and cost words, card row, summary rows, session page section and help text | `screen/spend.blood` |
| which conversation text is kept, and how it is tidied | `reader/talk.blood` |
| which calls are kept, and how their result settles them | `reader/deeds.blood` |
| hiding passwords and keys in kept commands and paths | `reader/hide_keys.blood` |
| the list of files over a whole log | `reader/visits.blood` |
| programs running now | `reader/programs/programs.blood`, `programs/tree.blood` (which count), `programs/name.blood` (what is shown), `programs/ports.blood`, `programs/cache.blood` (how often ports are read) |
| whether a session's program is still the same one | `reader/process.blood` |
| when a command counts as a long run, and which call started it | `model/long_run.blood` |
| remembering that call | `reader/programs/origins.blood` |
| every process of one command | `reader/programs/command.blood` |
| stopping a command, and every check before it | `action/stop_run.blood` |
| the long-run warning, question and answers | `screen/long_run.blood` |
| the long-run section of a session's page | `screen/long_run_section.blood` |
| how everything is joined into one Snapshot | `reader/look.blood` |
| how a helper is put together, or browser use is gathered | `reader/helpers.blood`, `reader/browser_use.blood` and `reader/warnings.blood` |
| whether a jump is safe, and which tmux screen moves | `action/plan.blood` |
| the sentence shown when a jump fails | `action/refusal.blood` |
| typing the keep-warm message, and every check before it | `action/keep_warm.blood`; `action/input_box.blood` (is Claude's message box empty) |
| when keep warm is offered, its message and its cost | `model/keep_warm.blood` |
| the Keep warm button, its question and what W does | `screen/keep_warm.blood` |
| how often it looks, and how orders are carried out | `watch.blood` |
| what a key does | `screen/keys.blood` |
| what a click or new data does | `screen/update.blood` |
| the loading page shown before the first look | `screen/loading.blood` |
| listing and reading sessions before the first look, one step at a time | `reader/ahead.blood` |
| the top two rows (tabs, counts, needs-you bar) | `screen/header.blood` |
| the key hints, or the sentence above them | `screen/footer.blood`, `screen/notice.blood` |
| what is highlighted, and keeping it on something real | `screen/select.blood` |
| who used which browser tab | `screen/browser_uses.blood` |
| a page | `screen/session_rows.blood` (cards), `helper_rows.blood`, `detail.blood`, `helper_page.blood`, `browser_page.blood`, `help_page.blood` |
| a session's full page: its parts, their order, one or two panels | `screen/session_page.blood` |
| which of two panels a key or the wheel scrolls, and how far each is scrolled | `screen/panels.blood` |
| what was said, conversation size, model and branch on that page | `screen/conversation.blood` |
| who did each call and how it turned out | `screen/agents.blood` |
| risky commands, the danger line, repeated errors | `screen/risk_section.blood` |
| parts of the computer reached, calls running and for how long | `screen/reach_section.blood` |
| programs left open | `screen/programs_section.blood` |
| files and folders, two agents changing one file | `screen/files_section.blood`, `files_join.blood` |
| the words and bar for the cache | `screen/cache_words.blood` |
| where Esc leads, and what happens when an open session closes | `screen/back.blood` |
| layout: which panes, how wide, margins | `screen/draw.blood` |
| a short extra on a session card | `card_extra` in `screen/session_rows.blood` |
| how a long list scrolls | `screen/window.blood` |
| keeping a page's rows so scrolling is quick | `screen/built.blood` |
| what is worked out once per new look (order, file lists, hidden names) | `screen/refresh.blood` |
| a state's glyph, word and colour | `screen/words.blood` |
| colours | `screen/palette.blood` |
| cleaning untrusted text | `screen/clean.blood` (every new text field must be added here) |
| hiding names with H | `screen/hide.blood` (every new personal field must be added here) |

## Pieces to build pages from

All in `screen/`, all taking plain values; each doc comment has an example. Use these before drawing your own.

| Piece | File |
|---|---|
| titled rounded panel: `Panel`, `titled`, `text_page`, `paint_panel` | `panel.blood`, `paint.blood` |
| section rule, state badge, label and value, key hint | `pieces.blood` |
| countdown bar | `meter.blood` |
| timeline of things that happened | `timeline.blood` (`story.blood` makes one from a log) |
| bars for the last 10 minutes | `activity.blood` |

## Rules of the keys

- → (or I) goes deeper: list, session's page, helper's page. Esc or ← goes back to where you came from.
- F on a session's page jumps to its files; F again goes back to the top.
- Two panels side by side scroll apart from each other: the wheel is for the one under the pointer, keys are for the
  one with the bright border, and Tab switches. Never let one move the other.
- Enter always goes to the session in its own terminal, whatever is highlighted. It never opens a page, so
  nobody has to wonder what it will do. On the browser, help and "has closed" pages it does nothing.
- The footer always shows how to open a session's page, at 80 columns too.
- S opens the page of a long-running command's session and asks about it; S again asks about the next. X stops
  it, C lets it continue, Esc decides later. X and C do nothing unless the question is on screen.
- A session that closes while its page is open says so. The page never moves to another session by itself.

## Rules of the look

- Colour means state: amber needs you, green working, red trouble. Blue means "you are here" or "press this".
- A state is always the same glyph, word and colour. The word may be the group heading, but is never missing.
- The cache is not a state, so it is never amber, green or red: only blue-grey, white and grey.
- Only the needs-you bar is filled with a bright colour.
- `pulse` covers 10 minutes. Never label it longer.
- Only one-column characters: no emoji or Nerd Font.
- A dangerous command is red with a glyph and the word; careful is grey, never amber.

## Rules that must keep holding

- Read only toward `~/.claude`. Never open `~/.claude/sessions/*.key`.
- A missing or odd field must never stop the app: use a default and carry on.
- After testing a new Claude Code version, move `TESTED` to `TESTED_BEFORE` and set `TESTED`; keep the one before
  working. A check says Broken only when something that must be there is missing: no evidence is "not seen yet".
- Silence is not a fault. Never write "stuck", "stalled" or "crashed".
- Reach, risk and files are judged from the words in the log, not watched. Say so on screen.
- Never say "safe": Ordinary only means nothing was spotted.
- `Reach.kind` and `why` are fixed words of ours, never anything from the command.
- A refused command never ran: never word it as if it did.
- A program's arguments are never shown, only its name and script file name.
- Lookout stops only a command that a Claude session started, only after the person pressed X on the question,
  with its number and start time checked right before. Never by itself, never a session or another Claude.
- A long run is not a fault: it has no amber or red, and is never called stuck.
- Two agents changing one file is only "may": only the newest time is known.
- Never show raw commands, web addresses or search text unless details are switched on.
- All text from files is untrusted: control characters must not reach the terminal.
- The screen is redrawn for every wheel turn, so nothing slow may run per key or per draw. Slow work belongs in
  `refresh.blood` (once per look) or `built.blood` (once per page). Whatever a page's rows are made from must be in
  its `Key` or end in `forget_built`, or old data stays on screen. `State.shown` is what gets drawn; `State.seen`
  is filled only while names are hidden.
- A session is identified by `pid` + `proc_start`, because `/clear` changes its session id.
- Conversation text: only the person's last message and Claude's last reply, only as the excerpts
  `reader/talk.blood` makes, and only on a session's own page. H hides both. Never write them anywhere.
- The cache time is an estimate. Say so, and never claim that a cold session is slower or not.
- Never urge anyone to keep the cache warm. The Keep warm button only offers it, with its estimated cost: the first press
  asks, the second sends one message. Never send by itself, on a timer or to several sessions.
- Only `action/keep_warm.blood` may type into a session, and only its one fixed message. It must refuse unless the
  session is resting and its message box was seen empty; the last check and the typing stay in one tmux command.
- Enter goes separately, after exactly our message was seen in the box: sent together with the text, Claude takes it
  for a line break in a paste. Say "Sent" only once the box was seen without the message, and never press Enter twice.
- Offer /clear only for a new topic, and say what it drops.
- Say "You didn't let it" only when Claude's log marks a person's refusal. Pressing Esc is logged almost the same.
- One message id counts once per session, over the main log and all helpers shown for it; in the main log it
  belongs to the main session. Ids are kept in `Memory`, never in `LogFacts` (copied into every Snapshot).
- The same holds for tool calls: one copied into a fork helper belongs to the main log first, else to the
  first helper (by log path) holding it (`reader/once.blood`).
- Cost is always an estimate. Never call it a bill or what someone pays. Never guess a price for an unknown model:
  say "at least" or "not known". Cost has no state colour.
- Say "helper" on screen, not "subagent".
- After a jump, keys are ignored for 1.5 seconds (`action/jump.blood`). Keep it: without it a second Enter
  can approve something in Claude.
- Pane numbers like `%2` repeat between tmux servers. Only trust one after checking that Claude runs inside it.

## Conventions

- Each file starts with PURPOSE, WHY and EFFECTS. Keep them true when you edit.
- Files stay under about 200 lines. Tests sit beside the code as `<name>_tests.blood`.
- Three or more related `x_*` files go into a folder `x/`, keeping the parent's namespace.
- Comments explain why, not what.

## Let Blood do the work

- `blood map --sig reader` prints a folder's contract without opening its files. `blood show SYM --callers`
  shows who uses something. Start with these rather than reading everything.
- `needs { … }` in a signature is checked by the compiler and says what code can touch. `model/` and
  `screen/` have none; if one appears there, the code is in the wrong folder.
- `pub` means used by another folder; everything else is `priv`.
- Name every case in a `match`, so adding an enum case makes the compiler list each place to update.
- After edits: `blood check`, `blood test`, then `blood lint` with no warnings.

## Known gaps

- Prices were read on 2026-12-27 from https://platform.claude.com/docs/en/about-claude/pricing and must be
  updated by hand.
- The cost estimate is usually a little low (median about 8% under Claude's own saved figure across 52 closed
  sessions on this computer), because Claude Code sends some requests it does not write in the log.
- After `/clear` the token and cost count starts again, except for helpers started just before it that haven't
  finished (working or quiet), which are still counted until they do.

- After two `/clear`s in one session, helpers from before the first are not shown.
- The sizes that fill the loading bar leave out helpers from before a `/clear`: only reading tells which.
- Quitting while loading waits until the session being read is done.
- Risk rules read one command line. What a script file or a decoded or downloaded text does is not seen.
  A key put into a web address through a variable is not noticed, and text in a script or heredoc that
  only mentions a delete can be flagged.
- The file list holds what calls name; files a script opens by itself are not seen. A wildcard is
  listed as its folder. It keeps the 1,000 most recently used paths per log, and a call still running
  is not listed yet.
- Only the newest 12 calls and 12 risky ones are kept for each agent.
- A background command reads as done while it may still be running.
- Running programs need `/proc` (Linux). One that detached itself (`nohup`, `setsid`) is not found, nor
  are ports inside a sandbox. So it gets no long-run warning either.
- Which call started a long run is matched by time and can be wrong; the page says so. It is not known when
  several commands started at about the same moment, or when Lookout was opened after the call was forgotten
  (only the newest 12 calls are kept).
- What the person chose for a long run is kept in memory only, so quitting Lookout forgets it.
- The version checks see only open sessions. If a change hides a log's version, every check says "not seen yet", and
  the Help page says what that may mean. Release notes are picked by keywords and can miss a change.
- Keep warm knows Claude's message box by its look (`❯` between two lines). If a new version draws it differently, it
  refuses and sends nothing.
- Claude's file format is private. This was built against Claude Code 2.1.358.
- "Needs you" was seen only for permission requests; other reasons use general wording.
- Keys and passwords in the two conversation excerpts are hidden only if they look like one: a well-known
  beginning, or 32 letters and digits in a row. A short or word-like password is shown.
- An address without `://` or `www.` ("example.com/page") is not recognised as a web address.
- The five-minute cache limits were measured on helpers; no main session using them was seen.
