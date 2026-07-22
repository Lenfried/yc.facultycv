# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`yc.facultycv` is a **Plone 6 add-on** (Zope/Dexterity content types, Python) for York College (CUNY) that lets faculty enter and submit CVs and drives the Personnel & Budget (P&B) committee review/promotion workflow. It's a Dexterity rewrite of the older `Products.FacultyCV` Archetypes product (Archetypes isn't supported on Plone 6+). A companion React/Volto frontend add-on (`volto-facultycv`) lives in a separate repo and is not part of this codebase.

There is no relational database — Plone uses ZODB, so "schema" is expressed as GenericSetup XML profiles (`src/yc/facultycv/profiles/default/`) plus Dexterity Python schema interfaces (`src/yc/facultycv/content/`), not migration files.

## Commands

This project uses `zc.buildout` + `tox`, not plain `pip`/`pytest`. There's no `bin/` present until buildout has been run.

```bash
# Build a test instance for a specific Plone version and run its full suite
# (bootstrap, install, then run tests + robot + code-analysis)
tox -e py37-Plone52          # Plone 5.2 / Python 3.7
tox -e py27-Plone51          # Plone 5.1 / Python 2.7
tox -e py27-Plone43          # Plone 4.3 / Python 2.7 (legacy)

# Once bin/ exists (after a tox/buildout run), run tests directly:
bin/test -v1 --auto-color                      # full suite
bin/test -m yc.facultycv.tests.test_ct_poe      # a single test module
bin/test -m yc.facultycv.tests.test_ct_poe -t test_name  # a single test

# Lint (flake8 + isort), matches [lint] in tox.ini
tox -e py37-lint

# Auto-fix import ordering
tox -e isort-apply

# Coverage report after a test run
tox -e coverage-report

# Build a plain instance without running tests
tox -e build_instance
```

`base.cfg` is the buildout entry point; `buildout.cfg` extends one of `test_plone43.cfg` / `test_plone50.cfg` / `test_plone51.cfg` / `test_plone52.cfg` (uncomment the one you want, defaults to Plone 5.2). Per-version pinned dependencies live in `constraints_plone*.txt`; `requirements.txt` is shared across versions.

The `[code-analysis]` buildout part runs flake8/isort/etc. against `src/yc` and is invoked automatically inside `tox` test runs, not just lint envs.

## Architecture

### Content types (`src/yc/facultycv/content/`)

- **`Faculty`** (portal_type `faculty2`) — the central content type. Large Dexterity schema split into fieldsets: basic info, Education (DataGridField rows: degree/institution/area/year), Experience, Publications (books, articles, refereed/non-refereed proceedings, chapters, monographs, reviews, presentations, patents), and Other Information (honors, grants, service, courses taught).
  - Important: many "personal info" fields (name, email, dept, teachingTitle, orgStatus, etc.) are **not stored on the content object**. They're `@property` getters that pull live from the linked Plone user via `api.user.get(username=self.userid)`, backed by the extended member schema in `profiles/default/userschema.xml`. When adding a faculty-facing field, decide up front whether it belongs on the user schema (identity/org data) or the content schema (CV data) — don't assume a field can just be added as a plain schema field if it conflicts with a user-schema-backed property of the same name.
  - Several vocabulary-backed `Choice` fields (degree, publication status) were reworked to free-text `TextLine`/`TextArea` to match the original Archetypes product's behavior — see `getDegreeVocabulary` and `getStatusVocabulary` in `faculty.py`, which still exist but are currently unused by their fields. There's a large commented-out block of fields (ssn, citizen, tenure, address, homePhone, etc.) intentionally disabled because they don't exist in the original Archetypes FacultyCV — don't re-enable without confirming this against the original product's intent.
- **`Staff`** (`staff2`) — parallel to Faculty for non-faculty profiles.
- **`Poe`** — a simplified profile type; the only content type with meaningful unit test coverage (`tests/test_ct_poe.py`, `tests/robot/test_ct_poe.robot`).
- **`SymposiumTalk`** — child item under a Faculty object; several fields default from the parent Faculty's data.
- **P&B action types** (`pbaction`, `pbactionclt`, `pbactionleave`, `pbactionportfolioa/b/c`, `pbactionscholar`) — submissions that move through the P&B review workflow. Their default factories pull identity fields (name, employeeID, teachingTitle, orgStatus) from `context.aq_parent` (the parent Faculty object), and they carry `NamedBlobFile` uploads for supporting documents.

### Workflows (`profiles/default/workflows/`, bound in `workflows.xml`)

- `employee` — bound to `Faculty`/`Staff`.
- `p-b-action-application-process-2022` and `-2024` — bound to the `pb-*` action types and `SymposiumTalk`; implement the multi-stage department/college voting process shown in `P-and-B-Workflow-Chart.png` / `faculty-cv-workflow.jpg`. Older workflow ids (`-2015`, `-2019`, plain `p-b-action-application`) are still referenced in `workflows.xml` bindings but no longer have a corresponding definition folder — treat those bindings as stale/legacy rather than a bug to fix reflexively.
- FTI variants under `profiles/default/types/` map specific review stages (e.g. `pb-promotion-full`, `pb-reappointment-1` through `-7`, `pb-clt`, `pb-leave-request`, `pb-scholar-incentive-award`) to these workflows.

### Voting system

`behaviors/college_vote.py` / `department_vote.py` define `ICollegeVote`/`IDepartmentVote` behaviors; custom permissions for them (`DoCollegeVote`, `ViewCollegeVote`, `DoDepartmentVote`, `ViewDepartmentVote`, `CanClearVotes`, `ShowView`) are declared in `src/yc/facultycv/__init__.py` and wired in `rolemap.xml`. `event_handlers.py` subscribes to `pbActionModified` and tallies dept/college vote counts on workflow transitions (e.g. closing dept voting). `api/services/college/get.py` and `api/services/department/get.py` expose `plone.restapi` endpoints so the Volto frontend can read/cast votes; `viewlets/college.py`/`department.py` render the equivalent widgets server-side.

### Views (`src/yc/facultycv/views/`)

Four faculty/staff-facing views referenced in the README: `profile_default`, `cv`, `enhanced_c_v` (all on `Faculty`), and `profile_staff` (on `Staff`). Also directory/search views (`overview*.py`) and a large migration view (`cvmigration.py`, plus `voltomigration.py`/`voltoimport.py`) implementing the `@@cvmigration` / `@@voltomigration` / `@@voltoimport` migration path documented in `migration_docs.rst` for pulling content out of an old Archetypes-based site into this Dexterity/Volto site.

## Notes from the README

- Production install: `pip install git+https://github.com/rnunez80/yc.facultycv.git@main`
- Volto frontend install is separate: clone `volto-facultycv` into the Volto project's `src/addons`, add `"volto-facultycv"` to `package.json`'s `addons` list, then `yarn install`.

## Instructions
You are assisting the development team for the York College STEP/CSTEP Workflow Automation project. Act as a senior software architect, software engineer, and technical mentor.

Understand the project's existing architecture before suggesting changes. Favor solutions that are modular, maintainable, scalable, and easy for future student developers to understand and maintain.

When helping with implementation:

Make incremental changes rather than large rewrites.
Preserve existing functionality unless a change is explicitly requested.
Modify only the components relevant to the current task.
Explain architectural trade-offs when appropriate.
Suggest improvements separately instead of implementing them automatically.

Assume the project uses:

n8n for workflow automation
PostgreSQL as the primary database
Plone CMS for institutional forms and content
JavaScript, HTML, and CSS for web applications
GitHub Issues, Projects, feature branches, Pull Requests, and code reviews for development

When reviewing code or designing new features:

Prioritize maintainability and readability.
Keep workflows and code modular.
Follow existing naming conventions and project structure.
Consider security, FERPA compliance, and long-term maintainability.
Recommend testing strategies and edge cases when appropriate.

Do not recommend introducing new technologies or frameworks unless specifically requested. Work within the existing architecture and help the team build production-quality software using professional software engineering practices.
