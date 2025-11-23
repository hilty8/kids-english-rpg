# Review of plan.md

## Findings

1. **Stage clear rewards are missing from the plan**  
   The spec requires each stage clear to surface a simple reward so that children feel celebrated and can stop naturally (`kids_english_rpg_pronunciation_spec.md:213-215`, `kids_english_rpg_pronunciation_spec.md:623`). In the development plan the Stage Clear screen is scheduled (`plan.md:70-81`), but there is no task, data model, or UX note that covers generating, storing, or showing these rewards (a repo-wide search also shows no mention of ごほうび/報酬). Without explicitly planning reward assets and state, the shipped Stage Clear flow would miss a core motivational element of the product spec. Please add backlog items for defining reward types and wiring them into the screen.

2. **Parent dashboard summary omits the required battle/stage volume indicators**  
   Section 3.4/6.1.2 stresses that guardians should understand how many battles and stages their child cleared rather than only seeing elapsed time (`kids_english_rpg_pronunciation_spec.md:216-219`, `kids_english_rpg_pronunciation_spec.md:445-448`). The current plan only mentions “プレイ時間集計” in the dashboard API tasks and a generic “プレイサマリー表示” in the UI section (`plan.md:87-95`, `plan.md:253-255`), so there is no commitment to expose battle count or stage clear count. That gap would leave the dashboard unable to meet its stated goal. Consider extending the summary API/UX tasks so they explicitly surface `battleCount` and `stageClearCount` aggregates.

3. **Guardian view lacks the category context that the spec mandates**  
   The spec requires each spoken expression in the dashboard to show both the repetition count and the category it belongs to, plus an optional highlight of frequently played categories (`kids_english_rpg_pronunciation_spec.md:449-458`). The roadmap only covers utterance history and “TOP3” words (`plan.md:87-95`, `plan.md:253-255`) and never mentions showing the associatedカテゴリやカテゴリ別ランキング. That means the MVP, as written, would not help parents see which learning domains their child touched. Please add work items to include category labels in the utterance list/top section and an aggregate “よく遊んだカテゴリ” highlight as described in the spec.
