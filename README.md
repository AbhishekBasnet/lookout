# Lookout

See what all your Claude Code sessions are doing, in one friendly terminal screen.

![The list of sessions](docs/list.png)

- **Who needs you:** sessions waiting for your OK come first. Press Enter to jump there (in tmux).
- **What the helpers are doing:** every subagent, in plain words.
- **What it touches:** files, risky commands, running programs, and two helpers sharing one browser tab.
- **Tokens, cost and cache:** estimates per session, with an optional "Keep warm" button.

![One session's page](docs/session.png)

![Two helpers sharing a browser tab](docs/browser.png)

## Start

You need Linux, [Claude Code](https://claude.com/claude-code) and the Blood compiler (built with 0.0.24).

```sh
blood build && ./lookout
```

Press **?** for help, **H** to hide names, **Q** to quit.

Lookout only reads Claude's files, and nothing leaves your computer. The one thing it can type into a session
is the Keep warm message, and only after you say yes.

Written in pure Blood, with no outside dependencies. The screenshots show made-up sessions.
