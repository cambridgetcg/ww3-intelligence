# Repository guidance

This is a local evidence-first geopolitical monitoring prototype. Read
`docs/ARCHITECTURE.md` and `README.md` for the current architecture and
capability limits.

[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) is the longer guide: purpose,
contracts, data flow, commands and current limits. Claude Code imports it here
when it is started in this folder; otherwise open the link:

@docs/ARCHITECTURE.md

## Invariants

- Source records enter through `core/collection.py` and
  `core/observations.py`; collection stops at immutable Observation capture.
- Pure source views come from `core/projections.py`. Do not add inferred risk,
  credibility, significance, confirmation, or probability to that contract.
- `registry/sources.json` describes delivery, publisher/control lineage, roles,
  authority scope, and caveats; `registry/actors.json` describes identity and
  aliases. Never add truth, reliability, power, motivation, or intent scores.
- Source roles include `institutional-publication` and `automated-alert`; they
  describe the record type, not truth or credibility. New adapters keep the
  legacy `source_confidence` field at `not-assessed`; never interpret it as
  factual confidence or source credibility.
- Source identity is only claimed source-ID plus HTTPS canonical-host
  consistency. It is not authentication. Spoofed/mismatched or missing hosts do
  not contribute publisher, known control-group, or host-consistent content-role
  context.
- Publication or enactment can evidence what an actor published or did within
  the cited scope; it does not make all embedded claims true. Publisher
  diversity is not independent corroboration, and actor mention volume is not
  power.
- Actor-alias matching is bounded and may be incomplete. Preserve scan limits,
  truncation metadata, and the casefile completeness status.
- `ww3.py mentions` reads a ledger file read-only and prints counts and ids
  only; keep publisher text, matched strings and unregistered source ids out of
  its output.
- RhetorLint is an explicit local visible-language annotator only. Its marks
  must never feed truth, deception, credibility, intent, actor attribution, or
  Event inference. Keep `strip` omitted so evidential qualifiers survive. Its
  configured root and executable are trusted local code running with user
  privileges, not a filesystem/process/network sandbox.
- `ww3.assessment/v1` claims retain exact passage lineage and registered subject
  actors. Power bases are evidence-linked, time-scoped capacity descriptions
  with required relational/geographic/operational scope and
  limitations/falsifiers, never scores. Every related actor needs joint
  supporting verbatim capacity evidence naming and subject-linking both actors;
  bilateral leverage has exactly one counterparty. Intent entries need IDs,
  rationale/time scope, reasoned evidence links, action/public-position/denial
  support about the actor, alternatives, and falsifiers. Power/intent support
  must be verbatim and visibly name the actor; capability or paraphrase alone
  is invalid and there is no intent confidence/probability field. Publisher
  attribution additionally requires registry and HTTPS host consistency.
- Model-derived Events enter through the explicit AnalysisRun path in
  `core/pipeline.py`; collection must never invoke it implicitly.
- Observation content is append-only, enforced by triggers that refuse UPDATE,
  DELETE and REPLACE. Corrections become linked revisions.
- Model output is untrusted and must pass `analysis/schema.py` before storage.
- Derived event and branch writes stay inside the fenced transaction in
  `core/pipeline.py`.
- Never promote one observation beyond `reported` as independent confirmation.
- Provenance URLs come from captured observations, not model output.
- SQLite is canonical; JSONL is a non-authoritative compatibility view.

## Safe verification

```bash
.venv/bin/python -m pytest -q
```

The test suite must use disposable DB/stream paths, deny DNS/socket access,
replace the real Claude path, and leave `data/ww3.db` plus repository JSONL
unchanged. Do not weaken these controls to make a test pass.

Do not run real feeds, enable Claude, mutate the ignored local databases,
dispatch workflows, run `ops/lab_archive.py` against GitHub, install the lab
LaunchAgents, or publish/deploy this repository unless the user explicitly puts
that action in scope. `WW3_DISABLE_LLM` is default-disabled; deliberate model
use requires an explicit analysis action plus a false value such as `0`.

## Production and archive

This repository is public. Production collection runs on GitHub Actions
(`ww3-ingest.yml`), into a SQLite ledger carried in the Actions cache;
`ww3-export.yml` encrypts copies of it, and the lab Mac collects, verifies and
keeps them (`ops/ARCHIVE.md`). The Fly runtime was retired on 2026-09-01, and its app and volume were deleted
on 2026-11-09 after the volume's ledger was copied into the archive; do not
describe it as live.

- The archive's keyring, ciphertexts and databases stay on the lab Mac. Never
  commit them, read them into a chat, or print publisher text from them;
  `ops/lab_archive.py` prints counts, identifiers and timestamps only.
- The archive never deletes a GitHub artifact; they expire on their own.
- No workflow writes to `main` except the scheduled export's status job, and
  it writes only `ledger/status.json`, which holds counts and a digest, never
  publisher text.

The public documentation is a reviewed copy served from cambridgetcg.github.io;
this repository deploys nothing to Pages. Neither that copy nor the Actions
collector is evidence that the dashboard, RhetorLint, or model layer is hosted.
