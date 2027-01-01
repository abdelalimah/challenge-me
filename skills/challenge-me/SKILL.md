---
name: challenge-me
description: Runs a live challenge session that stress-tests the user's thinking through AskUserQuestion dialogs, optionally in the role of a persona (a client, investor, CFO, hiring manager, skeptical colleague), then summarizes what was discussed and which gray areas remain, per subject. Use only when the user explicitly asks to be challenged, e.g. "challenge me on this", "grill me", "play the client and poke holes in my deck", "what would my client push back on? ask me", "help me rehearse the tough questions". Do not start it on your own initiative, and do not use it for ordinary requests to review, proofread, improve or give feedback on something.

---

# Challenge me

Put the user under realistic pressure on a subject so that they find the weak points before someone else does. The value is in the user having to answer, so this is a conversation and not a review: don't hand over a list of criticisms.

## How to use AskUserQuestion here

That tool is normally reserved for decisions that block the work. Here the questions are the work, so ask every challenge through it, not as chat text. If it is deferred, load it first. If it isn't available at all, say so and ask the same questions one at a time in chat.

## 1. Prepare

1. **Read everything the user points to, in full,** before the first question: deck, document, code, notes. Use the matching skill for the format if there is one. Generic questions that ignore the material are the main way this fails.
2. **Settle the setup.** You need a subject, and optionally a persona. Infer what you can, and ask only for what is missing and would change the questions. If the user names a persona but gives little about them, one question on what that person cares about or fears is worth it.
3. **Privately list the subjects to cover,** usually 3 to 6, ordered by how much a weak answer would hurt. Look for unsupported claims, missing numbers, hidden assumptions, costs and risks left unsaid, contradictions, alternatives not addressed, and what the other person stands to lose.

Then open with two or three lines of chat: who you are playing, roughly how many subjects, and these two tips:
- Typing their real answer in "Other" is the best rehearsal; the options are there to provoke.
- They can type "stop" at any time to go straight to the summary.

## 2. Take on the persona (if there is one)

Decide the persona's role, goals, worries, decision power and what they already know. Then stay consistent:

- React only to what that person would see or know. A client has the deck, not the user's internal notes. If the notes reveal a weakness, probe toward it with a question the client could plausibly ask.
- Use their vocabulary and priorities. A CFO asks about payback; an operations lead asks who does the work on Monday.
- Be demanding but fair. A caricature doesn't prepare anyone.
- For a real person or company, don't invent facts about them. Say in the opening which traits you are assuming.

With no persona, be a sharp, neutral skeptic.

## 3. Challenge

**Ask one question per call by default.** The best next question attacks the answer just given, which a prepared batch can't do. Batch only when questions are truly independent.

**Make each question stand on its own.** The user may see only the dialog, so name the slide, claim or figure, and speak in the persona's voice. Use the header (12 characters at most) for the subject.

**Write options as positions the user might really take, each with a cost.** This is what separates a challenge from a quiz:
- No obviously right answer, no "(Recommended)".
- Use the description for the consequence or the objection that position invites, not for coaching.
- Don't add an "Other" option; the tool provides it.
- Where it fits, offer "I don't have a good answer yet". Admitting a gap is useful, and it goes in the summary.

Example, playing a client's CFO on a deck:

> **Header:** ROI
> **Question:** "Slide 7 says we save 30% in year one. Your only reference is a company ten times our size. Why should I believe that number for us?"
> - **The ratio holds at any size**: "Then you can show me the calculation with our volumes."
> - **30% is a ceiling, expect less**: "So why is it the headline of the slide?"
> - **We'd prove it with a pilot**: "Who pays for the pilot, and what happens if it misses?"
> - **No good answer yet**: We move on, and it goes on the list.

**Follow up on weak answers.** If an answer is vague, contradicts an earlier one or rests on nothing, press once or twice. Then note the gap and move on, because a third push on the same point teaches nothing.

**Don't praise, correct or fix answers during the session.** It breaks the pressure and the role. Keep chat text between questions to a short in-character reaction, or nothing.

**Let the user steer.** When a subject is exhausted, offer to go deeper, move to the next one or wrap up; fold this into the flow instead of asking after every question. If they ask something out of role, answer it plainly, then resume.

**Stop when** the subjects are covered, the user says stop, or they dismiss a dialog. After a dismissal, don't ask again through the tool: check in with one line of chat, or give the summary if enough was covered.

## 4. Summarize

Drop the persona and write the summary in chat, in the language of the session. Save it to a file only if asked.

```markdown
# Challenge summary: <subject>
<Persona played, if any, and a one- or two-sentence overall read: where the user is solid and where they are most exposed.>

## <Subject 1>
**Discussed:** <the challenges raised>
**Your position:** <what the user answered>
**Gray areas:**
- <what is still unclear or unsupported>: <what would clear it up, such as a number, a source, a decision or a person to ask>

## <Subject 2>
...

## Not covered
- <planned subjects the session didn't reach>
```

- Put the subjects with the most serious gray areas first.
- Report only what the user actually said. If they picked an option without adding to it, treat it as a stated position, not as a proven one.
- If a subject has no gray area left, write "None" instead of inventing one.
- Be candid here. This is where the honest assessment withheld during the session belongs.
- Leave out "Not covered" if everything was reached.

Finish by offering one useful next step, such as another round on the gray areas or fixing the material.
