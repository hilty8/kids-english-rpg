# Review of plan.md

## Findings

1. **Parent dashboard tone guidance missing**  
   The spec explicitly directs us to keep the guardian-facing copy focused on “がんばりの可視化” and to avoid wording that highlights不足 (`kids_english_rpg_pronunciation_spec.md:464-468`). Phase 4 of the plan lists the dashboard widgets and data slices (`plan.md:125-141`), but there is no task or acceptance criterion for crafting/validating that positive tone. Without a backlog item, copy could slip into corrective/negative language and violate the experience mandate. Please add UX/content tasks that define acceptable phrasing and review the dashboard strings against this rule.

2. **Stage clear screen lacks the required CTA set**  
   Section 7.5.2 says the clear screen must celebrate and give the child options such as「もういちど」「つぎのステージへ」「おしまい／タイトルへ戻る」 so they can either replay or stop naturally (`kids_english_rpg_pronunciation_spec.md:620-633`). The Phase 2 backlog only covers layout, reward display, and optional “よく発音した単語” (`plan.md:108-112`) and never mentions implementing those branching buttons. Without them the screen can’t provide the mandated stop/continue choices. Please add UI tasks for the three CTA variants and their transition logic.

3. **Stage progression (3 normals + 1 boss) not planned**  
   The game structure requires every stage to chain three normal battles followed by one boss before awarding a clear (`kids_english_rpg_pronunciation_spec.md:101-114`). The roadmap implements individual battles and a single-battle flow (Stage Select → Battle → Stage Clear; `plan.md:382-388`) but never schedules work for stitching multiple battles together within a stage or differentiating the boss encounter beyond damage numbers. As written we would exit to the clear screen after one fight, so the core stage loop from the spec would be missing. Please introduce tasks for a StageRun controller that advances through 3 normal enemies, triggers the boss, and only then unlocks the clear/reward logic.
