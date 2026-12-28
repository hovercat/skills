# skills: small plugins that save you a step in Claude Code and Copilot

Four small plugins, each saving you a step. Copy the part of an answer you need. Fork a chat. See how a text reads. Get answers you can act on. Install only the ones you want.

## alt-c: copy the right part of an answer

You asked how to undo a commit, and the answer has one command in a box.
Press **Alt+C**, and the command is in your clipboard.

```text
> how do I undo my last git commit but keep the changes?

  +-------------------------+
  | git reset --soft HEAD~1 |
  +-------------------------+

> _   -._.- you press alt+c -._.-
  alt-c: Copied: git reset --soft HEAD~1
```

Needs nothing else. Runs only on your machine.

## alt-fork: ask a side question without losing your place

You are in the middle of a task, and you want to ask what an index is.
Press **Alt+E**, and a copy of your chat opens in a new panel.
What you ask there never shows up in your original chat.

```text
+- original ---------+- fork -------------+
| > ok, add it       | > ok, add it       |
|   Added. The login |   Added. The login |
|   is fast now.     |   is fast now.     |
| > _   [ALT+E]      | > what is an index?|
|                    |   Like the index   |
|                    |   of a book: ...   |
+--------------------+--------------------+
```

Needs Terminator or Windows Terminal. Runs only on your machine.

## rewrite-for-humans: answers you can act on

Claude's answers often say what it did, not what you need to do.
With rewrite-for-humans, Claude reads its own draft the way you would, and fixes it before you see it.
It rewrites your README, pull request or mail the same way.

```text
> did you fix the login?

  First draft: "I adjusted the handler and the tests."
  Reader: 26% clear

  Final answer: "Yes, the login works again. It logged people
  out after 5 minutes, now it keeps them logged in. All tests
  pass, you don't need to do anything."
  Reader: 74% clear
```

Installs human-reader with it.

## human-reader: a reader that reads like a person

Most checkers count syllables and sentence lengths.
human-reader does something else: it reads your text from top to bottom like a person, one sentence at a time, without knowing what comes next.

Its eyes jump over short, familiar words and stay on rare ones, fitted to 84 real people in a reading study.
It keeps questions in mind, looks back when something is unclear, and gets tired of dull lines.
Five different readers go through the text, for example a beginner and a skimmer.

Then it tells you whether the text reaches its goal, such as "would they install it" for a README or "does the user know what to do next" for a reply.
It also shows the exact lines where readers got lost or left.

```text
> read my README with the human-reader

  would they install it?  30%
  worst lines: the plugin table (15% clear)
  never answered: Does it work on my system?
```

Only the eyes were compared with real people. What it understands and feels comes from an AI, so treat the numbers as a hint.
Needs Python, and either a GitHub login with Copilot or, as the alternative, a TypeSafe API key to use Jev.
**Your text is sent to GitHub Copilot, or to TypeSafe if you choose Jev, to be read**, so leave out passwords and private data.
The eye-flow check runs offline.

## Install

Type this into Claude Code, then answer `y`:

```
/plugin marketplace add hovercat/skills
/plugin install alt-c@hovercat-skills
```

Replace `alt-c` with `alt-fork`, `human-reader` or `rewrite-for-humans`.
All are free and open source, and none needs an API key.
