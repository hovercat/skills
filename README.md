# skills: small plugins that save you a step in Claude Code and Copilot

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
| > ok, add it       | > what is an index |
|   Added. The login |   anyway?          |
|   is fast now.     |   Like the index   |
| > _                |   of a book: ...   |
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

The reader is a plugin of its own, **human-reader**.
It reads a text one sentence at a time, tells you how clear it is, and shows the words where eyes get stuck.
You can install it alone to check any text.

Both need Python and a GitHub login with Copilot.
**Your text is sent to GitHub Copilot to be read**, so leave out passwords and private data.

## Install

Type this into Claude Code, then answer `y`:

```
/plugin marketplace add hovercat/skills
/plugin install alt-c@hovercat-skills
```

Replace `alt-c` with `alt-fork`, `rewrite-for-humans` or `human-reader`.
All are free and open source, and none needs an API key.
