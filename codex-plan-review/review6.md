# Review of plan.md

## Findings

1. **Title screen still lacks the guardian entry CTA specified in the spec**  
   Phase 2 only asks for a portrait title layout with large tappable elements (`plan.md:95-100`), but it never schedules implementation of the 「おうちのかたへ」 button and PIN flow that section 7.2.2 of the spec demands. Without explicit backlog items, the dashboard remains unreachable from the required entry point. Please add tasks to design, place, and wire the guardian button (including PIN prompt) alongside the child-facing 「あそぶ」 CTA.

2. **Stage select work does not cover the six themed category icons / clear badges**  
   The plan simply states “タッチ操作のみでステージ選択可能” for the stage-select view (`plan.md:101-107`) but omits any commitment to build the six category-specific tiles with their illustrations and clear-status indicators called out in spec 7.3.2. Shipping a generic list would undermine the discoverability/celebration requirements. Introduce backlog items for designing those six themed icons and displaying the clear-state badges.

3. **Rank-specific positive copy/audio is unplanned**  
   While the battle UI tasks cover rank badges and animations (`plan.md:98-106`, `plan.md:162-170`), there is no work item for scripting the “Perfect!”/“Good job!”/“Nice try!” phrases and corresponding VO that section 4.4 requires to reinforce each outcome. If left unspecified, the app risks using neutral text or silence, weakening the motivational loop promised in the spec. Please add UX/content tasks to define, implement, and review the per-rank messaging (text + audio) in the battle results.
