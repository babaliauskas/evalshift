# Per-suite source and target models — design

**Date:** 2026-12-08
**Status:** config shape and inheritance approved (2026-12-08). The bugs found
along the way are tracked apart from this feature, in epic ES-93 (ES-94, ES-95,
ES-96), and are fixed later — none of them is fixed here.
**Extends:** `2026-08-27-suite-scoped-evaluators-design.md` (same disease:
project-global config, per-suite workloads) and
`2026-10-16-bounded-capture-suites-design.md` §1, which deferred this
("No per-suite override in v1 … Follow-up").

## Problem

A project has one model pair: `defaults.source_model` /
`defaults.target_model`. A suite is one agent's captures, and agents in one
project routinely run on different models. `SuiteSource` carries `source`,
`path`, `evaluators`, `managed` and forbids everything else, so there is no
way to say "this suite runs on that model".

Take `support` on `claude-sonnet-5` (the defaults) and `router` on
`gpt-5.4-mini`. For `router` today:

| Stage | What happens |
| --- | --- |
| `compare --suite-name router` | Replays router's inputs on the default source and target. Neither arm is what router runs in production; the verdict looks normal. The only hint is a `⚠` freshness line, and only with a capture limit set. |
| `capture sync`, no router capture on the default model | The guardrail trips on every sync (`… not filtering by model — check defaults.source_model`), pointing at a key that is correct. Model staleness is off for the suite, so a later router migration never retires old-model cases. |
| `capture sync`, one stray router capture on the default model | The guardrail does not trip. Router's real traffic is "on another model": not eligible, and with `max_cases` its existing cases are retired first to make room. |
| `doctor` | A permanent `suite freshness` warning. The `judge family` row only checks the defaults pair. |
| CI | The action runs `evalshift all --yes --config … --suite-name …`; it has no model inputs, so every matrix job uses the defaults pair. |

`--from` / `--to` work per invocation, but they cannot be expressed in the
scaffolded CI workflow and do not reach sync or the freshness checks.

Each run already records its own pair (`state.json` → `models`, bundle
`manifest.source_model` / `target_model`) and the cache keys on the model, so
the pipeline is not the gap. Config resolution is.

### Found on the way: an auto-selected suite loses its name

`compare` and `run` pass the raw `--suite-name` option — `None` when the single
wired suite is auto-selected — to `cfg.evaluators_for(...)` and
`run_orchestrator(suite_name=...)` (`compare.py:588,690,717`,
`run.py:167,181`). Only the freshness lines use `selected_suite_name`.
Reproduced on `run` with a stubbed orchestrator (2026-12-08): on a one-suite
project, bare `evalshift run` resolves the suite's path but passes
`suite_name=None`, where `--suite-name router` passes `'router'`. `compare` has
the same call shape and was read, not run. So a bare run scores with the
top-level evaluators and records `suite_name: null`, and `evaluate`, `report`
and the bundle resolve the top level too.

**Tracked as ES-94 and not fixed here.** This design resolves the pair by the
same name the rest of the pipeline already uses (the raw `--suite-name`), so a
run stays internally consistent: a bare run on a one-suite project uses the
`defaults` pair, the top-level evaluators and a `null` recorded name, all
three. When ES-94 threads the selected name through, the suite's pair follows
with no further change. Until then a one-suite project that wants its suite's
pair passes `--suite-name` (CI already does).

## Goals

* A suite can name its own source and target model; a suite that does not
  inherits `defaults`, field by field.
* Every consumer of the configured pair resolves it through one method.
* A hand-written pair survives `capture sync`.
* Existing configs behave exactly as before, and no hosted baseline is
  orphaned for a suite that sets nothing.
* The warnings a multi-model project hits name the key that fixes them.

## Non-goals

* **A suite that is not migrating.** A suite that sets only `source_model`
  inherits the default target. No "skip this suite" marker in v1; it would also
  have to reach the CI `discover` matrix.
* **Several models inside one turn** (a routing call on one model, the answer
  on another). A replay sends every round to one model per arm.
* **Sync deriving `source_model` from captures.** The source model also defines
  staleness; deriving it from the majority recorded model would make that
  circular and flip silently mid-rollout. Sync suggests, a person writes.
* **`from` / `to` inputs on the GitHub Action.** Not needed: the action selects
  by `suite-name`, and the pair now comes from the YAML.
* Per-suite `migration_policy` — still deferred, as in the 2026-08-27 spec.

## Design

### 1. Config

```yaml
defaults:
  source_model: claude-sonnet-5
  target_model: claude-sonnet-5-5

suites:
  support:                       # inherits the defaults pair
    source: captured
    path: .evalshift/suites/support/golden.jsonl
  router:
    source: captured
    path: .evalshift/suites/router/golden.jsonl
    source_model: gpt-5.4-mini   # what this agent runs in production
    target_model: gpt-5.5        # what it is migrating to
```

`SuiteSource` gains `source_model: str | None = None` and
`target_model: str | None = None`, both `min_length=1` so a blank value fails
instead of reading as "unset". The names match `defaults` on purpose — the
entry already has a `source:` key (`captured` | `jsonl`), so a nested
`models: {source, target}` would read ambiguously. `extra="forbid"` is
unchanged; a typo (`sorce_model`) still fails loudly.

Resolution is one method beside `evaluators_for`:

```python
@dataclass(frozen=True, slots=True)
class SuiteModels:
    source: str | None
    target: str | None
    source_key: str   # "suites.router.source_model" or "defaults.source_model"
    target_key: str

class EvalShiftConfig:
    def models_for(self, suite_name: str | None) -> SuiteModels: ...
```

* Each field resolves on its own: the suite's value when set, else
  `defaults`. `null` and absent both mean "inherit" (unlike `evaluators`,
  there is nothing to remove).
* `None`, or a name with no `suites:` entry, resolves to `defaults` — the same
  rule as `evaluators_for`, so a raw `--suite <path>` run is unchanged.
* `source_key` / `target_key` say which config path supplied the value, so a
  message can name the key to edit.

Precedence for a run: `--from` / `--to` > `suites.<name>` > `defaults`.

### 2. `run` and `compare`

Both resolve the pair from the `--suite-name` option — the same value they
already hand to `cfg.evaluators_for(...)` and `run_orchestrator(suite_name=...)`:

```python
models = cfg.models_for(suite_name)
source_model = source or models.source
target_model = target or models.target
```

The "missing model selection" error keeps its text and adds the suite keys when
`--suite-name` is given. Nothing else about either command changes; in
particular the auto-selected suite is left exactly as it is today (ES-94).

### 3. `capture sync`

* **Staleness per suite.** `_SyncLimits` keeps `source_model` (the default) and
  gains the per-suite values; `_suite_rules` asks for the suite's own. A case
  or capture is on "another model" relative to *its suite's* source model.
  Bounded suites stay opt-in exactly as before: with neither capture limit set,
  no model is consulted.
* **Guardrail text names the key.**
  * inherited: `… not filtering by model — check defaults.source_model, or set suites.router.source_model if this suite runs on a different model`
  * suite's own: `… not filtering by model — check suites.router.source_model`
* **Carry-forward.** A managed entry is regenerated on every sync. Like
  `evaluators.trace_invariants`, the two model keys cannot be derived from a
  capture (the target never; the source — see Non-goals), so sync copies a
  prior entry's `source_model` / `target_model` into the entry it regenerates,
  verbatim. `managed: false` entries are untouched as today; the preview sync
  prints for them carries the keys too. The marker comment still says hand
  edits are overwritten — it cannot change, sync finds the region by matching
  it — so `docs/configuration.md` → `managed` documents the exception, as it
  does for `trace_invariants`.

### 4. `doctor`, `validate`, and compare's freshness lines

* **Freshness** (`doctor` rows, `compare` `⚠` lines) measures each suite
  against `models_for(suite).source`. `--from` still only picks what a run
  calls. `suite_freshness` takes the key alongside the model so
  `no_source_model_case` can name it:
  * inherited: `router: no case recorded on claude-sonnet-5 (seen: gpt-5.4-mini ×200); check defaults.source_model, or set suites.router.source_model if this suite runs on a different model, or record new captures`
  * suite's own: `router: no case recorded on gpt-5.4-mini (seen: …); check suites.router.source_model, or record new captures`
* **Judge family.** One helper, `configured_judge_overlaps(cfg)` in
  `models/family.py`, walks the top level and every suite, pairing each one's
  judges (`evaluators_for`) with its pair (`models_for`). One overlap per
  judge and set of overlapping arms: unprefixed when an overlapping arm comes
  from `defaults` (project-wide, however many suites inherit it), otherwise
  prefixed with every suite whose own key is an overlapping arm —
  `suite router: `, or `suites router, triage: `. `doctor` and `validate`
  both call it; `doctor`'s `ok` count covers only judges compared with a
  complete pair (`compared_judge_models`). The report is untouched — it
  already reads the run's own pair. (Revised after code review: the first
  cut deduplicated on judge and roles alone, which named only the first of
  two suites and pinned an inherited arm's overlap on a suite.)

### 5. Hosted bundle

`manifest.source_model` / `target_model` come from `state.json` and are
unchanged. `eval_config_hash` is computed over
`{version, prompts, defaults, evaluators, slices}`, and `defaults` carries the
*configured* pair — changing `defaults.target_model` today moves the hash and
makes a run incomparable with its baseline, by design. A pair set on the suite
sits outside that dict, so without a change a PR that edits
`suites.router.target_model` would be paired with a baseline that ran a
different target.

So the snapshot resolves the pair the same way it already resolves evaluators:
`defaults.source_model` / `target_model` in the hashed dict become
`models_for(state.suite_name)`. No key is added or removed.

* A suite that sets neither key resolves to `defaults` → byte-identical dict →
  **same hash; no baseline orphaned.**
* A suite that sets a key hashes as if `defaults` had been edited: a new
  comparability lineage from that commit, which is the truth.
* `--from` / `--to` still do not enter the hash, as today.

### 6. Docs

`docs/configuration.md` (new "Per-suite models" beside "Per-suite evaluators";
`managed`; the `defaults` rows; bounded suites), `DOCS.md`, `llms-full.txt`,
`docs/getting-started.md`, `docs/github-action.md` (matrix jobs pick the pair
up through `suite-name`; needs a CLI with this change), `docs/hosted.md` (§5),
the `EVALSHIFT.md` template in `_agents.py` (the two keys are hand-editable
inside the managed region), `CHANGELOG.md`.

## Deferred to epic ES-93

Three defects surfaced while designing this. Each is a ticket; none is fixed by
this change.

* **ES-94** — an auto-selected suite loses its name in `run` / `compare`
  (above). Until it lands, a bare run on a one-suite project uses the
  `defaults` pair.
* **ES-95** — with a capture limit set, one capture on the source model keeps
  the guardrail from tripping, so a suite's real traffic on another model is
  not eligible and its cases are retired. A suite that names its own
  `source_model` (§3) is no longer exposed; a suite that relies on `defaults`
  still is.
* **ES-96** — with no capture limit set, nothing warns that a suite was never
  recorded on its source model. Everything in §3–4 stays gated on a capture
  limit, per the 2026-10-16 spec §1; whether to relax that for one warning is
  decided on the ticket.
* **ES-97** (found in code review) — a managed region that does not parse as
  YAML is rewritten from scratch by `capture sync`, with exit 0 and no
  warning, dropping other suites' entries and any hand edit. The carry-forward
  in §3 therefore holds only for a region that parses; the docs say to indent
  a hand-written key like `path:`.

## Compatibility

* New optional keys; every existing config loads and resolves as before.
* The resume `config_hash` moves for a config with a `suites:` entry (the two
  keys are in each entry's canonical dump, set or not), so a run left in
  progress by an older CLI cannot be `--resume`d after upgrading — the same
  note earlier config additions carried. The changelog says so.
* `state.json`, `golden.jsonl`, case files and the bundle schema are unchanged.
* `eval_config_hash` is unchanged for every suite without a model key (§5).
* The GitHub Action needs no change beyond pinning a CLI that has this.

## Follow-ups outside this repo

* `evalshift-server/BUNDLE_SPEC.md` → "Evaluator config": one sentence that
  `defaults.source_model` / `target_model` are the suite-resolved pair.
* Hosted UI: confirm nothing assumes one pair per project (not checked).
* `evalshift-action`: bump the default `evalshift-version` after release.

## Testing

* `models_for`: inherit, own pair, each field on its own, `None` / unknown
  name, blank rejected.
* `run` / `compare`: with `--suite-name`, the suite's pair reaches
  `run_orchestrator`; `--from` / `--to` win; a suite without keys runs on
  `defaults`.
* Sync: a suite that names its model keeps its own traffic, including when a
  stray capture on the default model is present; both guardrail texts; model
  keys survive a regeneration and appear in a frozen preview.
* Freshness and judge family per suite, in `doctor`, `validate` and `compare`.
* Bundle: pinned hash unchanged for a suite without model keys; different for
  one with; snapshot `defaults` shows the resolved pair.
