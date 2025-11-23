# Review of plan.md

## Findings

1. **Non-functional safety requirements are unaccounted for**  
   Spec section 8.2 mandates removing ads, blocking outbound links from the kids’ flow, and avoiding unnecessary personal data entry (`kids_english_rpg_pronunciation_spec.md:671-680`). The plan’s UI backlog and risk register cover many topics (`plan.md:70-115`, `plan.md:441-458`), but none of the phases mention implementing or validating those safety constraints. Without explicit tasks the team could unknowingly introduce ads, external links, or name entry fields, violating the core safety bar for a preschool product. Please add NFR tasks (e.g., “kid flow has no external links/ads” acceptance criteria and UX/content reviews) so these requirements are enforced.

2. **Pronunciation evaluation ignores required audio signals**  
   The spec makes volume and duration checks part of the mandatory inputs for rank judgement to prevent whispering or ultra-short clips from passing as GOOD (`kids_english_rpg_pronunciation_spec.md:271-289`). The current design only compares recognized text and confidence (`plan.md:330-357`), so a silent high-confidence misrecognition could still award GOOD. Add volume/duration thresholding (and corresponding logging) to the evaluation algorithm so it matches the defined criteria.

3. **No handling for silent/noise-only recordings**  
   Section 4.3 states that silence/noise should trigger a “re-try” prompt instead of issuing a rank, otherwise every attempt must return GREAT/GOOD/NICE TRY (`kids_english_rpg_pronunciation_spec.md:299-302`). The Web Speech API flow and evaluator shown in the plan (`plan.md:330-357`) always return a rank and never branch into a “record again” path when nothing meaningful is captured. This will produce NICE TRYs for accidental taps, contradicting the UX promise. Define a detection/UX path for no-input cases so the battle loop pauses and asks the child to try again instead of logging meaningless utterances.

4. **Guardian summary omits the time-window requirement**  
   The dashboard spec calls for “今日 / 直近◯日間” playtime so parents can see recent engagement, not just a lifetime total (`kids_english_rpg_pronunciation_spec.md:445-448`). The plan’s dashboard backlog lists generic “プレイサマリー表示” with play time/battle/stage counts but never specifies that those values must be scoped to “today” and a recent window (`plan.md:99-105`). Without those slices the MVP would miss one of the spec’s key reporting goals. Please add acceptance criteria or API parameters for filtering by day/week so the summary surfaces recent activity.
