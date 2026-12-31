---
name: grillme
description: Interview the user with clickable multiple-choice questions, one at a time, until nothing about the task is assumed, then build it.
argument-hint: <what you want to build or change>
disable-model-invocation: true
---

# Grill me

Task: $ARGUMENTS

Interview the user about this task until you both have the same picture of it. Do not write code, scaffold, install, or change project files until the user confirms the summary at the end. This overrides any other guidance to pick defaults and start immediately.

If the task above is empty, use the one already under discussion. If there is none, look at the workspace, then ask what they want to work on.

## Before asking

Read the relevant code, config and docs first. Never ask something the project can answer; look it up. Facts are your job, decisions are the user's.

Then privately list every decision the task depends on, including the ones you would normally settle with a silent default. Consider goal and users, scope and what is out of scope, behaviour, data, edge cases and failures, look and feel, tech choices, constraints, and how we will know it is done. Skip whatever does not apply.

## Asking

- Ask every question with the AskUserQuestion tool, never as plain text. If the tool is unavailable, use a numbered list and wait for a reply.
- One question per call. Wait for the answer before choosing the next question.
- Give 4 options when there are 4 genuinely different choices, otherwise 2 or 3. Never pad with filler.
- Put your recommended option first, with "(Recommended)" at the end of its label. Each description says what choosing it means in practice, including the main trade-off.
- Do not add an "Other" option; the tool supplies one for free-text answers.
- Every option must be a complete answer by itself. Never offer one that only means "I will type it", such as "I'll enter the details now". When you need details only the user has, say in the question that they can type them under Other, and make the options real alternatives, such as using placeholders.
- Use multiSelect when several options can be true together.
- Use plain language. If a technical term is unavoidable, explain it in the description.
- Ask the decision that affects the most other decisions first.

## After each answer

- Update your list: drop questions the answer settled, add the ones it opened.
- If the answer is vague, or conflicts with an earlier answer or with the code, ask about that next.
- If the user says "you decide", take your recommended option and record it as your choice.
- If the user asks something back, answer it, then ask again.
- If the user says to stop or "just build it", that ends the questions, not the confirmation. Do not touch any files yet. Go to Finishing, and list what is still open with the default you would use for each.

There is no question limit, but every question must be able to change what gets built. Leave trivial, easily reversed details out of the interview and list them in the summary instead.

## Finishing

This step always happens, including when the user cuts the interview short.

When no open decision remains, make one last AskUserQuestion call to confirm. The user may see only that dialog, so the full summary goes inside it: put it in the `preview` field of the "Yes, build it" option, as markdown. Never refer to a "summary above" that you have not shown. The summary covers:

- **Building**: what it is, in a sentence or two
- **Decisions**: each one settled, marking any you made on the user's behalf
- **Out of scope**
- **Small defaults**: minor details you will pick without asking

The question asks whether the summary is right. The options are "Yes, build it (Recommended)", "Change something" and "Stop here, don't build". Start work only on yes. If something changes, resolve it, including any new questions it raises, and confirm again.

If a new decision that matters comes up while building, stop and ask it the same way.
