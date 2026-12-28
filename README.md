# skills: small plugins for Claude Code and Copilot

[![tests](https://github.com/hovercat/skills/actions/workflows/test.yml/badge.svg)](https://github.com/hovercat/skills/actions/workflows/test.yml)

You press **Alt+C**, and the command from the last answer is in your clipboard.
You press **Alt+E**, and a copy of your chat opens in a new panel.
These plugins save you a step in Claude Code and Copilot, and you can install each one on its own.

## Install

Type this into Claude Code, then answer `y`:

```
/plugin marketplace add hovercat/skills
/plugin install alt-c@hovercat-skills
```

Replace `alt-c` with the plugin you want.

## The plugins

| Plugin | What you get | Works on |
|---|---|---|
| [alt-c](plugins/alt-c) | Alt+C copies the part of the last answer you want to paste. | Claude Code, Copilot CLI |
| [alt-fork](plugins/alt-fork) | Alt+E opens a copy of your chat in a new terminal panel, so you can ask something else. | Terminator and Windows Terminal |
| [human-reader](plugins/human-reader) | A simulated reader goes through a text, says how clear and appealing it is, and shows where eyes get stuck. | Claude Code, Copilot CLI; needs Python |
| [reply-alt](plugins/reply-alt) | Makes Claude check every answer with the human-reader before you see it. | Claude Code; needs human-reader |

`reply-alt` installs `human-reader` with it.
Each plugin's own README lists exactly what it needs.

## Cost and safety

All of them are free and open source (CC-BY-4.0), and none needs an API key.
`alt-c` and `alt-fork` run only on your machine.
`human-reader` sends the text it checks to GitHub Copilot, so keep passwords and private data out of what it reads.
The tests of all four plugins run on every push.
