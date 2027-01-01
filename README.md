# challenge-me

A Claude Code skill that challenges you on a subject before someone else does.

Claude reads your material, picks the subjects where a weak answer would hurt most, and questions you one dialog at a time. It can play a persona, such as the client who will see your deck. At the end you get a summary per subject: what was discussed, the position you took, and the gray areas that still need work.

## Install

In Claude Code:

```
/plugin marketplace add abdelalimah/challenge-me
/plugin install challenge-me@challenge-me
```

Or copy `skills/challenge-me` into `~/.claude/skills/`.

## Use

It starts only when you ask for it:

- "Here's my deck for a client. Play their operations director and challenge me on it."
- "Challenge me on my decision to change suppliers."

During a session, type your real answer in "Other" for the best rehearsal, or type "stop" to go straight to the summary.
