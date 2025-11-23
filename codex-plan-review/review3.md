# Review of plan.md

## Findings

1. **Latency requirements ignored**  
   The spec states that the mic press → judgement → attack feedback loop must feel immediate (1–2 s) and that screen transitions should be tuned for kid comfort (`kids_english_rpg_pronunciation_spec.md:662-669`). The roadmap only lists a vague “パフォーマンス最適化” late in Phase 6 (`plan.md:117-119`) and contains no backlog item, acceptance criterion, or test plan that enforces the concrete latency targets. Without tracking these NFRs, it is likely the MVP ships with recognizer lag that violates the experience bar. Please add explicit tasks (e.g., timing instrumentation, performance budgets in QA checklists) in early phases so the latency goal is part of the definition of done.

2. **Kid-safety constraints (no ads/external links/personal data) absent from the plan**  
   Non-functional requirement 8.2 forbids ads, external links reachable from the child flow, and unnecessary personal info collection (`kids_english_rpg_pronunciation_spec.md:671-680`). None of the phase checklists or risk mitigations call this out (`plan.md:70-115`, `plan.md:441-458`), so the project has no explicit guardrails to keep marketing popups or name-entry fields out of the kid UI. Introduce NFR tasks/acceptance criteria (e.g., “Title/Stage/Battle UIs verified to have no outbound links or personal-info inputs”) and include them in QA to ensure compliance.

3. **Portrait/touch-only device requirement not planned**  
   Section 8.3 makes portrait layouts and touch/mic-only controls mandatory for v1 (`kids_english_rpg_pronunciation_spec.md:683-688`). The Phase 2 UI backlog just lists generic screens (`plan.md:71-85`) without noting orientation constraints or the need to audit keyboard/mouse paths. Without a dedicated UX task, the app could default to desktop-friendly layouts or require pointer hover interactions, contradicting the target device spec. Please add work to define and verify portrait-responsive designs and to confirm every battle interaction works via touch + mic alone.
