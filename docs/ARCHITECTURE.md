# WW3 Observation Framework

## Purpose

Local, collection-first geopolitical source framework. Its normal path captures
immutable Observations and computes deterministic, inference-free source
projections. A constrained local Claude transformation remains an explicit,
optional derived layer.

It does not establish truth, corroborate a source, infer risk in the projection
layer, infer power or intent from mentions, or provide a universal
prompt-injection sandbox.

Production collection runs on GitHub Actions: `ww3-ingest.yml` collects into a
SQLite ledger carried between runs in the Actions cache, and `ww3-export.yml`
encrypts copies of it to the archive on the lab Mac, which collects, verifies
and keeps them (`ops/ARCHIVE.md`). The repository is public. The Fly runtime
that hosted the watcher and dashboard was retired on 2026-09-01, and clean-up
of its app and volume is pending; it never hosted model analysis or RhetorLint,
and nothing hosts them now.

## Runtime layers

Core:

- Python 3.14
- Peewee + SQLite
- Click, Requests, feedparser, python-dotenv
- bounded RSS, USGS, and GDACS adapters plus a local/agent JSON capture command
- versioned source/publisher and actor-identity registries
- deterministic casefiles with bounded actor visibility and claimed source-host
  consistency, plus strict evidence-linked assessment validation

Optional:

- Rich terminal observation feed (`requirements-tui.txt`)
- Streamlit + Plotly + Pandas dashboard (`requirements-dashboard.txt`)
- local Claude Code CLI for explicit JSON transformation; no Anthropic Python
  SDK/API-key path
- local RhetorLint 0.1 or 0.2 reference checkout plus Node, used only by the explicit
  rhetoric command or `casefile --rhetorlint`; both are trusted local code
  running with the current user's privileges

Model execution requires an explicit analysis action and an explicit false
`WW3_DISABLE_LLM` value (`0`, `false`, `no`, or `off`). Collection never checks
or calls the model boundary.

## Contracts

1. `core/collection.py` is the no-analysis batch boundary.
2. `core/observations.py` normalizes and appends source records.
3. Observation content/provenance is immutable and deduplicated by a
   deterministic source-record/content-revision SHA-256 key. Distinct content
   revisions are linked with `supersedes`. Triggers refuse UPDATE, DELETE and
   any insert that collides with a stored row on id or dedupe key, so REPLACE,
   IGNORE and DO NOTHING fail loudly too.
4. `core/projections.py` reads only stored Observations and returns a versioned,
   bounded JSON-safe view. It must not infer significance, category, credibility,
   confirmation, actors, escalation, impact, scenarios, or probability.
5. `registry/sources.json` records source role, delivery, publisher/control
   lineage, authority scope, and caveats. `registry/actors.json` records identity
   and aliases. Roles such as `institutional-publication` and `automated-alert`
   describe records, not their truth or credibility. Neither registry may
   contain analytical scores or motivations.
6. A first-party publication or enactment can establish what was published or
   enacted in the cited scope; it does not establish the truth of all embedded
   claims. Publisher diversity is not independent corroboration. Actor mention
   volume is visibility, not power.
7. Source identity means only a claimed source ID whose canonical URL has an
   HTTPS host consistent with the registry. It is not authentication or proof
   of collection. Missing, insecure, spoofed/mismatched, unregistered, and
   unverifiable hosts do not enter publisher/control-group/content-role counts.
8. `source_confidence` is a legacy collector capture/parse hint. New adapters
   set it to `not-assessed`; it is not truth, factual confidence, or source
   credibility.
9. `interpretation/casefile.py` packages exact visible passages, source-host
   consistency, and bounded actor-alias spans. Actor visibility may be
   incomplete, so preserve per-observation scan metadata and aggregate status.
   It does not infer intent or adjudicate truth. An alias is matched under the
   guard its own script can carry (`ww3.actor-mentions/v3`): word boundaries
   where words are delimited, a leading boundary only where particles attach
   without a space, and none where a script writes without spaces at all. Each
   mention records which guard applied and whether a word character sits either
   side, because an unguarded substring is a visible occurrence of the alias
   and not a claim that the actor is the passage's subject. The alias is
   expanded to its canonically equivalent spellings and matched against the
   text as stored; the text is never normalised to meet the alias, because a
   span that indexes a normalised copy does not index the record it quotes.
   Each mention names the spelling that matched.
10. RhetorLint marks visible language only. It cannot establish truth,
   deception, credibility, intent, or actor attribution, and its `strip` output
   remains omitted to preserve evidential qualifiers. Configured
   `RHETORLINT_ROOT`/`RHETORLINT_NODE` code executes with user privileges; the
   boundary is not a filesystem, process, or network sandbox. A rule whose tell
   is a house typography rather than a persuasion pattern may be withheld by
   `RHETORLINT_EXCLUDED_RULES` (default `shouting.caps`); every withheld rule is
   named in the output, because a withheld rule finding nothing and a rule that
   never ran are different claims. Withheld marks leave the tell counts, so the
   contract version states which arithmetic produced them.
11. `ww3.assessment/v1` binds claims to exact passage spans and registered
   subject actors. A power basis is a non-scored, time-scoped description with
   required relational/geographic/operational scope and reasoned evidence
   links, including a supporting verbatim capacity claim that visibly names its
   actor, plus limitations and falsifiers. Every related actor requires joint
   supporting verbatim capacity evidence that names and subject-links both;
   bilateral leverage has exactly one counterparty. Intent hypotheses require
   unique IDs,
   rationale/time scope, reasoned supporting/contradicting links, alternatives,
   and falsifiers. Support must include a reported-action, public-position, or
   denial claim about the actor. Power/intent support must be verbatim and
   visibly name the actor; capability or paraphrase alone is invalid. Publisher
   attribution requires the registered publisher and HTTPS host consistency.
   No intent confidence/probability is allowed.
12. Mutable model state belongs in AnalysisRun, entered only through
   `core/pipeline.py:analyze_observation` or its explicit compatibility wrappers.
   Horizon forecasts are such a wrapper: they record their own AnalysisRun under
   the `horizon-forecast-v1` contract, so the model, prompt hash, and code
   version behind a stored probability are recoverable. A forecast run carries
   no observation lineage and must never be counted as evidence provenance for
   the Event it hangs from. A Prediction states its authorship; rows that
   predate the field read `unrecorded`, which is not a claim that a person
   wrote them.
13. Model output must pass `analysis/schema.py`; derived Event/branch writes stay
   in one fenced transaction. One observation cannot confirm itself.
14. SQLite is canonical. Event JSONL is a model-layer compatibility view.
15. `interpretation/mention_counts.py` counts registered-actor mentions over one
   ledger file (`ww3.actor-mention-counts/v1`). It opens the file read-only and
   immutable, never through `init_db`, and its output holds ids, counts, days,
   hashes and versions, never publisher text. It reuses the casefile's passage
   builder and mention scanner, so for the records it counts a number is the
   casefile's number. Mention count does not measure power, responsibility,
   agreement, importance, or intent.

## Data flow

```text
adapter / JSON → collect_leaf → Observation → project_observation → CLI/JSON/UI
                                  ├→ explicit casefile
                                  │    ├→ registry context + passage spans
                                  │    ├→ optional local RhetorLint marks
                                  │    └→ explicit assessment validation
                                  └→ explicit analyze_observation
                                       → AnalysisRun → Event + branches → JSONL
```

No projection table is needed: projection output is deterministic for its
`PROJECTION_VERSION`. Change that version whenever the projection contract
changes materially.

## Important files

- `ww3.py` — CLI entry point
- `core/collection.py` — collection-only outcomes and batch counts
- `core/observations.py` — normalization, hashing, immutable capture, revisions
- `core/projections.py` — pure versioned source view
- `core/registry.py` — strict claimed-source and actor identity-registry loader
- `core/pipeline.py` — explicit model analysis leases and atomic persistence
- `core/db/__init__.py` — schema, additive migration (tables, then added
  columns, then indexes: SQLite indexes a column that does not exist yet as its
  quoted name), integrity/permission gates
- `analysis/claude_cli.py` — fail-closed local Claude boundary
- `analysis/schema.py` — strict model-output validation
- `ingestion/` — bounded RSS/Brave, USGS, and GDACS adapters
- `registry/` — versioned claimed-source/publisher context and actor identities
- `interpretation/casefile.py` — deterministic evidence packets and mention spans
- `interpretation/rhetorlint.py` — bounded bridge to an exact local reference engine
- `interpretation/assessment.py` — runtime evidence-link validator
- `interpretation/mention_counts.py` — counts-only mention report over one ledger file, read-only
- `spec/assessment.schema.json` — portable `ww3.assessment/v1` shape
- `cli/feed.py` — optional observation-first terminal feed
- `dashboard/app.py` — optional observation-first dashboard
- `core/collector.py` — headless collection-only watcher shared by the local UI paths
- `.github/workflows/ww3-ingest.yml` — production collection into the cached ledger
- `.github/workflows/ww3-export.yml` — encrypted exports, and the weekly `ledger/status.json` commit
- `ops/lab_archive.py` — the lab Mac's collector for the exports (`pull`, `watch`, `dispatch-ingest`, `accept-reset`)
- `ops/lab/` — its LaunchAgent templates and install/uninstall scripts
- `ops/ARCHIVE.md` — the archive runbook: keys, verification, restore, resets, the 60-day rule
- `ops/fly_runtime.py`, `ops/fly_backup.sh`, `fly.toml`, `Dockerfile` — the retired Fly deployment, kept as a record; its app and volume were deleted on 2026-11-09 and nothing runs them

## Commands

```bash
.venv/bin/python ww3.py ingest usgs --dry-run
.venv/bin/python ww3.py ingest gdacs --limit 50
.venv/bin/python ww3.py ingest news --limit 100
.venv/bin/python ww3.py sources --json
.venv/bin/python ww3.py capture records.json --json
.venv/bin/python ww3.py observations
.venv/bin/python ww3.py interpret OBSERVATION_ID --json
.venv/bin/python ww3.py rhetoric OBSERVATION_ID --json
.venv/bin/python ww3.py casefile OBSERVATION_ID... --rhetorlint --json
.venv/bin/python ww3.py validate-assessment assessment.json --json
.venv/bin/python ww3.py mentions LEDGER_PATH --json
.venv/bin/python ww3.py analyze-observation OBSERVATION_ID
.venv/bin/python ww3.py runs --status failed
.venv/bin/python ww3.py provenance EVENT_ID
.venv/bin/python ww3.py feed --watch
.venv/bin/streamlit run dashboard/app.py
.venv/bin/python -m pytest -q
```

`ingest --dry-run` still performs the selected external HTTP fetch, but skips
database initialization, all storage, and model work. Normal `ingest` and
`feed --watch` collect only; the watcher runs independent bounded USGS, RSS,
and GDACS cycles. `ingest --analyze` and `analyze-observation` are the
conspicuous, bounded opt-in model actions; the watcher has no model mode.

RhetorLint discovery checks `RHETORLINT_ROOT` first, then the sibling
`../rhetorlint-spec` checkout. `RHETORLINT_NODE` can select Node; otherwise the
bridge resolves `node` from `PATH`. It verifies and records the local core and
English-rules hashes, then runs exact copies from a one-use temporary snapshot.
The bridge has no npm/npx/download path, but the configured checkout and
executable are trusted local code with ordinary user privileges; they are not
prevented from filesystem, process, or network access.

`casefile --rhetorlint` accepts at most eight Observations and stops accepting
annotation results after 16 MiB or 8,192 marks in aggregate. Each Observation
also retains the per-run passage/input/output and timeout bounds in
`interpretation/rhetorlint.py`.

## Verification boundary

Tests must use disposable DB/stream paths, deny DNS/socket access, replace the
real Claude executable, and set `WW3_DISABLE_LLM=1`. Collection tests must assert
zero AnalysisRun, Event, stream, subprocess, and model calls. Never weaken these
controls to make a test pass.

The socket and Claude denials are installed at `conftest.py` import time through
a module-owned patcher, so a test calling `monkeypatch.undo()` cannot restore
the real ones for the rest of its body. The denial covers the call shapes an
adapter can plausibly reach for; it is a guard against accident, not a sandbox
against an adversary.

Tests of the explicit rhetoric path may replace its Node subprocess, but the
ordinary collection and projection boundaries must remain subprocess-free.

Do not run live feeds, enable Claude, mutate ignored local databases, dispatch
workflows, run `ops/lab_archive.py` against GitHub, install the lab
LaunchAgents, or deploy without explicit scope. The archive's keyring and
databases stay on the lab Mac: never read them into a chat, commit them, or
print publisher text from them.

## Current limits

- No cross-source event clustering, independence, or syndication graph. A
  casefile measures shared visible text between its own records
  (`ww3.shared-text/v1`) and reports the arithmetic; it does not establish a
  shared origin where the measure is high, and a low measure is not evidence
  of independence — independent reporting of one event, and a translation of
  one wire story, both share few tokens.
- Sources registered beyond the original English set ship
  `collection_enabled: false` and say so in their own caveat. The 0.1.3
  endpoints still marked unverified were never fetched here, so none is
  confirmed to exist or to serve what its entry claims; NHK's feed (0.1.5) was
  checked but is held by its terms; the official feeds surveyed on 2026-11-09 (0.1.10)
  were fetched and parsed, or say why not, but their publishers' terms were
  not reviewed. A human verifies a feed and its canonical hosts before enabling it,
  and `ingestion/` has not been exercised against a non-UTF-8 or non-English
  response.
- Actor aliases now carry native-script forms, so a mention can be seen in
  text this framework could not previously see it in. Two limits remain named
  rather than solved: scripts that attach prefixes to a noun (Arabic, Hebrew)
  can still hide an occurrence behind the leading guard, and any script absent
  from the unspaced-range table keeps the old structural blind spot.
- Source and actor registries are finite, hand-curated, and were English-only; there
  is no live-verified official China adapter or multilingual/local-reporting
  layer.
- Source/control-group counts are descriptive only; they do not establish
  corroboration, and official publication/enactment is not a blanket truth
  finding.
- Claimed source/HTTPS-host consistency is not publisher authentication;
  inconsistent or missing hosts stay out of publisher/control-group counts.
- `source_confidence` is legacy collection metadata, not credibility or truth.
- Registered actor matches are bounded and may be incomplete. They measure
  visible mentions only, not power or intent.
- Mention counts cover registered actors only and, by default, the newest
  stored revision of each source record. An actor outside the registry is
  never counted, an A→B→A change leaves B as the newest stored revision, and
  only the publisher's own actor id is treated as a self-mention.
- RhetorLint matches language patterns only; it does not detect truth,
  deception, or motivation.
- Assessment validation checks lineage and structure, not whether an assessor
  semantically labeled a claim, actor, evidence effect, power basis, or intent
  rationale correctly.
- No automatic forecast resolution/calibration workflow.
- Revision identity does not record every repeated fetch, metadata-only change,
  or A→B→A occurrence.
- Per-response byte caps and per-run record caps are not a universal resource
  sandbox; feed parsers materialize each bounded response.
- A feed cut short is refused only when feedparser's strict parser stopped at
  the cut. That parser stops at its first error and feedparser then re-reads
  the whole document with its loose parser, so a document whose strict parse
  already failed earlier (for example a bare `&`, an undefined entity such as
  `&nbsp;`, an undeclared prefix, whitespace before `<?xml`, a mismatched end
  tag, a DOCTYPE that feedparser's rewriting breaks) and is also cut short is
  stored as before.
- Historical Events may lack Observation lineage; existing failed runs remain
  historical and collection does not retry them.
- The public documentation is a reviewed copy served from cambridgetcg.github.io;
  this repository deploys nothing to Pages, and no dashboard, public ledger,
  RhetorLint process, or model-derived analysis is hosted anywhere.
- The Actions cache holds the only live copy of the ledger, and the archive on
  the lab Mac trails it by up to about a day while that Mac runs. One cache and
  one Mac are not high availability. A cache miss fails ingest rather than
  forking the ledger; recovery is a deliberate new ledger, with the history
  left in the archive (`ops/ARCHIVE.md`).
- GitHub disables a public repository's schedules after 60 days without
  repository activity. The weekly status commit and the lab's `watch`
  re-enabling a disabled workflow are the guards; whether a `GITHUB_TOKEN` push
  counts as activity is not documented.
- Per-feed failures, including answers that are not feeds and feed documents
  that end before they are finished, are reported in each ingest run's
  warnings and step summary, and per-source staleness in the lab's `watch`;
  none of it is alerted on. A step stopped at its time limit (USGS 2 minutes,
  the news feeds 10, GDACS 3) reports neither; the runner's timed-out error and
  the run's failure or GDACS warning are what show, as read from the runner's
  source (no step has reached its limit on GitHub yet). One failing source does
  not stop the others — a publisher changing its feed URL must not cost the
  rest a cycle — so a source can stop being collected while every other source
  keeps arriving. Within the news step, a feed slow enough to reach the limit
  still costs the feeds read after it that run.
- The RhetorLint bridge runs a sibling checkout, not a pinned release artifact,
  so upgrading that checkout changes this system's rhetoric output with no
  change here. The engine and rule hashes are recorded per run, which makes the
  drift legible after the fact but does not prevent it.
