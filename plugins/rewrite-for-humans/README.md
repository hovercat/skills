# rewrite-for-humans: Claude's answers and your texts, rewritten so a human gets them

You ask Claude something, and the answer is long and says what it did, not what you need to do.
With rewrite-for-humans, Claude reads its own draft the way you would, and fixes it before you see it:

```text
> did you fix the login?

  First draft:
  "I adjusted the handler and the tests."
  Reader: 26% clear

  +---------------------------------------+
  | Yes, the login works again. It logged |
  | people out after 5 minutes, now it    |
  | keeps them logged in. All tests pass, |
  | you don't need to do anything.        |
  +---------------------------------------+
  Reader: 74% clear
```

It also rewrites what you write: a README, a pull request, a mail.
Ask: "Rewrite this README for humans."

## How it works

The skill tells Claude to name the reader and the next step, put the result first, measure the draft with the [human-reader](../human-reader), and then think about why a real reader would stumble, instead of chasing the score.
A small hook adds this to every message you send, so it also runs on ordinary replies.

## What it needs

Claude Code, and the `human-reader` plugin, which is installed with it.
`human-reader` needs Python with `uv` and a GitHub login with Copilot.
On Windows the hook runs `cat`, so Claude Code needs Git Bash.

Each reply takes about 20 to 60 seconds longer.
**The draft is sent to GitHub Copilot to be read**, so keep passwords and private data out of what you ask.
To skip it for one message, say so.
The instruction is the file `reply.md` in this folder, and you can change it.
