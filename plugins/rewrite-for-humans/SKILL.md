---
name: rewrite-for-humans
description: Rewrite any text a human must read and act on (chat reply, README, pull request, mail, ticket, post) until its reader knows what happened, why it matters and what to do next. Use for every final answer to the user, and whenever the user asks to rewrite, simplify or check a text for readers.
---

The human-reader gives you measurements. You do the thinking. A score is a hint, never the goal, and never a reason to stop or to keep going.

1. **Name the reader and the next step.** Who reads this, in what state (busy, new, skimming), and what should they do afterwards? A reply: the user, who must know what happened and what to decide. A README: a stranger deciding whether to install. If you cannot say it in one sentence, ask the user.
2. **Draft with the answer first.** The result or the decision comes in the first sentence. One idea per paragraph. A concrete moment beats a description. Say each thing once, and cut what the reader would not miss.
3. **Measure.** Run the human-reader on the draft: `reader.py FILE --goal reply --no-voice` for a reply, `reader.py FILE` for a README, `--goal pr` for a pull request. Replies under 60% "answers what you wrote" missed something.
4. **Read the report as evidence, then think.** For each weak line ask why a real reader of this kind stumbles: an unexplained name, a decision buried at the end, a list of things they cannot act on, a warning that comes before the benefit, two near-identical items (a table row for each), or plain length. The `never answered` questions are the reader's real questions: answer them in the text. Write down one hypothesis per change, so you can tell which change helped.
5. **Judge flow line by line, not by the average.** One heavy sentence barely moves the mean, but the reader still trips on it. Run `eyes.py FILE` too. Fix every line the reader marks `heavy` or whose flow is below 0.2, using the words under `eyes stuck on`: swap them for short, common ones or split the sentence. Also look at the lowest-clarity line in the report, even when the overall score is high. A text is done when no line is heavy, not when the average is good.
6. **Change one thing, measure again.** Keep the best version, even if it is the old one. Stop when the reader's open questions are answered, or when changes stop helping. Three rounds is usually enough for a reply.

Things that held up in practice: when the reply needs a decision from the user, ask it in the first sentence. Moving that one question from the end to the start lifted a reply from 5% to 33%. A short reply scores far better than a long one that explains everything. Explain a name once, where it first appears. Put a warning next to the thing it concerns, in plain words, not at the end. Never raise a score with a claim that is not true. The user's word beats the score.

Send what you checked to nobody unless it is safe to share: the reader sends the text to GitHub Copilot, so ask the user first about anything confidential.
