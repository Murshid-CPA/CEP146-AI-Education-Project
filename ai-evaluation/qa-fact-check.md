# QA Fact-Check — Member 4

**Reviewer:** Liria (Member 4, AI Evaluation and Quality Assurance Lead)
**Date:** December 15, 2026
**Scope:** every checkable claim in `research-notes/research-notes.md` (PR #2)

The grading rubric asks whether "the information is accurate and well-explained."
An AI grader will check the numbers, so they were checked here first against the
original publishers rather than against commentary.

## Result summary

| Claim in the research notes | Verdict | Source checked |
|---|---|---|
| UNESCO Digital Learning Week held September 2026 | **Confirmed** — 8–11 September 2026, UNESCO HQ, Paris | unesco.org |
| Theme of the event | **Confirmed** — "Education in the age of AI: Facts \| Frictions \| Frontiers" | unesco.org |
| 93% of academics believe students use generative AI for assignments | **Confirmed** | UNESCO second annual survey of its Chairs network, released on day 1 of DLW |
| 63% perceive a decline in students' cognitive capacities | **Confirmed** | same survey |
| OECD Türkiye experiment, ~1,000 high school students | **Confirmed** — grades 9–11, six 90-minute sessions, three conditions | OECD Digital Education Outlook 2026 |
| General-purpose chatbot: +48% practice, −17% exam | **Confirmed** | same |
| Educational tutor: +127% practice, roughly unchanged exam | **Confirmed** — the report describes the harm as "largely mitigated" | same |

Nothing in the research notes was found to be wrong. That is a good position to
be in going into the AI evaluation.

## Three corrections to make before merging PR #2

1. **The Türkiye experiment was run in 2023, not 2026.** The OECD *report* is
   from 2026 and discusses it. As written, section 5 can be read as saying the
   experiment itself is recent. One clause fixes it: "a 2023 field experiment
   reported in the OECD Digital Education Outlook 2026."

2. **Give the report its full title.** It is *Digital Education Outlook 2026:
   Exploring Effective Uses of Generative AI in Education*. A grader checking
   sources will find it faster, and it looks like the group actually opened it.

3. **Two strong numbers are missing from the UNESCO survey.** Fewer than 1% of
   the academics surveyed favoured banning AI outright, and only 2% favoured
   unrestricted use. That is a better argument than either extreme and it fits
   the group's own conclusion.

## SOURCES.md — real URLs

The research notes currently say "Full references will be documented in
SOURCES.md." These are the links to use:

- UNESCO, *Digital Learning Week 2026*, 8–11 September 2026, UNESCO HQ, Paris.
  https://www.unesco.org/en/weeks/digital-learning
- UNESCO, *Education Ministers call for education to remain a common good in the
  age of AI at UNESCO's Digital Learning Week*, 9 September 2026. Contains the
  93% and 63% survey findings.
  https://www.unesco.org/en/articles/education-ministers-call-education-remain-common-good-age-ai-unescos-digital-learning-week
- OECD, *Digital Education Outlook 2026: Exploring Effective Uses of Generative
  AI in Education*. Source of the Türkiye mathematics experiment.
- Bastani et al., the Türkiye GPT-4 field experiment the OECD report draws on.

Use the UNESCO and OECD pages themselves as the citations. Secondary summaries
of these findings disagree with each other on details and should not be cited.
