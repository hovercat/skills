# reply-alt: every answer goes through the human-reader first

Claude drafts an answer, a simulated reader goes through it, and Claude fixes what was unclear before you see it.
It works by adding one short instruction to each message you send, so Claude reads its own draft with the [human-reader](../human-reader).

## Install

Type this into Claude Code, then answer `y`:

```
/plugin marketplace add hovercat/skills
/plugin install reply-alt@hovercat-skills
```

`human-reader` is installed with it, and its README lists what it needs: Python with `uv`, and a GitHub login with Copilot.
The hook runs `cat`, so on Windows Claude Code needs Git Bash.

## What it costs

Each reply takes about 20 to 60 seconds longer, because the reader runs up to three rounds.
The draft text is sent to GitHub Copilot, so keep passwords and private data out of your chats.
To skip it for one message, say so, or uninstall the plugin.
The instruction is the file `reply.md` in this folder, and you can change it.
