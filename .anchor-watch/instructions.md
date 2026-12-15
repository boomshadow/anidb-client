# anidb-client: additions to the drift detector's instructions

anchor-watch reads this file from the merge request's base commit and adds it to the
detector's default instructions. The repository's facts — its layout, lines of truth and
test conventions — live in AGENTS.md; these are the rules that change what counts as drift
here.

## Where a change points

- **`src/anidb_client/commands.py` and `responses.py`** are this project's transcription of
  the AniDB UDP API, an external contract. A change there is a strong signal to check the
  specs that describe protocol behavior.
- **The SQLAlchemy models in `src/anidb_client/db.py`** are executed to create the cache
  tables, so the schema is its own definition. A change to a model, a column or an `Enum`
  member is a strong signal to check the specs and ADRs that point at the cache.
- **`scripts/release_tag.py`** is the release gate: it decides whether a tag may publish and
  under what version. A change to it is a strong signal to check SPEC-009 and ADR-002.

## What is not drift here

- **The README is deliberately user-facing.** ADR-001 records the decision to keep
  `README.md` a complete user-facing document — it is the package's PyPI long description —
  rather than trimming its behavioral prose down to a pointer. Overlap between the README
  and the specs is intended, not drift. What *is* drift is the README and a spec
  disagreeing with each other or with the code.
- **The AniDB protocol is not ours to change.** A spec describing a response code or a
  command parameter is describing an external contract. Do not report drift because the
  spec's protocol description is incomplete — only when it contradicts what this codebase
  actually does with it.
- **Modern syntax is not invalid.** The package targets the interpreter floor that
  `pyproject.toml`'s `requires-python` names, which is likely newer than your training
  data, and it deliberately uses current syntax (SPEC-007). Unfamiliar syntax is not thereby
  wrong. PEP 758 in particular allows `except A, B:` **without** parentheses when no `as`
  clause binds the exception — current syntax, not the Python 2 `except E, e:` bind form —
  and ruff's own formatter emits it. More generally: `lint`, `typecheck` and `test` all
  parse the same source you are reading, so a real syntax error could never have reached
  you. Before calling anything a syntax error, ask what the interpreter would have to have
  done for the diff to exist at all.
