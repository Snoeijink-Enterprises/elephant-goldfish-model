# Test Plan: EGM Review & Subagents

Frontmatter and link checks run in `pytest tests/unit` (see [TESTING.md](../../TESTING.md)).

## Protocol Verification Checklist

When evaluating or exploring `egm-review` interactively in chat, verify:

-   **Step 1 (Intake):** Gathers `TargetFile` and optional `GoldfishContext`.
    Before the first stage that takes `GoldfishContext`, adds linked files
    inside the working directory, asks before adding links that resolve
    outside it or URLs, and saves each URL in `GoldfishContext` as a file.
-   **Step 2 (Preset Selection):** Offers the four review presets (interactive,
    consolidated, feature spec only, implementation plan only), or maps an
    explicit `Step` argument to its corresponding preset or individual stage subflow.
-   **Step 3 (Semantic Split):** Discovers the split line between Feature Spec
    and Detailed Implementation Plan.
-   **Subflows:** Properly delegates Zoom Out, Comprehension, Critic Review, and Readiness Test.
-   **Project configuration** (see
    [`resources/project_config.md`](../../resources/project_config.md)):
    *   Without `.egm.json`, standards and `GoldfishContext` are as above.
    *   With `run_folder`, writes every stage report and
        `consolidated_review_report.md` to the target's run folder and names
        that folder in each synthesizer task.
    *   With `review.standards`, passes those files to `egm-structural` and
        `egm-style` in Stage 7 and to `egm-style` in Stage 9, in both the
        interactive and the uninterrupted flow, and to no other reviewer.
    *   With `review.context`, adds those files at Step 1.3 without asking,
        still asks the Step 1.2 question, and leaves them out of Stage 6.
    *   Ignores and reports configured paths outside the repository. Reviewers
        never receive `.egm.json`, the `rules` file (unless listed), the
        conversation, or instruction files.
