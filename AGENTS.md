# anidb-client — Object-Oriented UDP Client Library for AniDB

`anidb-client` wraps the AniDB UDP API in ordinary Python objects — `Anime`, `Episode`,
`File`, `Group` — and keeps an aggressive local SQL cache in front of it, because the UDP
API is strictly rate-limited and bans clients that talk to it too often. The typical use is
mylist management: identifying local files by ed2k hash and adding, editing or removing them
from an AniDB mylist. The deliverable is a wheel on PyPI; there is no service and nothing is
deployed.

This file is a **navigation aid**. It routes you to the authoritative artifacts; it does not
duplicate them. When you need to know *what the system does*, read the relevant spec.

## Documentation — Anchored Development

This project follows [Anchored Development](docs/specs/SPEC-000-anchored-development.md):
four interconnected artifact types — code, tests, specs, ADRs — kept anchored to reality.
Read SPEC-000 before writing specs or ADRs; the writing rules live there, and this
project's own conventions in [Writing specs and ADRs](#writing-specs-and-adrs) below.

- **Specs** (`docs/specs/`, index [`INDEX.md`](docs/specs/INDEX.md)) — behavioral
  expectations by domain. They describe behavior and point at the code.
- **ADRs** (`docs/decisions/`, index [`INDEX.md`](docs/decisions/INDEX.md)) —
  architectural reasoning and rejected alternatives.
- **Lines of truth** — two, and they are different kinds of thing. The **AniDB UDP API** is
  an *external* contract: commands, response codes and field names are AniDB's, transcribed
  here in `src/anidb_client/commands.py` and `responses.py`. The **cache schema** in
  `src/anidb_client/db.py` is *self-enforcing*: it is executed to create the tables, so the
  models are their own definition. When prose disagrees with either, prose is wrong.
- **Drift detection** — anchor-watch's `drift-check` CI/CD component, on every merge
  request except Renovate's (SPEC-008). It runs the anchor-watch image's detector with
  anchor-watch's default instructions plus this project's additions in
  [`.anchor-watch/instructions.md`](.anchor-watch/instructions.md), read from the merge
  request's base commit. On every change, evaluate all four artifact types and check for
  drift.

> **Running the drift detector locally:** commit first, then run `anchor-watch-local drift`
> (anchor-watch's local plug, `bin/anchor-watch-local` in
> [anchor-watch](https://github.com/boomshadow/anchor-watch)). It runs CI's own check in the
> anchor-watch image, with your own `claude` as the engine, from where the branch left
> `main` to `HEAD`. It needs Docker and Claude Code on the host, and takes no prompt: read
> what it reports.

- **Skills** — the `spec`, `adr` and `drift-check` skills come from anchor-watch's Claude
  Code plugin, `anchored-development`, which `.claude/settings.json` enables at an
  anchor-watch release. Trust the folder, then install it once with
  `claude plugin install anchored-development@anchor-watch --scope project`. The skills read
  this file for the project's conventions below.

Read the index, not every file — load the full spec/ADR only when a change touches its
domain. Edit artifacts **in place** (living documents); never add "superseded" sections.

**The README is deliberately not trimmed.** ADR-001 records why `README.md` keeps its full
user-facing reference content instead of being reduced to a navigation aid: it is the
package's PyPI long description. Overlap between it and the specs is intended. The specs
hold authority — when the two disagree, fix the README.

### Writing specs and ADRs

SPEC-000 holds the writing and lifecycle rules. This project adds:

- **Specs describe observable behavior** — what a caller of the library perceives — not how
  the Python achieves it. If a developer could reasonably change a detail during normal
  development without a spec amendment, it is too specific for the spec.
  - Too prescriptive: "`update_if_old()` computes `weeks_old = age // timedelta(weeks=1)`,
    loops multiplying `refresh_probability` by 1.5, then calls `random.randint(1, 100)`."
  - Observable: "Cached data is never refreshed more than once a day. Past that, the chance
    of a refresh starts at nothing in the first week and grows with age, so a large cache
    warms up gradually instead of expiring all at once."
- **The AniDB UDP API is an external contract.** Its command grammar, response codes and
  field names are AniDB's. Specs may name that vocabulary — response code `330`, the
  `MYLISTADD` command, the `ed2k` identifier — because it ties the spec to the contract the
  code must satisfy, but they never restate the protocol as though this project defined it.
- **The cache schema in `src/anidb_client/db.py` is self-enforcing.** Specs point at it
  rather than re-listing columns, and cover what it cannot express: freshness policy, when
  a fetch is triggered, what happens on a failed lookup.
- **Write an ADR only for a real decision.** The bar is SPEC-000's question: would a capable
  engineer new to this codebase likely propose a different approach, and would that be a
  problem? An ADR that restates what the code obviously does is overhead, not rigor. An ADR
  that describes domain behavior (state machines, protocols, lifecycles) is really a spec:
  put the behavior in the spec and keep the ADR to the why.
- **ADR Decision sections name the specific choice** — the tool, the pattern, the trade-off,
  and the rejected alternatives with why. Consequences describe what changes for the team and
  the system's behavior, as structural outcomes, never claims about other files' current
  state.
- **One coherent current decision, no history.** There is no "Deviations" section: when the
  implementation diverges, edit Decision and Consequences in place. When a decision reverses,
  fold the abandoned approach into the rejected alternatives with the evidence that settled
  it, rather than describing it as something the system used to do.
- **Regenerate the indexes** after any spec or ADR change with `task index`; `task
  index:check` is the check CI runs. A `draft` status the generator reports is never
  pre-existing to ignore: resolve it to `accepted` once the document matches the code.

### Domain map — read the spec before changing the code

| Domain | Spec |
|--------|------|
| Object layer & attribute resolution — `Anime`/`Episode`/`File`/`Group` construction from a title, id or path; lazy resolution through in-memory value → cache → network, with falsy cached values counting as answers; unknown attributes answering `None` rather than raising, while a name a class declares itself is answered by that declaration alone and never stood in for by the cached row; while a fetch that cannot be answered at all raises the reason — banned, timed out, refused — on a bounded wait rather than blocking; illegal objects for ids AniDB does not recognise (and the rule that becoming illegal must never block the waiter); `update()` as the forced refresh; how one anime's relations resolve; equality/containment semantics; cover-image download | [SPEC-001](docs/specs/SPEC-001-object-layer-and-attribute-resolution.md) |
| The relation graph — AniDB as the authority on what belongs to a show and the library's refusal to decide it, so relation types are returned as data and never applied as policy; `relations` as `(relation_type, Anime)` pairs over AniDB's own vocabulary, with `character` an anime-to-anime link and never a character record; the transitive walk over a cyclic graph, the type reported being the edge an anime was first reached by rather than the route; the mechanical bounds — a traversal budget on by default and an optional depth — against the caller's own optional policy of relation types, mylist membership and `exclude` walls; a truncated answer that names the bound that ended it, including a depth reached and an id AniDB does not recognise, because an incomplete answer shaped like a complete one is the failure this exists to prevent; the ambiguity of `other`, which carries both a franchise ancestor and the show's own entries, and the measured graph the budget exists to survive | [SPEC-010](docs/specs/SPEC-010-the-relation-graph.md) |
| UDP session & rate limiting — session establishment with the registered client identity and optional AES-encrypted sessions (a configured key makes encryption mandatory); a handshake whose success is recognised by a whitelist and which always settles, with refused credentials latched and never re-sent while a ban is retried after a back-off, and the reported NAT address treated as advisory rather than as something that can fail the login; sender/listener thread pair, the order they start in, and the state they share through locked accessors (pending commands, session key, cipher, pacing counters), with the pacing lock never held across a back-off sleep; a sender that waits to be woken rather than polling; a callback thread per reply and why it is not a pool; monotonic timing for every interval measured; tag-based correlation over an unordered datagram protocol, with every reply classified from the code table *before* its tag is consulted so a refusal closes the gate untagged, correctly tagged or wrongly tagged, and still settles the command it answered; silence — AniDB's own way of enforcing a ban — as a first-class ban signal that outranks the retry budget; a refusal that carries its cause, which kind of back-off it is and its unrounded remaining time as data rather than only as a message; a read-only health surface, including which kind of back-off stands and the address AniDB reported back, so an embedder can tell a quiet client from a gated one -- and a banned one from a busy upstream -- without sending anything, handed out by a public accessor so that surface is reachable without a private attribute -- for reading, not as a way to send, with a hand-built command explicitly not a supported entry point; a source address that is one stable identity, the outgoing port pinned and never shared so a duplicate bind fails loudly instead of splitting one client's replies; outbound pacing (short burst then steady rate, application time counted toward the interval, burst allowance refreshed after idle) in a limiter the embedder may supply, which buys lifetime rather than latitude; two exponential jittered back-off schedules sharing a ceiling and chosen by the response code's disposition -- half an hour for a banned client, half a minute for an upstream that is merely busy, with a change of kind restarting the doubling -- cleared by a successful auth, held as a window during which nothing is sent rather than as a sleep -- so the listener keeps reading and a caller is told rather than held; session-loss detection and re-auth with the discovering command re-queued at the front; command timeout with an attempt budget that is spent rather than renewed (auth and encrypt back off instead); every request carrying an outcome — the reply, or the reason there will not be one — settled after its callback has run, and a transport that fails every caller it was working for rather than stopping silently; NAT keepalive and idle session refresh; a stop that ends both threads and gives the pinned port back before it returns, because a thread blocked in a receive call holds the port after the socket is closed, so the loop is woken by a datagram addressed to itself and never to AniDB; a teardown that sends nothing when there is no session to end and fails what was still in flight; the two containment rules — a library never terminates its host process, and a waiter is always released | [SPEC-002](docs/specs/SPEC-002-udp-session-and-rate-limiting.md) |
| Caching & the local data model — the SQL cache (SQLite/PostgreSQL/MySQL) and the on-disk XML caches; the freshness policy (hard one-day floor, freshness roll at most once per 20 hours so a daily cron still gets a decision, age-weighted probability starting at nothing in week one, anime-specific bonus decaying from AniDB's own last-change proximity); 36-hour XML refresh with a size sanity check and fall-back-to-stale on a failed fetch, a download that arrives and fails that check falling back the same way because from the caller's side the two are one situation, at a level that states the outcome — a warning naming how stale the answer has become when there is a copy to carry on with, an error only when there is not; what the schema guarantees (dual timestamps, relations as reconciled rows, database-level enum vocabularies defined once and selected from by the wire layer rather than restated, wide-integer SQLite variant, generic file rows, nullability stated on every column rather than inferred from its annotation); the block-scoped lifetime of a cache session, so a failure or an early return still returns the connection; the engine handed back alongside the session factory, because the engine is what owns the pool and `close()` is what disposes it; how the engine is opened for a threaded process (WAL attempted with the obtained mode read back and logged, an explicitly chosen busy timeout, foreign keys enforced on every SQLite connection, a bounded connection pool whose size `init()` exposes, and pragmas that fire for SQLite alone); best-effort cache writes; file cache identity re-validated by size then size+ed2k; **no migration story — recreate the database after upgrading**, which is also what makes enforcing foreign keys safe, and the per-backend DDL snapshot that makes an unintended schema change a build failure rather than a cache rebuild for every user | [SPEC-003](docs/specs/SPEC-003-caching-and-the-local-data-model.md) |
| File identification & mylist — size+ed2k as the identity AniDB recognises, hash reuse gated on size and mtime, ed2k degenerate cases; generic entries when AniDB has never seen the file; two-part inference (anime from parent directory at the normal threshold then from a stripped filename at a deliberately lower one; episode from an ordered regex ladder whose fallbacks are gated behind the single-episode test); AniDB's special/opening/ending/trailer numbering with the halfway-through-credits ending guess; multi-episode ranges (filename parsing supports them, the file API does not) and part files; mylist add/edit via one entry point, the one-entry-per-episode rule, per-episode adds for generic files, local-first edits vs. add-then-read, a write the transport cannot deliver raising rather than reporting a change that never happened; removal clearing cached state regardless of reply; the file-less add from an anime id and an episode number as its own entry point, because the rule above reaches its state by removing -- an add that sends no edit and so cannot overwrite, one request with no probe and no read after it, three outcomes rather than an exception on AniDB's no, an episode number that must name exactly one episode because the command reads zero as all of them, and no cached row because AniDB returns no identifier to write one against; promotion of a generic entry once AniDB learns the real file | [SPEC-004](docs/specs/SPEC-004-file-identification-and-mylist.md) |
| Title matching & external mapping — fuzzy scoring against AniDB's anime-titles export with the threshold as a parameter (lowered for filename-derived guesses) and only the top result becoming an `Anime`; unresolvable title ambiguity; ISO-639 language normalisation; Anime-Lists mapping to TVDB (tv only) / TMDB (tv and movie) / IMDB (movie only) with list-valued movie ids selected per episode; episode mapping's three mechanisms in priority order (per-episode map, start/end range with offset, anime-level default season+offset), season-zero banding for specials, episodes mapped to zero meaning no mapping, part-number and list-valued results, and the movie-parts ragged edge; fanart.tv's two preconditions, empty-list-not-raise, and partial-result handling | [SPEC-005](docs/specs/SPEC-005-title-matching-and-external-mapping.md) |
| Configuration & credentials — `init()` as the single entry point and the database URL as its only required argument, with `connect()` beside it as the optional third lifecycle call that opens the lazily-established session at startup instead of on the first request -- idempotent, bounded by the caller's own patience rather than only the protocol's (a different quantity from the per-command timeout that drives the sweep and the retry budget, and never to be conflated with it, with an abandoned wait leaving the handshake to settle for the next caller to join), no extra traffic in the ordinary case, and deliberately not a pollable health check, because here a `ping()` is metered by something that bans; with an in-memory SQLite URL refused outside `db_only` and the cache pool's size exposed as an argument; three credential arrangements (direct, netrc, or `db_only` which must not demand them); exact netrc machine-name sets for AniDB credentials, database credentials (hostname only — no port, no IPv6 brackets, case-insensitive) and the fanart key; database password injection only when the URL has none, only when the credential belongs to the URL's user, rebuilt structurally with percent-encoding rather than string surgery; registered client identity deliberately unrelated to the distribution version; encryption key; a pinned outgoing UDP source port rather than a fresh one per call, because AniDB meters the address a datagram arrives from; a replaceable rate limiter so the pacing and ban state can outlive the process, seeded with durations rather than instants because a monotonic deadline does not survive the process that produced it, and refusing incoherent state rather than repairing it; logging setup with AUTH contents never logged; the per-socket-operation HTTP timeout; a second `init()` refused rather than ignored or rebuilt; an all-or-nothing construction that acquires the cache before the transport so a failure leaves nothing bound; `close()` as the shutdown that gives back the transport, the connection pool, the fanart key and the pinned source port, and that leaves the library able to start again | [SPEC-006](docs/specs/SPEC-006-configuration-and-credentials.md) |
| Coding style & conventions — Docker-native development with no host Python toolchain and the Taskfile as the developer-command entry point; a current-rather-than-conservative interpreter floor, restated to ruff and mypy and carried in the pinned image tag rather than derived; ruff for format+lint; **mypy under global `strict`** across every module, with the two exemptions it does keep named and reasoned in `pyproject.toml`, and repository tooling inside that scope rather than beside it; a coverage floor that tracks work rather than scope; codespell and its "real words that look like typos" ignore list; pin-and-verify supply chain (exact pins, hashed `uv.lock`, the 14-day soak declared to the *resolver* not just to Renovate, digest-pinned base image by index); the no-network test discipline enforced by the suite itself rather than the runner; injected clocks; PostgreSQL-marked tests re-run as an explicit gate so a silent skip cannot pass; the ratcheting coverage floor | [SPEC-007](docs/specs/SPEC-007-coding-style-and-conventions.md) |
| CI pipeline & security scanning — six stages (validate/test/build/security/drift-detection/publish); lockfile and spec/ADR INDEX freshness gates, the index check from anchor-watch's `index-check` component and kept on tags; lint/typecheck/test against a real PostgreSQL service; wheel+sdist built once and carried to publish; shared `ci-templates` Semgrep/Grype/exception-audit consumed from their default branch with a daily rescan schedule; **no container scanning** (the deliverable is a wheel, the image is a harness); MR-only, no-Renovate `anchor-watch` drift gate from anchor-watch's `drift-check` component that does not allow failure; conventional-commit grammar checked on MR titles and on the subjects reaching `main`; tag-only PyPI publish over OIDC trusted publishing, gated behind validate, test and build, with the security stage empty on a tag because the scanners run on merge requests, the default branch and the schedule instead | [SPEC-008](docs/specs/SPEC-008-ci-pipeline-and-security-scanning.md) |
| Release & publication — maturity stated to the index in the package metadata rather than derived from the version; the version declared once in the package in SemVer and normalised to PEP 440 only in the built artifact; the release tag grammar, admitting `alpha`/`beta`/`rc` pre-releases alone and refusing build metadata, with a refusal that names the spelling that would have worked; the permanence of tags and published versions and the fix-forward rule that follows from it; a gate applied on both sides of the tag that checks legality and that the artifacts carry the version implied, and that fails loudly on a malformed tag rather than matching no job at all; upload over OIDC trusted publishing with no stored credential and the four claims PyPI actually verifies; release notes carried on the release pages rather than in a changelog file, half generated from the commits and half written, with merge commits as the only thing filtered out, and scoped back to the last final release rather than the last tag so pre-release notes are cumulative and a final announces the whole body of work; the conventional-commit grammar checked on both sides of the squash and the accepted type vocabulary held against the routing table in both directions, so a type nothing routes cannot fall silently into the catch-all; a release cut locally behind preflight conditions that read the default branch's newest *push* pipeline rather than a security schedule that runs no tests, with the version bump verified before it is pushed and the build cache keyed on the version file so the bump is not silently cached away; what a pre-release means to a consumer | [SPEC-009](docs/specs/SPEC-009-release-and-publication.md) |

## Working Agreement

### Docker-Native Development

Everything runs inside Docker. The host needs Docker and [Task](https://taskfile.dev) and
nothing else — no Python, no uv, no ruff, no pytest — except that running the drift check
locally with `anchor-watch-local`, directly or through the plugin's skills, also needs
Claude Code, its engine (SPEC-007). Because
this project is a library with no long-running service, its containers are one-shot,
started by the Taskfile.

```bash
# YES — through the Taskfile, which runs in the container
task test
task check

# NO — never on the host
pytest
uv run mypy
```

Simple filesystem operations (ls, cat, mkdir), docker compose / Task itself, and
`anchor-watch-local` (which runs the anchor-watch image) are the only things that run
directly on the host.

### Taskfile

`Taskfile.yml` is the line of truth for developer commands — run `task --list` to discover
them. `task check` runs what CI runs. Eat your own dog food: use the Taskfile yourself, and
when you add a common operation, add a task for it.

### Never Contact AniDB from a Test

The suite fakes the API on loopback and an autouse guard fails any test that addresses a
non-loopback host. Keep it that way — a test that reaches the real API risks an IP ban for
whoever runs it next. This is enforced by the tests themselves, so it holds on your machine
too, not just in CI.

### EditorConfig and GitIgnore

Honor `.editorconfig` and `.gitignore` at all times. Read them before writing code. If you
introduce a new file type not covered by `.editorconfig`, add a section for it. If you
introduce files or directories that should not be committed, add them to `.gitignore`.

### Dependencies

Exact pins, hash-locked in `uv.lock`, 14-day soak. Never loosen a pin or bypass the lock.
See SPEC-007 before touching `pyproject.toml`'s dependency sections.

### Releases — Never Move or Delete a Tag

A release tag is permanent. When a tagged build fails, or a published release turns out to
be wrong, **fix forward to the next version**. Never re-point, force-push or delete a tag.

Three mechanisms make this a fact rather than a preference:

- PyPI never allows a version to be re-uploaded, even after it is deleted. Publishing
  spends the number permanently.
- `v*` tags are protected, so GitLab refuses to update one at all and permits deletion
  only through its own interface — a local `git push --delete` is rejected outright.
- `main` is mirrored to a public GitHub repository, so a tag that has been seen elsewhere
  cannot be unseen.

Skipped version numbers are ordinary and mean nothing. Cutting `v0.0.3` after a broken
`v0.0.2` is the correct repair, not an embarrassment to avoid.

Tags are **SemVer** — `v0.0.1`, `v0.0.1-rc.1` — never the PEP 440 spelling (`v0.0.1rc1`),
and the tag is always `v` plus `__version__` exactly. Check a tag before creating it:

```bash
task publish:check-tag -- v0.0.1-rc.1
```

**Cutting a release is `/publish`.** It handles the version, the notes, the tag, the wait
for CI, and both release pages. Do not perform those steps by hand — the order matters and
the last one cannot be undone. See SPEC-009 for the full rules, ADR-002 for why the tag and
the artifact spell the version differently, and ADR-004 for why the release runs here rather
than in CI.

### Branching

Trunk-based: `main` is the only long-lived branch, and feature branches merge back through
GitLab merge requests, squashed.

### The MR Title Is a Line of the Release Notes

This project keeps no `CHANGELOG.md` — the GitHub and GitLab release pages are the
changelog (ADR-003), and their contents are generated from the commit subjects on
`main`. Squash-on-merge makes a merge request's **title** its squashed subject, so an MR
title is user-facing copy that ships.

Two consequences, both easy to get wrong:

- **The Conventional Commits type is a routing decision, not decoration.** It picks the
  heading the change appears under: `feat` → Added, `fix` → Fixed,
  `perf`/`refactor`/`revert` → Changed, `docs` → Documentation,
  `test`/`ci`/`build`/`chore`/`style` → Internal. Anything unparsable lands in Other. A
  `feat:` on an MR whose headline change is a bug fix files that fix under "Added".
- **One MR is one line.** If an MR needs two headline sentences to describe it, it is two
  MRs — squash-merge collapses it to a single line of history forever, so bundling two
  notable changes permanently hides one of them.

`cliff.toml` is the line of truth for that mapping, and CI enforces the grammar on both
sides of the squash — the MR title on every merge request, and the subjects landing on
`main` on every push. Check a title before opening the MR with
`task check:title -- "feat: add a thing"`, and preview what a release would say with
`task publish:notes -- v0.0.1`.

What no gate can check is whether a well-formed title is *accurate*. That part is on you.

## Project Structure

```
src/anidb_client/
  __init__.py       init(), the public surface, HTTP helpers   → SPEC-006/SPEC-001
  animeobjs.py      Anime/Episode/File/Group + lazy resolution → SPEC-001/SPEC-004/SPEC-010
  link.py           UDP transport, session, listener threads   → SPEC-002
  ratelimit.py      Outbound pacing and ban back-off           → SPEC-002
  commands.py       AniDB command set + parameter validation   → SPEC-002
  responses.py      AniDB response-code table and parsing      → SPEC-002
  db.py             Cache schema (self-enforcing)              → SPEC-003
  anames.py         anime-titles / anime-list XML + matching   → SPEC-005
  mapper.py         Field converters and request bitmasks      → SPEC-005/SPEC-002/SPEC-003
  fileinfo.py       ed2k hashing, file stats, filename regexes → SPEC-004
  errors.py         Exception hierarchy, ban cause, back-off kind → SPEC-002
scripts/            Repository tooling, not packaged
  release_tag.py    The release-tag gate                      → SPEC-009
  conventional_commit.py  The commit/MR-title gate            → SPEC-008/SPEC-009
tests/unit/         The bulk of the suite
tests/integration/  Needs a real PostgreSQL or the fake server
tests/fake_anidb.py Loopback stand-in for the AniDB UDP API    → SPEC-007
tests/schema_snapshot.py    Renders the schema as DDL          → SPEC-003
tests/schema_snapshots/     The stored DDL, per backend        → SPEC-003
.anchor-watch/      The drift detector's project-specific additions → SPEC-008
docs/specs/         Behavioral specs + auto-generated INDEX
docs/decisions/     ADRs + auto-generated INDEX
cliff.toml          Shape of a generated release note          → SPEC-009
.claude/skills/publish/  The /publish release procedure        → SPEC-009/ADR-004
.claude/settings.json    Enables anchor-watch's Claude Code plugin → SPEC-007
```
