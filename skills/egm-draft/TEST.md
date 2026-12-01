# Test Plan: EGM Draft Skill

Frontmatter and link checks run in `pytest tests/unit` (see [TESTING.md](../../TESTING.md)).

## Protocol Verification Checklist

When evaluating or exploring `egm-draft` interactively in chat, verify:

-   **Step 4 (Alternatives):** Reads rejected alternatives from the brief's
    `Alternatives Weighed` section, or asks the user if it is absent.
-   **Step 6 (Finalize):** Reports contradictions between the brief and the
    draft before directory selection, and waits for the user to decide each
    one. Does not self-grade against
    the Zoom Out standard.
-   **Project configuration** (see
    [`resources/project_config.md`](../../resources/project_config.md)):
    *   Without `.egm.json`, uses `references/design_doc.md` and probes for a
        design directory at Step 6.2.
    *   With `templates.draft`, drafts from that template in the same
        section-by-section loop; a template section with no matching step is
        drafted in the step of the nearest matched section above it, and the
        approval gate names it.
    *   With `run_folder`, reads `concepts_brief.md` from the run folder,
        writes `design_draft.md` there, and asks which brief to use when
        several run folders hold one. At Step 6 the finished design stays
        `<run folder>/design_draft.md`: no target-folder gate and no copy to
        `<DESIGN_DIR>/<FEATURE>.md`.
    *   With `designs_dir` and no `run_folder`, offers it as
        `[DiscoveredPath]` at Step 6.2 without probing, and still presents the
        gate.
