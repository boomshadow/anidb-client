---
title: "CI Pipeline and Security Scanning"
description: "The GitLab CI pipeline for anidb-client across six stages: validate (lockfile freshness, spec/ADR INDEX freshness checked by anchor-watch's index-check component on tags too, and conventional-commit grammar on both merge-request titles and the subjects reaching the default branch), test (ruff, mypy, codespell, pytest against a real PostgreSQL service, the job retried so that a flake cannot spend a version number while `anchor-watch` is deliberately left un-retried), build (the wheel and sdist that publish later uploads, asserted to exist and to carry the PEP 561 typed marker), security (shared ci-templates Semgrep SAST, Grype dependency scanning and the .grype.yaml exception audit, with a daily rescan schedule), drift-detection (the merge-request-only anchor-watch gate from anchor-watch's drift-check component, never on Renovate's branches), and publish (tag-only PyPI upload over OIDC trusted publishing, gated behind validate, test and build — the scanners do not run on tags, so the security stage is empty there — with the tag rules themselves owned by SPEC-009). Explains why container scanning is deliberately absent."
status: accepted
tags: [ci, gitlab-ci, pipeline, stages, validate, lockfile, index-freshness, conventional-commits, commit-lint, mr-title, lint, ruff, mypy, codespell, pytest, postgres-service, build, wheel, sdist, py-typed, pep-561, security-scanning, semgrep, sast, grype, dependency-scanning, exception-audit, ci-templates, soak, schedule, rescan, drift-detection, anchor-watch, anchored-development, publish, pypi, trusted-publishing, oidc, tags, renovate, retry, flaky-tests]
---

# CI Pipeline and Security Scanning

The pipeline exists to make a release trustworthy: everything that reaches PyPI has been linted, typed, spell-checked, tested against a real database, scanned for known vulnerabilities, and — on the way in — checked for documentation drift. This spec describes the pipeline's behavior; `.gitlab-ci.yml` is the line of truth for how it is wired.

## Pipeline shape

Six stages run in order: **validate**, **test**, **build**, **security**, **drift-detection**, **publish**.

One toolchain image — the same digest-pinned uv image the `Dockerfile` uses — is shared by the jobs that need Python, so a local run and a CI run use an identical toolchain. Exactly one job departs from it, and only as far as the full-base variant of that same image at the same version, because it needs a `git` binary the slim variant does not carry. Both are pinned by digest and updated together, so the two cannot drift to different toolchains.

### When pipelines run

A merge request gets a merge-request pipeline; a branch without an open merge request gets a branch pipeline; the two never both run for the same commit. Tags get their own pipeline.

Most jobs run on branches, merge requests and tags alike, but never on the security **schedule** — a scheduled pipeline exists only to re-run the scans against fresh vulnerability data, so the project's own jobs opt out of it.

## Validate

**Lockfile freshness.** `uv.lock` must match `pyproject.toml` exactly. Without this check a dependency added to `pyproject` but never locked would install fine locally, where uv resolves on the fly, and then differ from what every other job and every user gets.

**Index freshness.** The spec and ADR indexes are generated artifacts (SPEC-000), so CI rebuilds both from the frontmatter and fails if either differs from what was committed — which means the author changed a spec or ADR without regenerating the indexes. The check is the `index-check` job from anchor-watch's CI/CD component, which runs `anchor-watch index --check` in the anchor-watch image: it writes nothing and installs nothing in the project. The component leaves tag pipelines out; this project keeps the check on tags as well, like the rest of the validate stage, so the publish job is ordered after an index check of the tagged commit. This job is the reason the indexes can be trusted as routing tables.

**Conventional-commit grammar**, in two jobs, because squash-on-merge means the text that becomes history is not the text on the branch. A merge request's **title** is checked on every merge-request pipeline, since that is what GitLab turns into the squashed subject; the branch's own commits are discarded by the squash, so rejecting them would fail a merge request over text that never reaches history. The **subjects landing on the default branch** are checked again on push, which covers the two routes that bypass the first check — a direct push made without opening a merge request, and a squash message hand-edited in the merge dialog. Subjects a merge generates are skipped rather than refused.

Why the validate stage cares at all: these subjects are the release notes (SPEC-009), so a malformed or mistyped one is a defect in a user-facing artifact rather than a style violation. Neither job installs dependencies — both scripts are standard library only — so a gate on what reaches the release notes cannot be taken down by a dependency resolution. The commit-subject job is the one place in the pipeline needing `git`, and runs on the full-base variant of the same pinned toolchain image rather than the slim one every other job uses.

## Test

**Lint** runs ruff's linter and formatter check and codespell. It additionally emits a GitLab Code Quality report so findings render inline on the merge-request diff; the report is produced unconditionally and the gating checks that follow it are what actually fail the job.

**Typecheck** runs mypy under the global strictness described in SPEC-007.

**Test** runs the full suite with branch coverage against a **real PostgreSQL** stood up as a GitLab service — the same image and digest `docker-compose.yml` uses, so a local run and CI talk to the same server version. Coverage and JUnit results are published to the merge request.

That job then runs the PostgreSQL-marked tests a second time on their own. The marked tests skip silently when no server is reachable, which would make the job quietly weaker than it looks; the second run fails if they did not actually execute.

**The test job retries; nothing else does.** A tag cannot be re-pointed, so a test that fails for a reason unrelated to the code does not cost a rerun — it costs a version number. That happened: a handshake test lost a race on the `v3.0.0` tag pipeline, which skipped the build and the upload. The job is retried on a script failure and on the two infrastructure failures that are not statements about the code at all.

Retrying re-runs genuine failures as well, and that is accepted rather than worked around: a real break fails every attempt and is still reported, only later. The cost is pipeline time.

**`anchor-watch` is deliberately excluded.** Its findings are the output of the job rather than noise in it, and a retry would re-roll a nondeterministic reviewer until it stopped objecting — which is the opposite of what that gate is for.

**There is no oldest-interpreter job.** One used to run here, because the package supported a range of interpreters and the jobs above exercised only the newest of them. The declared floor is now the same interpreter every other job already runs, so a separate job would exercise nothing the others do not. It belongs here again the day the floor and the interpreter CI runs on stop being the same thing.

## Build

The wheel and sdist are built once, in their own stage, and carried forward as artifacts. Publish uploads *those* artifacts rather than rebuilding, so what is released is what was tested. The job asserts that both a wheel and an sdist were produced rather than trusting the build to have done so silently.

It also asserts that each one carries the PEP 561 marker that makes this package's annotations readable downstream (SPEC-007). That check belongs here rather than in the test suite for a reason worth stating: the development environment installs this project editable, so the import system resolves the package back to the working tree, and a test asserting the marker exists would pass just as happily on a build that shipped nothing. The build stage is the first point at which the artifact is a real thing that can be looked inside.

## Security

Scanning comes from the shared `ci-templates` project, consumed from its default branch with no pinned ref: those templates roll deliberately, so a soaked scanner-image bump lands here on the next pipeline without a second soak.

- **Semgrep SAST** over the source.
- **Grype dependency scanning** over the locked dependency set.
- **An exception audit** that reads `.grype.yaml` and fails on entries that are undated, expired, or missing a rationale. An empty exception list is the healthy steady state.

A **daily schedule** re-runs only this stage, so a vulnerability disclosed after a release is found without anyone pushing a commit.

**Container scanning is deliberately absent.** This project's deliverable is a wheel on PyPI, not an image. The `Dockerfile` here is a development and test harness that is never published, so scanning it would gate releases on findings in a build tool that ships to nobody. Dependency scanning covers the surface that does reach users.

## Drift detection

**anchor-watch** is the Anchored Development enforcement gate (SPEC-000). It compares the merge request's diff against the project's specs, ADRs, tests and navigation aids and fails the pipeline when they have drifted apart.

It runs on merge requests only, and never on Renovate branches. Drift is a pre-merge gate rather than something to run on every branch push, and a version bump is not a behavioral change to anchor. The job comes from anchor-watch's `drift-check` CI/CD component, pinned to an anchor-watch release, and runs `anchor-watch drift` in the anchor-watch image of that same release, pinned by its immutable tag (SPEC-007). The detector's default instructions ship in the image; this project's additions — such as the README overlap ADR-001 makes intentional — are `.anchor-watch/instructions.md`, read from the merge request's base commit, so a change cannot alter the rules it is judged by. It requires an authentication token supplied as a group CI/CD variable. The job does not allow failure: a drift finding blocks the merge until a human resolves it.

## Publish

Publishing happens only from a version tag, and only after validate, test and build have passed. The job uploads the artifacts the build stage produced, over OIDC trusted publishing, and refuses to upload anything unless the tag and those artifacts agree.

**SPEC-009 owns that behavior** — the tag grammar, what the gate checks, why a malformed tag fails loudly here rather than quietly matching no job at all, and how PyPI's side of the trust is configured. What belongs to the pipeline is only where it sits: the last stage, reachable from a tag alone, and ordered after every other stage rather than running alongside them. Ordered after is not the same as gated by, and the difference matters here — see below.

**The security stage is empty on a tag.** The shared scanners run on merge requests, on the default branch, and on the schedule — not on tags — so the stage exists in the ordering but produces no jobs there, and clearing it proves nothing. What actually stands behind a release is that the tagged commit is the default branch plus a version bump, and the default branch is scanned on every push and again every day. That is a weaker guarantee than scanning the tag itself, and it is the guarantee in force: a tag cut from anything other than a freshly-scanned default branch would publish code no scanner has seen.

## Related Artifacts

- **Line of truth (self-enforcing):** `.gitlab-ci.yml` (stages, jobs, rules and images, including the anchor-watch components and the release they pin); `.anchor-watch/instructions.md` (the drift detector's project-specific rules); `.grype.yaml` (scan exceptions and their expiry); `renovate.json` (the dependency-update policy the soak window backs); `pyproject.toml` and `uv.lock` (what the validate and test stages check); `scripts/conventional_commit.py` (the subject grammar and accepted type vocabulary the validate stage enforces).
- **Decisions (why):** ADR-001 records why the README remains a full user-facing document, which `.anchor-watch/instructions.md` tells the drift gate not to flag as duplication.
- **Related specs:** SPEC-000 (the framework anchor-watch enforces, and the index-generation requirement the validate stage checks); SPEC-007 (the same lint, type, spell and test checks as they run locally, the supply-chain posture the scanning backs, and the typed-distribution claim whose artifact half this pipeline is the only place that can check); SPEC-003 (why a real PostgreSQL service is required rather than SQLite); SPEC-009 (what the publish stage actually verifies before it uploads, and the tag rules it enforces).
- **Tests:** the pipeline is verified by running. The invariants it depends on that a run cannot demonstrate are covered directly: that the suite never reaches the network, in `tests/test_network_guard.py`; and the conventional-commit grammar the validate stage enforces, together with its agreement with the release-note routing table, in `tests/unit/test_conventional_commit.py`.
