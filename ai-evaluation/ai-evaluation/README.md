# AI Evaluation — Member 4

**Lead:** Liria — AI Evaluation and Quality Assurance Lead

## What is in this folder

| File | Contents |
|---|---|
| `ai-model-1.md` | Full prompt sent to the first AI model, plus its complete response |
| `ai-model-2.md` | Full prompt sent to the second AI model, plus its complete response |
| `qa-fact-check.md` | Verification of every checkable claim in the research notes |
| `qa-checklist.md` | Final review of the project against the instructor's rubric and submission checklist |

## Sequence — this work runs last

The two AI models cannot grade the project until they can actually open it.
Before either evaluation is run, all of the following must be true:

1. The YouTube video is uploaded and set to **PUBLIC**
2. `README.md` is complete — team names and student numbers, topic summary, key
   findings, video link, discussion question, links to these files, sources
3. `SOURCES.md` has real references
4. PR #2 and all other open pull requests are merged into `main`
5. **The repository is PUBLIC** — see the blocker below

## Blocker: the repository is currently private

A private repository cannot be read by ChatGPT, Claude, Gemini or Copilot. If
the repo is still private when the prompts are sent, both models will grade a
link they cannot open, and the responses will be guesses. The rubric awards
marks for prompts that are specific and for responses that reflect the actual
project, so this would cost marks in two categories at once.

The repository must be switched to public before the AI evaluation is run, and
it needs to be public for the instructor to grade it from the submitted link.

This is the one item in the project that no amount of writing can work around.
