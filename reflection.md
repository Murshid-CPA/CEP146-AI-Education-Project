# Part A — AI Grading Reflection

Led by Liria (Member 4). Both full prompts and responses are in [`ai-evaluation/ai-model-1.md`](ai-evaluation/ai-model-1.md) and [`ai-evaluation/ai-model-2.md`](ai-evaluation/ai-model-2.md).

**How we ran it.** Both models got the identical prompt on Dec 16, 2026, with the full rubric inside it. Our repository was still private at that point, so instead of the repo link we pasted in the README, the source summary, Part B of this reflection and a list of our pull requests, issues and discussions. The video link was public. This matters for reading the scores below: neither model could open the repository, so both graded only what we pasted.

## A1. AI Model 1 — Google Gemini

- **Model:** Google Gemini (gemini.google.com, model picker on "Auto"), submitted Dec 16, 2026
- **Scores:** Content and Presentation 19/25 · GitHub Collaboration 17/25 · AI Evaluation Setup 14/25 · Reflection Quality 15/25 · **Total 65/100**
- **Strengths it named:** the video's "The results" slide comparing the general chatbot (+48% practice, −17% exam) with the tutor (+127% practice, no exam drop); the PR #5 QA correction loop and the 2023 vs 2026 fix in B3; the README pulling everything into one place.
- **What it said to fix:** merge PR #4 so the AI evaluation and Part A are on main; trim the video to under 3:00 and make sure all four voices are in it; spread commits across all four members and make the repo public.

## A2. AI Model 2 — ChatGPT

- **Model:** ChatGPT, "6.3 Astra Medium" (chatgpt.com), submitted Dec 16, 2026
- **Scores:** Content and Presentation 12/25 · GitHub Collaboration 20/25 · AI Evaluation Setup 10/25 · Reflection Quality 12/25 · **Total 54/100 (it called this provisional)**
- **Strengths it named:** PR #5 as a real review workflow; B3 naming a specific research error instead of saying "AI can make mistakes"; a clear central argument in the README's Key Findings.
- **What it said to fix:** finish and merge both AI evaluations (up to 15 marks); write the comparative reflection (up to 13); cut the video to about 2:55 and name the UNESCO event explicitly in the README. It also suggested adding the original Bastani et al. (2025, PNAS) study as a third source.

## A3. Comparison

| Category | Gemini | ChatGPT |
|---|---|---|
| Content and Presentation | 19 | 12 |
| GitHub Collaboration | 17 | 20 |
| AI Evaluation Setup | 14 | 10 |
| Reflection Quality | 15 | 12 |
| **Total** | **65** | **54** |

**Where they agreed.** Both flagged the same three problems in the same order of importance: the AI evaluation and Part A were sitting in an unmerged PR, the video is 3:13 and over the 3:00 limit, and the repository could not be inspected. Both picked PR #5 and B3 as our strongest evidence of real collaboration and real verification.

**Where they disagreed, and why.** The 7-point gap on Content comes almost entirely from the video. Gemini says it watched it and quotes timestamps, slide titles and "three distinct voices". ChatGPT opened the same link, got stuck at 0:00, said so, and gave no credit for anything it could not see. On the facts it was the reverse: Gemini said it could not check UNESCO or the OECD and only compared our numbers with each other, while ChatGPT went to UNESCO, the OECD report and the original PNAS paper and confirmed all five statistics.

**Which was more useful.** ChatGPT. It was harsher, but every deduction came with a reason we could check, it was honest about what it could not see, and its fact-check added things we did not have: that 127% is a relative difference, that the tutor group showed "no statistically significant difference" rather than an improvement, and that the 93% and 63% are academics' perceptions, not measurements of students. Gemini's feedback on delivery is something ChatGPT could not give us at all, but we cannot tell how much of it came from actually watching the video.

## A4. Do we agree with the AI's grade?

Partly. We think both totals are too low, for a reason both models stated themselves: they were grading a private repository from a summary, before this reflection and the evaluation files were merged. ChatGPT gave 0/5 on three AI-setup criteria because it could not see the files, not because they did not exist. Its own estimate once the work is complete was 85–95.

We do agree with three deductions. The video is 3:13, which is over the limit, and that is a fair loss on Content. The README does not name UNESCO Digital Learning Week or its dates, even though that event is our current-event hook. And our main branch does not show commits from all four members; some of the work (the slides, the video) was uploaded rather than committed through a branch.

We disagree with Gemini's claim that only three voices are in the video. That is the kind of detail a model can state with confidence without our being able to check how it got there, which is exactly what our prompt asked it not to do.

## A5. What we learned about AI grading

1. **The two models failed in opposite directions.** One was confident about a video it may not have watched properly and cautious about facts it could have looked up. The other was honest about the video and thorough on the facts. Running two models showed us that.
2. **AI grades what it can see, not what exists.** Both models penalised us for files that were in an open pull request. A human instructor with repo access would not. An AI grade is only as good as the access it is given.
3. **Asking it to admit what it could not see was the most useful line in our prompt.** ChatGPT quoted that line back to us. Without it, we would have had two confident grades and no way to tell which parts were real.
4. **The fact-check mattered more than the score.** No model found an error in our numbers. ChatGPT did improve how we should word them, and that change is worth more than a few rubric points.

---

# Part B — AI Research Assistance Reflection

## B1. How You Used AI During Research

We used ChatGPT and Claude to assist with our group project.

Murshid used ChatGPT to select a recent AI current event, identify research sources, organize findings and prepare research documentation.

Liria used Claude to create an assignment checklist, draft AI evaluation prompts and assist with fact-checking research statistics against the original sources.

## B2. What Worked Well

ChatGPT helped Murshid narrow down a broad topic into a manageable research project by identifying relevant publications from UNESCO and the OECD.

Claude helped Liria identify a potential problem with the presentation duration. It calculated that speaking too quickly could result in a video shorter than the required minimum of 2 minutes and 30 seconds.

These examples demonstrate how AI helped us organize research and identify potential problems before submission.

## B3. What Did Not Work Well

AI-generated research summaries required independent verification.

For example, our initial research did not clearly distinguish between the mathematics experiment conducted in Türkiye in 2023 and the OECD report published in 2026. Liria verified the information against the original sources, and we corrected our research documentation.

Claude also identified information from AI-policy tracking websites that disagreed on dates and figures. Liria avoided citing these websites and checked the statistics directly against UNESCO and OECD publications.

We also noticed that AI could accept an assumption without questioning it.

These experiences showed us that AI-generated information should not automatically be treated as verified research.

## B4. Overall Reflection

Using AI made our research more organized and efficient. However, we learned that AI should support human research rather than replace independent thinking and verification.

In future projects, we would continue using AI for brainstorming, explanations, research organization and identifying potential problems while independently checking important information.

Our most important lesson is that AI can be a valuable assistant, but users remain responsible for the accuracy and quality of their work.
