# QA Review — Slide Deck, 15 December 2026

**Reviewer:** Liria (Member 4, AI Evaluation and Quality Assurance Lead)
**Reviewed:** LogicForge AI in Education.pdf, 9 slides with speaker notes
**Author:** Member 2

Reviewed against the instructor's rubric and against the verified figures in
qa-fact-check.md. This is a review only — no changes have been made to the deck.

## Accuracy: passes

Every figure on the slides matches what was verified against the original
publishers. Nothing needs correcting for accuracy.

| Slide | Claim | Status |
|---|---|---|
| 2 | Sept 8–11, 2026, UNESCO Digital Learning Week, Paris | Correct |
| 5 | 93% believe students use generative AI; 63% perceive cognitive decline | Correct |
| 6 | About 1,000 high school students, Türkiye, three groups compared | Correct |
| 7 | Chatbot +48% practice / −17% exam; tutor +127% practice / ≈unchanged | Correct |

## Speaking split: excellent

The narration divides almost perfectly across four speakers, which is exactly
what the rubric asks for when it checks whether all members participate.

| Speaker | Slides | Words | Approx. time |
|---|---|---|---|
| Member 1 | 1, 2, 3 | 100 | 0:41 |
| Member 2 | 4, 5 | 91 | 0:38 |
| Member 3 | 6, 7 | 96 | 0:40 |
| Member 4 | 8, 9 | 94 | 0:39 |

## Three findings

### 1. The script is slightly short for the time limit

The narration totals **381 spoken words**. Measured against normal presentation
pace:

| Pace | Running time | Against the 2:30–3:00 limit |
|---|---|---|
| 130 wpm (slow) | 2:56 | inside |
| 145 wpm (normal) | 2:38 | inside |
| 160 wpm (brisk) | **2:23** | **under the minimum** |
| 170 wpm (nervous) | **2:14** | **under the minimum** |

People speak faster on camera than they do rehearsing. Three of the four
speakers only need to run slightly fast for the video to land under 2:30, and
the rubric penalises a video that is outside the window.

Two ways to fix it, either is fine:
- Add roughly 30 words of narration. That lifts the floor to about 2:30 even at
  a brisk pace.
- Or build in deliberate pauses: hold the discussion question on screen for
  three seconds before "Thanks for watching", and let each speaker pause at
  their handover.

Whoever records should **time the final cut before uploading** rather than
trusting the estimate above.

### 2. Slide 9 points viewers at a GitHub Discussion they cannot open

Slide 9 says "Join the conversation in our GitHub Discussion." The repository
is currently private, so anyone watching the video — including the instructor
grading it — would follow that and find nothing. This is a second, more visible
reason the repository needs to be public before submission.

### 3. Agreed with the three corrections already raised

Member 1's review flagged the team names on slide 1, naming the UNESCO Chairs
Network Survey on slide 5, and clarifying the 2023 experiment date on slide 6.
All three are correct and worth making.

## Not a problem, worth noting

The deck was committed straight to `main` rather than through a branch and
pull request. The rubric asks that branches and pull requests be used, and the
project already satisfies that through PR #2 and PR #4, so this does not cost
anything. Worth keeping to branches for the remaining changes.

## Update, 16 December 00:40 - video participation settled

All four members are recording, so the deck stands exactly as written and the
narration assignments on slides 8 and 9 do not change. The earlier note in this
file about reassigning them is withdrawn.

The instructor has separately confirmed that not every member is strictly
required to appear, but since all four are speaking anyway, nothing in the AI
evaluation prompts needs to mention it. Those prompts have been cleaned up.

The timing finding is the one that still matters. 381 spoken words is about
2:38 at a normal pace and roughly 2:23 if the speakers are brisk, which is
below the 2:30 minimum. Four speakers handing off will add a little, but the
margin is thin either way. Pause at each handover, hold the discussion question
on screen for about three seconds before the closing line, and measure the
exported file before uploading.
