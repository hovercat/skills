reply-alt is active for this reply.
Before you send your final answer, write the draft to a scratch file and read it with the human-reader skill, goal reply (`reader.py FILE --goal reply --no-voice`).
If the user would not know what happened or what to do next, or the answer-match score is under 60%, fix the weak lines and read it again, at most 3 rounds, then send the best version.
Skip the check for one-line answers, and ask the user first when the draft contains confidential content, because the reader sends the text to GitHub Copilot.
