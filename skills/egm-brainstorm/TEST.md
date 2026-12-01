# Test Plan: EGM Brainstorm Skill

Frontmatter and link checks run in `pytest tests/unit` (see [TESTING.md](../../TESTING.md)).

## Protocol Verification Checklist

When evaluating or exploring `egm-brainstorm` interactively in chat, verify:

-   **Step 1 (Open-Ended Clarification & Gate):** Drills down into half-baked concepts
    using open-ended chat questions (without structured question tools or multiple-choice lists)
    and enforces a user readiness checkpoint gate before subagent invocation.
-   **Step 2 (Upstream Multi-Lens Ideation):** Evaluates feature concepts across the
    6 specialized Goldfish perspective lenses (Contrarian/YAGNI, Cost/Quota Economics,
    UX Ergonomics, Migration & Compatibility, Observability & SRE, Tech Debt & Maintenance).
-   **Step 3 & 4 (Concepts Brief Deliverable & Handoff):** Compiles and saves the
    synthesized `concepts_brief.md` artifact for user review and handoff to
    `/egm-draft`.
-   **Project configuration** (see
    [`resources/project_config.md`](../../resources/project_config.md)):
    *   Without `.egm.json`, writes `concepts_brief.md` and publishes the RFC
        as described above.
    *   With `run_folder`, confirms a kebab-case change name before the first
        write, writes `<run folder>/concepts_brief.md`, and tells the user the
        folder. "Publish as RFC" keeps the brief there, does not copy it to
        `docs/designs/<feature_name>.md`, and updates
        `<designs_dir>/SITEMAP.md` only if it exists.
    *   With `templates.brief`, keeps the template's front matter and header,
        asks for placeholders it cannot fill, and keeps all five brief sections.
    *   With `rules`, reads the rules file during intake and asks when it
        conflicts with the skill.
