# Review of plan.md

## Findings

1. **Title screen plan omits the required parent-entry button**  
   The spec mandates that the landing screen always expose both the child-facing「あそぶ」CTA and a dedicated「おうちのかたへ」button that routes caretakers to the dashboard (`kids_english_rpg_pronunciation_spec.md:527-549`). Phase 2 only calls for a portrait layout and large child button on the title view (`plan.md:95-101`), and there is no backlog item for rendering or wiring the parent CTA/PIN flow on that screen. Without planning that element the dashboard becomes unreachable from the place the spec requires. Please add explicit work items for the parent button, its navigation, and PIN gating.

2. **Stage select screen lacks the six themed category icons**  
   Section 7.3 requires that all six learning categories appear as visually distinct stage icons (e.g., forest for Animals) so children immediately see what each choice means, optionally including clear-state badges (`kids_english_rpg_pronunciation_spec.md:550-571`). The current Phase 2 tasks just say “ステージ選択画面…タッチ操作のみでステージ選択可能” (`plan.md:101-107`) with no commitment to produce the six category-specific tiles, art, or clear indicators. Without those deliverables the screen could ship as a plain list, violating the discoverability goal of the spec. Add backlog items for designing and implementing the six themed icons and their clear-status badges.

3. **Rank-specific copy/audio direction is missing**  
   The spec spells out the UX tone per rank—GREAT should use celebratory phrases like “Perfect!”, GOOD should reinforce success, and NICE TRY should deliver encouraging “Almost!” messaging so every attempt feels positive (`kids_english_rpg_pronunciation_spec.md:304-315`). The plan covers effects and damage logic but never assigns work for crafting those textual/audio responses; Phase 2/5 only mention general feedback UI and animation (`plan.md:99-111`, `plan.md:162-170`). Without writing tasks, the team might reuse generic text or leave it undefined, undermining the motivational loop described in the spec. Please include content/UX tasks to script the per-rank phrases/voiceovers and verify they appear in-game.
