# Science skills in this fork

This fork of `ArjanCodes/agent-baseline` adds seven science skills to the
shared ones, so that every research project takes them from one place.

| Skill | What it covers | From |
|---|---|---|
| `science-philosophy` | The maintainer's view of good science | GeeseWind (with three beliefs from its round 1) |
| `science-session` | Starting, running and closing one piece of research | highres-variability |
| `science-data` | Traceable data chain, large data on a small computer | highres-variability |
| `science-analysis` | Designing analyses and stating results | highres-variability |
| `science-climate-ecology` | Climate data for ecology, animal tracks | highres-variability |
| `science-story` | Writing, with `references/article-course.md` (course and writing-centre rules) | GeeseWind (newest) |
| `science-review` | Review before handover, independent reader, feedback rounds; `scripts/check_references.py` | GeeseWind (newest) |

Merged on 2026-12-27. `science-philosophy`, `science-story` and
`science-review` were identical in both projects apart from the "frozen"
banner, which is dropped here: versions are now this repo's history. The
four skills from highres-variability have not yet been used in GeeseWind;
read them once before relying on them there.

## Plan

### 1. Create the fork (maintainer, on GitHub)

Fork `ArjanCodes/agent-baseline` to `NSkyllas/agent-baseline` (the
"Fork" button). Then, in this clone:

```sh
git remote rename origin upstream
git remote add origin git@github.com:NSkyllas/agent-baseline.git
git push origin main science-skills
```

Merge `science-skills` into `main` of the fork (a PR on GitHub, or
`git checkout main && git merge science-skills && git push`).

### 2. Move each project onto the fork (one PR per project)

GeeseWind first, then highres-variability, then any new project. In each:

1. In `.agents/settings.yml`, set `skills.baseline: NSkyllas/agent-baseline`
   and list the skills under `skills.use`, or name the unwanted ones under
   `skills.ignore` (for example `site-audit`, `ui-consistency`,
   `unattended-work`, `release` in a research repo).
2. In the same commit, delete the repo's own copies of the `science-*`
   skills. Otherwise the sync stops: a shared skill may not have the name
   of one of the repo's own.
3. Move anything project-specific still in those skills into the
   `project` skill. Today that is nothing; the project copies of the
   reference check (`tools/check_references.py` in GeeseWind,
   `src/highres_variability/check_references.py` in highres-variability)
   can then go, with the `project` skill pointing to the skill's script.
4. Add `.github/workflows/shared-skills.yml` as the baseline README says
   ("Keep the skills up to date"), with
   `uses: NSkyllas/agent-baseline/.github/workflows/sync-skills.yml@<commit>`,
   and `.github/dependabot.yml`.
5. In the repo's settings on GitHub, Actions › General, tick "Allow GitHub
   Actions to create and approve pull requests".
6. Run the workflow once and merge its PR.

For highres-variability, decide first whether it leaves its frozen trial
version: the shared skills hold the same text, without the banner. Its
trial log `docs/feedback/skills.md` stays in that project.

### 3. Afterwards

- **Change a science skill here**, never in a project: the next sync
  would undo it. A rule right for one project only goes in its `project`
  skill.
- **Take Arjan's updates** now and then: `git fetch upstream && git merge
  upstream/main`. A clash is only likely if the baseline ever adds a skill
  named `science-*`.
- **A new project**: run this fork's `bin/install.sh` from the new repo's
  root, fill in its `project` skill, add the workflow (step 2.4–2.6).
- Scripts in a skill keep their name and path; a breaking change gets a
  new name.

## Limits on the maintainer's VPS

- No `gh`: forking, PRs and repo settings are done on GitHub, unless `gh`
  is installed in user space (a release tarball needs no sudo).
- No `yq`: `bin/check.sh` cannot run its settings checks here. The skill
  checks (frontmatter, references) pass; CI runs the rest.
