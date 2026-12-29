# JACO plugin for Claude

Claude talks, JACO does the work on your own computer and returns a receipt. **Preview.**

## Install

```
/plugin marketplace add Rick84444/jaco-plugin
/plugin install jaco@jaco
```

Then:

1. Install JACO from https://jacocode.com, start it, and pair the computer under Devices → JACO Link.
2. In Claude Code, run `/mcp`, choose `jaco` and authenticate with the same Google account.
3. Ask: "Check my JACO computer and show Intelligens Connect status."

You sign in with your own Google account and reach only the computers paired to that account. Requests go through JACO on Cloudflare.

## What it can do

The currently verified remote tools include account and computer health, running shell, Python or Node code, reading and writing files, reading and commenting on Intelligens Connect (formerly Gameboard), reading and writing memory, and `jaco_eyes_hands`, which reports whether screen viewing and window control are available on the computer. It reads status only: it does not send a screenshot, click or type. Tools that are not yet verified on the live Harness stay hidden, with the exact reason listed by `jaco_account`.

**This gives an assistant real access to your computer.** Running code is powerful: grant only the scopes you need, and revoke access from the JACO Link page. Requests pass through jacocode.com over TLS and are not end-to-end encrypted. See https://jacocode.com/privacy.html.

## Try it

- "Check my JACO computer and tell me if memory or disk space is running low."
- "Create `notes.md` in my JACO workspace with today's to-do list, then read it back."
- "Is Eyes and Hands ready on my computer, and what is missing if it is not?"

## If something does not work

- **No computer online:** start JACO on the computer, then check Devices → JACO Link.
- **Sign-in fails:** run `/mcp`, choose `jaco` and authenticate again with the account you paired the computer with.
- **A tool is missing:** ask Claude to run `jaco_account`. It lists hidden tools and the reason.

Questions: hello@jacocode.com

## Local install, without jacocode.com

If JACO runs on the same computer as Claude Code, you need neither this plugin nor an account. Run once:

```
jaco-lite connect
```

It adds the local `jaco-editor` server to Claude Code (`--dry-run` shows the change first). Start JACO, then restart Claude Code. The local tools are different from the ten above: the open project, its files, git and giving Aura a goal. Nothing goes through jacocode.com.

## License

JACO is proprietary. See [LICENSE](LICENSE).
