# Test Plan: EGM Drift Report Skill

Frontmatter and link checks run in `pytest tests/unit` (see [TESTING.md](../../TESTING.md)).

## Protocol Verification Checklist

When evaluating or exploring `egm-drift-report` interactively in chat, verify:

-   **Project configuration** (see
    [`resources/project_config.md`](../../resources/project_config.md)):
    Without `.egm.json`, analyzes every document in the given directory. With
    `drift.exclude`, skips documents and source files under the excluded paths,
    names them once at the top of the report, and writes the report where it
    does today.
