# Project Configuration (`.egm.json`)

A repository can declare how EGM fits its documentation: where a run writes its
files, which templates a brief and a draft start from, which extra files the
reviewers read, and which folders the drift report skips. It does so in an
optional file `.egm.json` in the repository's top folder.

Without that file nothing in this document applies, and every skill works as
its `SKILL.md` says. With it, this document overrides the skill text where the
two differ, for the keys the file sets. A key that is not set keeps the skill's
behaviour.

## Find and check the file

1. **Top folder**: the root of the git repository that holds the working
   directory (`git rev-parse --show-toplevel`). Outside a git repository, the
   top folder is the working directory. Read `<top>/.egm.json` only; do not
   look in other folders.
2. **Format**: JSON. Every key is optional:

   ```json
   {
     "version": 1,
     "rules": "docs/how-we-document.md",
     "designs_dir": "docs/designs",
     "run_folder": "docs/designs/{change}",
     "templates": { "brief": "docs/templates/brief.md", "draft": "docs/templates/design.md" },
     "review": { "standards": ["docs/how-we-document.md"], "context": ["docs/architecture.md"] },
     "drift": { "exclude": ["docs/archive"] }
   }
   ```

3. **Errors**: if the file is not valid JSON, or `version` is set to anything
   other than `1`, tell the user what is wrong and ask whether to continue
   without the file. Name any key this document does not describe and ignore
   it.
4. **Paths**: resolve every path against the top folder, following symbolic
   links. Do not use a path that resolves outside the top folder or a file that
   does not exist: tell the user and continue as if that key were not set. A
   reviewer reads every file you pass it, so a configuration must not be able to
   point reviewers at files outside the repository.
5. **Tell the user** in one line that you found `.egm.json` and which keys you
   apply.

## `rules`: the repository's documentation rules

Read this file during intake, together with the other context you gather, in
every skill that reads this document. Follow it where it does not conflict with
the skill. When it conflicts, tell the user and ask which to follow. It is for
you, the Elephant: do not pass it to reviewers. A repository that wants
reviewers to apply it lists it under `review.standards`.

## `run_folder`: where a run writes its files

`run_folder` is a folder path that can contain the placeholder `{change}`.
Replace `{change}` with a short kebab-case name for the change (for example
`webhook-retries`):

- If the skill starts on a file that already lies in a run folder (a brief, a
  draft, or a review target), use that folder and its name. Do not ask.
- Otherwise propose a name and confirm it with the user before you write the
  first file. Reuse it for the rest of the run.
- A `run_folder` without `{change}` is one folder that every run shares.

Write every file that the skill would write to the working directory or the
harness's artifact directory into the run folder instead: `concepts_brief.md`,
`design_draft.md`, the stage reports, `consolidated_review_report.md`,
`goldfish_review_report.md`, and pages saved from URLs for `GoldfishContext`.
Create the folder if it does not exist, and tell the user its path. Look for
predecessor files there first (for example `egm-draft` Step 1 checks
`<run folder>/concepts_brief.md` before the other locations). If the change name
is not known yet and several run folders hold a brief, list them and ask which
one to use.

When you spawn `egm-synthesizer`, put the line
`EGM artifact directory: <absolute run folder path>` in its task, so it writes
its report there.

When more than one rule names an output folder, use the first that applies:

1. An `EGM artifact directory:` line in the user's prompt.
2. `run_folder` from `.egm.json`.
3. An `EGM artifact directory:` line in an agent instructions file.
4. The working directory, or the harness's artifact directory.

`egm-drift-report` has no change name, so it keeps writing its report where its
`SKILL.md` says.

### Finished work stays in the run folder

With `run_folder` set, nothing is copied out of the run folder. The repository
moves an approved design to its own place itself.

- **Brief**: the published brief is `<run folder>/concepts_brief.md` (see
  "Publish as RFC" under `templates.brief`).
- **Design**: the finished design is `<run folder>/design_draft.md`. In
  `egm-draft` Step 6, run Step 6.1 (reconcile) and Step 6.5 (formatting) on
  that file, and skip Steps 6.2 to 6.4: do not ask for a target folder and do
  not write `<DESIGN_DIR>/<FEATURE>.md`. Apply the sitemap rule under
  `designs_dir`. In Step 6.6, give `<run folder>/design_draft.md` as
  `<DESIGN_PATH>`.

## `designs_dir`: where designs are listed

- `egm-draft` Step 6.2, only when `run_folder` is not set: bind
  `[DiscoveredPath]` to `designs_dir` instead of probing the workspace. Still
  present the gate, so the user can choose another folder.
- The sitemap is `<designs_dir>/SITEMAP.md` for `egm-brainstorm` "Publish as
  RFC" and, with `run_folder` set, for `egm-draft` Step 6. Update it only if it
  exists; never create it. Without `run_folder`, `egm-draft` Step 6.3 keeps
  using `<DESIGN_DIR>/SITEMAP.md`.

## `templates`: the shape of a brief and a draft

### `templates.brief` (`egm-brainstorm`)

Start `concepts_brief.md` from this file instead of the structure in the skill:

- Keep the template's front matter, title, and header lines in place of the
  skill's `# [Feature Name]`, `Author`, and `Date` lines. Fill each placeholder
  with facts from the conversation (the change name, the date, links the user
  gave). Ask the user, one question at a time, for a placeholder you cannot
  fill. Never invent a value.
- Keep the skill's sections under their names: Overview, Analysis, Goals vs.
  Non-Goals, Alternatives Weighed, and Key Decisions & Staging for Next Steps.
  Use the template's order. If the template lacks one of them, add it after
  the template's sections and tell the user: `egm-draft` reads Alternatives
  Weighed and has no other source for it.
- Fill any extra section the template has. Keep the template's comments: they
  guide the people who edit the file.

"Publish as RFC" (Step 4, Option 0) does not copy the brief to
`docs/designs/<feature_name>.md`. The brief is already in the run folder as
`concepts_brief.md`: confirm it is saved there, apply the sitemap rule under
`designs_dir`, and give the user its path for the `egm-draft` command.

### `templates.draft` (`egm-draft`)

Use this file wherever the skill names `references/design_doc.md`. Fill its
front matter and header lines as for the brief. Keep the section-by-section
loop and its approval gates. Each step drafts the template sections that match
its own sections by name or close synonym:

| Step | Sections |
| --- | --- |
| Step 2 | Overview, The Problem, Goals, Non-Goals |
| Step 3 | Technical Plan |
| Step 4 | Alternatives Considered |
| Step 5 | Detailed Implementation Plan |

A template section that matches none of these belongs to the step of the
nearest matched section above it in the template. Sections above the first
match belong to Step 2. Name every section a step drafted in its approval gate.
If the template has no section for a step, add the skill's section where the
template's order puts it and tell the user.

## `review`: what the reviewers read

Reviewer isolation does not change. Reviewers receive the task, the target, the
persona and standard paths, and `GoldfishContext`, as files. Never pass them
`.egm.json`, the `rules` file (unless it is listed here), the conversation, or
agent instructions files.

### `review.standards`

These files are documentation rules, so they go to the reviewers that judge a
document's form: `egm-structural` and `egm-style`. Add their absolute paths to
those reviewers' standards, after any standard the skill already maps:

- `egm-review`: Stage 7 (`egm-structural`, `egm-style`) and Stage 9
  (`egm-style`), in the interactive flow and in the uninterrupted flow.
- `egm-review-loop`: add them to `Standards` for `egm-structural` and
  `egm-style` when either is in `Reviewers`, and show them in the Step 1
  configuration. If neither is in `Reviewers`, show the files in that
  confirmation and ask which reviewer, if any, should apply them. When
  `egm-review` calls the loop with the files already in `Standards`, do not add
  them twice.

### `review.context`

Add these files to `GoldfishContext`: in `egm-review` at Step 1.3, together with
the linked files; in a standalone `egm-review-loop` run, at intake. They are
inside the repository, so they need no approval. They do not replace the Step
1.2 question about extra context. Like the rest of `GoldfishContext`, they are
not passed to Stage 6.

## `drift.exclude`: what the drift report skips

In `egm-drift-report`, skip every document whose path is an excluded path or
lies under one. When you locate source files, ignore files under an excluded
path. Name the skipped folders once at the top of the report.
