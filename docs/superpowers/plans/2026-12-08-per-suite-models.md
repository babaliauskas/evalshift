# Per-Suite Models Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A `suites:` entry can set its own `source_model` / `target_model`; a suite that sets neither (or one) inherits `defaults` field by field. `run`, `compare`, `capture sync`, `doctor`, `validate` and the hosted bundle all resolve the pair through one method.

**Architecture:** `EvalShiftConfig.models_for(suite_name) -> SuiteModels` sits beside `evaluators_for` and is the only place the pair is resolved. Every consumer that reads `cfg.defaults.source_model` / `target_model` today switches to it. `capture sync` carries the two keys through its regeneration of a managed entry, the way it already carries `evaluators.trace_invariants`.

**Tech Stack:** Python 3.11+, pydantic v2, Typer + Rich, pytest, uv.

**Spec:** `docs/superpowers/specs/2026-12-08-per-suite-models-design.md` — read it first; this plan argues from it.

## Global Constraints

- Python floor 3.11. Every module starts with `from __future__ import annotations`; public functions/classes get Google-style docstrings; `mypy --strict src/evalshift_cli` stays clean.
- Names, verbatim: `SuiteSource.source_model`, `SuiteSource.target_model`, `SuiteModels` (`source`, `target`, `source_key`, `target_key`), `EvalShiftConfig.models_for`, `configured_judge_overlaps`.
- **The bugs found during design are not fixed here.** They are tickets in epic ES-93: ES-94 (an auto-selected suite loses its name), ES-95 (one stray capture keeps the sync guardrail from tripping), ES-96 (no warning without capture limits). Do not thread `selected_suite_name` into `evaluators_for` / `run_orchestrator`, do not change when the guardrail trips, and do not emit freshness findings without a capture limit.
- Precedence for a run: `--from` / `--to` > `suites.<name>.*` > `defaults.*`. Each field inherits on its own.
- `models_for(None)` and `models_for(<name with no entry>)` return the `defaults` pair — the same rule as `evaluators_for`. Nothing that predates this change may behave differently.
- All config models keep `extra="forbid"`. No new top-level key; nothing is added to `Defaults` (the hosted `eval_config_hash` hashes `defaults`).
- Bounded suites stay opt-in: with neither `captures.max_age` nor `captures.max_cases` set, `capture sync` consults no model at all. Relaxing that for a warning is ES-96, not this plan.
- Freshness and staleness are measured against the *configured* pair (`models_for`), never `--from`. `tests/unit/test_compare_command.py::TestFreshnessLines::test_freshness_measures_against_defaults_source_model_not_from` must stay green untouched.
- `eval_config_hash` must not move for a suite that sets no model key: `tests/unit/test_bundle_shape.py` pins three hashes (`_HASH_BEFORE_TRACE_INVARIANTS`, `_HASH_BEFORE_THE_REMOVAL`, and the `trace_invariants` class) — all stay green untouched.
- `SUITES_MARKER_BEGIN` / `SUITES_MARKER_END` must not change by a byte (sync finds the region by matching them).
- Test model ids: use ids `init.py` already scaffolds, so the registry resolves their provider — `claude-sonnet-5`, `gpt-5.4-mini`, `gpt-5.6-luna`, `gemini-2.5-flash`, `gemini-2.5-pro`.
- User-facing strings, verbatim (`{suite}` is the suite's name):
  - sync guardrail, inherited model: `… not filtering by model — check defaults.source_model, or set suites.{suite}.source_model if this suite runs on a different model`
  - sync guardrail, suite's own model: `… not filtering by model — check suites.{suite}.source_model`
  - freshness `no_source_model_case`, inherited: `{suite}: no case recorded on {model} (seen: {seen}); check defaults.source_model, or set suites.{suite}.source_model if this suite runs on a different model, or record new captures`
  - freshness `no_source_model_case`, suite's own: `{suite}: no case recorded on {model} (seen: {seen}); check suites.{suite}.source_model, or record new captures`
  - missing models with `--suite-name` given: `missing model selection: pass --from / --to, or set source_model / target_model under suites.{suite} or defaults in evalshift.yaml.` (no `--suite-name`: today's text, unchanged)
  - judge overlap that holds only for a suite: `suite {suite}: ` + the existing `describe_overlap` sentence.
- Gate ("green" = all four, as CI): `uv run ruff check . && uv run ruff format --check . && uv run mypy --strict src/evalshift_cli && uv run pytest -q` (coverage floor 90). `make ci` is the exact CI mirror.
- Branch `feat/per-suite-models`, cut from `main` (the checkout may be sitting on `feat/project-scoped-cache`; do not build on it). Conventional Commits, each message ending with `Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>`. Never `--no-verify`.
- `docs/superpowers/` is gitignored: add the spec and this plan with `git add -f` (Task 9).

## Review Focus

- A config with no suite model keys resolves, runs, syncs and hashes exactly as before — Task 1 `test_a_suite_without_models_inherits_the_defaults_pair`, Task 7's untouched pinned hashes.
- A hand-written pair survives a sync, managed or frozen — Task 3.
- A suite that names its model keeps its own traffic even with a stray capture on the default model (the unconfigured case is ES-95) — Task 4 `test_a_stray_capture_on_the_default_model_does_not_evict_the_suites_traffic`.
- `run` / `compare` resolve the pair from the same name they pass to `evaluators_for` and the orchestrator (the raw `--suite-name`), so pair, evaluators and recorded name always agree. A bare run on a one-suite project therefore still uses `defaults` — that is ES-94, and Task 2 pins it with `test_a_bare_run_still_resolves_like_no_suite_was_named`.
- The hash moves when, and only when, the suite's configured pair differs from `defaults` — Task 7.

---

### Task 1: Config — the two keys and `models_for`

**Files:**
- Modify: `src/evalshift_cli/config/models.py` (`SuiteSource`, new `SuiteModels`, `EvalShiftConfig.models_for`, `__all__`)
- Test: `tests/unit/test_config_suites.py`

**Interfaces:**
- Produces: `SuiteModels` (frozen, slotted dataclass), `EvalShiftConfig.models_for(suite_name: str | None) -> SuiteModels`.

- [x] **Step 1: Write the failing tests** (append to `tests/unit/test_config_suites.py`)

```python
def _two_agents() -> EvalShiftConfig:
    return EvalShiftConfig.model_validate(
        _base_config(
            defaults={"source_model": "claude-sonnet-5", "target_model": "claude-sonnet-5-5"},
            suites={
                "support": {"path": "support.jsonl"},
                "router": {
                    "path": "router.jsonl",
                    "source_model": "gpt-5.4-mini",
                    "target_model": "gpt-5.6-luna",
                },
                "triage": {"path": "triage.jsonl", "source_model": "gpt-5.4-mini"},
            },
        ),
    )


def test_a_suite_without_models_inherits_the_defaults_pair() -> None:
    models = _two_agents().models_for("support")
    assert (models.source, models.target) == ("claude-sonnet-5", "claude-sonnet-5-5")
    assert models.source_key == "defaults.source_model"
    assert models.target_key == "defaults.target_model"


def test_a_suite_with_its_own_pair_uses_it() -> None:
    models = _two_agents().models_for("router")
    assert (models.source, models.target) == ("gpt-5.4-mini", "gpt-5.6-luna")
    assert models.source_key == "suites.router.source_model"
    assert models.target_key == "suites.router.target_model"


def test_each_model_inherits_on_its_own() -> None:
    models = _two_agents().models_for("triage")
    assert (models.source, models.target) == ("gpt-5.4-mini", "claude-sonnet-5-5")
    assert models.source_key == "suites.triage.source_model"
    assert models.target_key == "defaults.target_model"


@pytest.mark.parametrize("name", [None, "not-wired"])
def test_no_suite_or_an_unknown_one_resolves_to_defaults(name: str | None) -> None:
    models = _two_agents().models_for(name)
    assert (models.source, models.target) == ("claude-sonnet-5", "claude-sonnet-5-5")


def test_nothing_configured_resolves_to_none() -> None:
    models = EvalShiftConfig.model_validate(_base_config()).models_for(None)
    assert (models.source, models.target) == (None, None)


def test_a_blank_suite_model_is_rejected() -> None:
    with pytest.raises(ValidationError):
        EvalShiftConfig.model_validate(
            _base_config(suites={"x": {"path": "p.jsonl", "source_model": ""}}),
        )
```

- [x] **Step 2: Run them, watch them fail** — `uv run pytest tests/unit/test_config_suites.py -q` (`models_for` does not exist; `source_model` is a forbidden extra).

- [x] **Step 3: Implement**

`SuiteSource` gains, after `path`, with an `Attributes:` entry each:

```python
    source_model: str | None = Field(default=None, min_length=1)
    target_model: str | None = Field(default=None, min_length=1)
```

Above `EvalShiftConfig`:

```python
@dataclass(frozen=True, slots=True)
class SuiteModels:
    """The model pair one suite is compared on, and where each half came from.

    Attributes:
        source: The source ("before") model, or ``None`` when neither the suite
            nor ``defaults`` names one.
        target: The target ("after") model, or ``None`` likewise.
        source_key: The config path that supplied ``source`` —
            ``suites.<name>.source_model`` or ``defaults.source_model`` — so a
            message can name the key to edit.
        target_key: The same, for ``target``.
    """

    source: str | None
    target: str | None
    source_key: str
    target_key: str
```

On `EvalShiftConfig`, directly under `evaluators_for`:

```python
    def models_for(self, suite_name: str | None) -> SuiteModels:
        """Resolve the model pair a given named suite is compared on.

        The single resolution point for per-suite models, for the reason
        :meth:`evaluators_for` is one: run, sync, doctor and the hosted bundle
        must agree on which pair a suite means.

        Each half resolves on its own: the suite's value when it sets one,
        else ``defaults``. ``null`` and absent both mean "inherit".

        Args:
            suite_name: The ``suites:`` key. ``None`` (a raw ``--suite <path>``
                run) or a name with no entry resolves to ``defaults``.

        Returns:
            The resolved pair with the config path of each half.
        """
        suite = self.suites.get(suite_name) if suite_name is not None else None
        source, source_key = self.defaults.source_model, "defaults.source_model"
        target, target_key = self.defaults.target_model, "defaults.target_model"
        if suite is not None and suite.source_model is not None:
            source, source_key = suite.source_model, f"suites.{suite_name}.source_model"
        if suite is not None and suite.target_model is not None:
            target, target_key = suite.target_model, f"suites.{suite_name}.target_model"
        return SuiteModels(
            source=source, target=target, source_key=source_key, target_key=target_key
        )
```

Add `"SuiteModels"` to `__all__`. Update the `Defaults` docstring lines for `source_model` / `target_model`: "…Overridable per suite (`suites.<name>.source_model`) and on the CLI."

- [x] **Step 4: Green** — the test file, then the four-part gate.
- [x] **Step 5: Commit** — `feat(config): per-suite source_model / target_model with models_for`

---

### Task 2: `run` and `compare` use the named suite's pair

**Files:**
- Modify: `src/evalshift_cli/cli/commands/run.py`, `src/evalshift_cli/cli/commands/compare.py`
- Test: `tests/unit/test_run_command.py`, `tests/unit/test_compare_command.py`

**Interfaces:**
- Consumes: `models_for` (Task 1).

- [x] **Step 1: Write the failing tests.** In `test_run_command.py`, a class beside `TestRunNoninteractive`, reusing its stub-the-orchestrator idiom:

```python
class TestRunPerSuiteModels:
    """A suite's own pair reaches the orchestrator; ``--from`` / ``--to`` still win."""

    _TWO = """
        version: 1
        prompts:
          - id: greet
            detection: manual
            content: "Hi {name}"
            variables: [name]
        defaults:
          source_model: gemini-2.5-flash
          target_model: gemini-2.5-pro
        suites:
          support:
            source: jsonl
            path: support.jsonl
          router:
            source: jsonl
            path: router.jsonl
            source_model: gpt-5.4-mini
            target_model: gpt-5.6-luna
    """

    def _kwargs(
        self, monkeypatch: pytest.MonkeyPatch, tmp_path: Path, config: str, *args: str
    ) -> dict[str, Any]:
        (tmp_path / "evalshift.yaml").write_text(config, encoding="utf-8")
        row = '{"id": "ex1", "inputs": {"name": "Ada"}, "tools": []}\n'
        for name in ("support", "router"):
            (tmp_path / f"{name}.jsonl").write_text(row, encoding="utf-8")
        monkeypatch.chdir(tmp_path)
        _set_api_keys(monkeypatch)
        monkeypatch.setenv("OPENAI_API_KEY", "test-openai-key")
        captured: dict[str, Any] = {}

        async def fake_orchestrator(**kwargs: Any) -> Any:
            captured.update(kwargs)
            raise RuntimeError("stop here — we only care about kwargs")

        monkeypatch.setattr(
            "evalshift_cli.cli.commands.run.run_orchestrator", fake_orchestrator
        )
        runner.invoke(app, ["run", "--yes", *args])
        return captured

    def test_a_suite_with_its_own_pair_runs_on_it(
        self, monkeypatch: pytest.MonkeyPatch, tmp_path: Path
    ) -> None:
        kwargs = self._kwargs(monkeypatch, tmp_path, self._TWO, "--suite-name", "router")
        assert (kwargs["source_model"], kwargs["target_model"]) == ("gpt-5.4-mini", "gpt-5.6-luna")

    def test_a_suite_without_a_pair_runs_on_the_defaults(
        self, monkeypatch: pytest.MonkeyPatch, tmp_path: Path
    ) -> None:
        kwargs = self._kwargs(monkeypatch, tmp_path, self._TWO, "--suite-name", "support")
        assert (kwargs["source_model"], kwargs["target_model"]) == (
            "gemini-2.5-flash",
            "gemini-2.5-pro",
        )

    def test_from_and_to_beat_the_suite_pair(
        self, monkeypatch: pytest.MonkeyPatch, tmp_path: Path
    ) -> None:
        kwargs = self._kwargs(
            monkeypatch, tmp_path, self._TWO,
            "--suite-name", "router", "--from", "gemini-2.5-pro", "--to", "gemini-2.5-flash",
        )
        assert (kwargs["source_model"], kwargs["target_model"]) == (
            "gemini-2.5-pro",
            "gemini-2.5-flash",
        )

    def test_a_bare_run_still_resolves_like_no_suite_was_named(
        self, monkeypatch: pytest.MonkeyPatch, tmp_path: Path
    ) -> None:
        """ES-94: the auto-selected suite is not treated as named. Pair, evaluators and
        recorded name must agree, so until that ticket lands the pair is the defaults one."""
        one = self._TWO.replace(
            "          support:\n            source: jsonl\n            path: support.jsonl\n", ""
        )
        kwargs = self._kwargs(monkeypatch, tmp_path, one)  # no --suite-name
        assert kwargs["suite_name"] is None
        assert (kwargs["source_model"], kwargs["target_model"]) == (
            "gemini-2.5-flash",
            "gemini-2.5-pro",
        )
```

In `test_compare_command.py`, the first three cases end to end: `_patch_client` (plus `OPENAI_API_KEY`), run `compare --yes --suite-name …`, then read the one `state.json` under `.evalshift/runs/` and assert `state["models"]["source"]` / `["target"]` end with the expected ids. Add one more: with `--suite-name router` and no model anywhere, the output contains `under suites.router or defaults`.

- [x] **Step 2: Run them, watch them fail.** `test_a_bare_run_still_resolves_like_no_suite_was_named` passes already; it is a guard, not a driver.

- [x] **Step 3: Implement.** In both commands replace the two `cfg.defaults` reads:

```python
models = cfg.models_for(suite_name)
source_model = source or models.source
target_model = target or models.target
```

`suite_name` is the raw option — the value both commands already pass to `cfg.evaluators_for(...)` and `run_orchestrator(suite_name=...)`. Do not switch any of the three to `selected_suite_name` (ES-94). Use the Global Constraints string for the missing-model error when `suite_name` is not `None`. An unknown `--suite-name` resolves to the `defaults` pair here and is rejected a few lines later by `resolve_suite_path`, as today.

- [x] **Step 4: Green.**
- [x] **Step 5: Commit** — `feat(cli): run and compare use the named suite's model pair`

---

### Task 3: `capture sync` keeps a suite's model keys

**Files:**
- Modify: `src/evalshift_cli/cli/commands/capture.py` (`_build_suite_entries`, new `_keep_models`)
- Test: `tests/unit/test_cli_capture.py` (beside `test_sync_keeps_a_managed_suites_trace_invariants`)

- [x] **Step 1: Write the failing tests**

```python
def test_sync_keeps_a_managed_suites_model_pair(tmp_path: Path) -> None:
    """Nobody can derive a migration target from a capture; regeneration must not drop it."""
    config_path = tmp_path / "evalshift.yaml"
    suite_path = tmp_path / "suites" / "router" / "golden.jsonl"
    suite_path.parent.mkdir(parents=True)
    suite_path.write_text("", encoding="utf-8")
    existing = {
        "router": {
            "source": "captured",
            "path": "suites/router/golden.jsonl",
            "evaluators": {"tool_selection": [{"name": "old"}]},
            "source_model": "gpt-5.4-mini",
            "target_model": "gpt-5.6-luna",
        },
    }

    entries, frozen = _build_suite_entries(
        {"router": suite_path}, {"router": None}, config_path=config_path, existing=existing
    )

    assert frozen == {}
    assert entries["router"] == {
        "source": "captured",
        "path": "suites/router/golden.jsonl",
        "source_model": "gpt-5.4-mini",
        "target_model": "gpt-5.6-luna",
    }
    assert list(entries["router"])[:4] == ["source", "path", "source_model", "target_model"]
```

Plus: `test_sync_keeps_only_the_model_key_that_was_written` (prior has `source_model` alone → no `target_model` key appears), and `test_sync_preview_of_a_frozen_suite_shows_its_model_pair` (prior `managed: False` with both keys → `frozen["router"]["source_model"] == "gpt-5.4-mini"`, `entries["router"]` is the prior entry untouched).

- [x] **Step 2: Watch them fail.**
- [x] **Step 3: Implement** `_keep_models(fresh, prior)` next to `_keep_trace_invariants`: when `prior` is a `Mapping`, copy `source_model` / `target_model` verbatim (unvalidated, like every carried entry) and rebuild the dict so they sit right after `path`. Chain it in `_build_suite_entries`: `fresh = _keep_models(_keep_trace_invariants(suite_entry_payload(...), prior), prior)`. Update `_build_suite_entries`' docstring ("Everything else … is derived") to name both exceptions.
- [x] **Step 4: Green.**
- [x] **Step 5: Commit** — `feat(cli): capture sync carries a suite's model pair through regeneration`

---

### Task 4: `capture sync` measures each suite against its own source model

**Files:**
- Modify: `src/evalshift_cli/cli/commands/capture.py` (`_SyncLimits`, `_sync_limits`, `_suite_rules`, the `capture_sync` docstring/help)
- Test: `tests/unit/test_cli_capture_limits.py`

- [x] **Step 1: Write the failing tests.** Add a helper and three tests:

```python
def _set_suite_model(path: Path, suite: str, model: str) -> None:
    """Hand-write ``source_model`` into a suite's entry inside the managed region."""
    text = path.read_text(encoding="utf-8")
    assert f"  {suite}:\n" in text
    path.write_text(
        text.replace(f"  {suite}:\n", f"  {suite}:\n    source_model: {model}\n", 1),
        encoding="utf-8",
    )


def test_a_suite_is_measured_against_its_own_source_model(
    tmp_path: Path, monkeypatch: pytest.MonkeyPatch
) -> None:
    for i in range(3):
        _put(tmp_path, f"cap_{i}", suite="beta", model_id="gpt-5.4-mini")
    _config(tmp_path / "evalshift.yaml")  # defaults.source_model: claude-sonnet-5
    _at(monkeypatch, 12)

    first = _sync(tmp_path)
    assert (
        "not filtering by model — check defaults.source_model, or set "
        "suites.beta.source_model if this suite runs on a different model"
    ) in _flat(first)

    _set_suite_model(tmp_path / "evalshift.yaml", "beta", "gpt-5.4-mini")
    second = _sync(tmp_path)
    assert "not filtering by model" not in _flat(second)
    assert "source_model: gpt-5.4-mini" in (tmp_path / "evalshift.yaml").read_text("utf-8")


def test_a_stray_capture_on_the_default_model_does_not_evict_the_suites_traffic(
    tmp_path: Path, monkeypatch: pytest.MonkeyPatch
) -> None:
    for i in range(3):
        _put(tmp_path, f"real_{i}", suite="beta", model_id="gpt-5.4-mini")
    _put(tmp_path, "stray", suite="beta")  # one capture on claude-sonnet-5
    _config(tmp_path / "evalshift.yaml")
    _at(monkeypatch, 12)
    _sync(tmp_path)
    assert _cases(tmp_path, "beta") == {"stray"}  # today's hazard: only the stray is eligible

    _set_suite_model(tmp_path / "evalshift.yaml", "beta", "gpt-5.4-mini")
    _sync(tmp_path)

    assert _cases(tmp_path, "beta") == {"real_0", "real_1", "real_2"}


def test_a_wrong_suite_model_names_the_suite_key(
    tmp_path: Path, monkeypatch: pytest.MonkeyPatch
) -> None:
    for i in range(3):
        _put(tmp_path, f"cap_{i}", suite="beta")
    _config(tmp_path / "evalshift.yaml")
    _at(monkeypatch, 12)
    _sync(tmp_path)
    _set_suite_model(tmp_path / "evalshift.yaml", "beta", "gpt-9")

    result = _sync(tmp_path)

    assert "not filtering by model — check suites.beta.source_model" in _flat(result)
    assert len(_cases(tmp_path, "beta")) == 3
```

The second test's first assertion documents current behaviour; if it does not hold as written, fix the test to what sync actually does today before changing any code — the point of the test is the last line.

- [x] **Step 2: Watch them fail.**
- [x] **Step 3: Implement.** `_SyncLimits` gains

```python
    #: ``suites.<name>.source_model`` for the suites that set one (spec §3).
    suite_source_models: Mapping[str, str] = field(default_factory=dict)

    def source_model_for(self, suite: str) -> tuple[str | None, str]:
        """The model ``suite``'s cases are measured against, and the config key it came from."""
        own = self.suite_source_models.get(suite)
        if own is not None:
            return own, f"suites.{suite}.source_model"
        return self.source_model, "defaults.source_model"
```

filled in `_sync_limits` from `cfg.suites`. `_suite_rules` calls `limits.source_model_for(suite)` and picks the guardrail tail by key (Global Constraints strings). Reword the `capture_sync` docstring's "recorded on another model than defaults.source_model" to "than the suite's source model (`suites.<name>.source_model`, else `defaults.source_model`)"; `test_help_describes_bounded_suites` may pin the old phrase — update it deliberately.
- [x] **Step 4: Green.** `test_a_source_model_no_capture_ran_on_filters_nothing` must pass unmodified (its assertion is a prefix of the new text).
- [x] **Step 5: Commit** — `feat(cli): capture sync measures staleness against each suite's own source model`

---

### Task 5: Freshness per suite — `doctor` and `compare`

**Files:**
- Modify: `src/evalshift_cli/captures/freshness.py`, `src/evalshift_cli/cli/commands/doctor.py` (`_suite_freshness_checks`), `src/evalshift_cli/cli/commands/compare.py` (`_freshness_lines` and its call)
- Test: `tests/unit/test_captures_freshness.py`, `tests/unit/test_doctor.py` (`TestSuiteFreshnessCheck`), `tests/unit/test_compare_command.py` (`TestFreshnessLines`)

**Interfaces:**
- `suite_freshness(..., source_model: str | None, source_model_key: str = "defaults.source_model", now: datetime)`.

- [x] **Step 1: Failing tests.**
  - `test_captures_freshness.py`: `test_an_inherited_source_model_suggests_the_suite_key` (default key → message ends with the "inherited" string) and `test_the_finding_names_the_suite_key_when_the_suite_set_its_model` (`_check(tmp_path, source_model_key="suites.alpha.source_model")` → message ends `check suites.alpha.source_model, or record new captures`).
  - `test_doctor.py`: give `_project` a `suite_model: str | None = None` parameter that writes `    source_model: …` under `alpha`. `test_a_suite_on_its_own_model_is_ok`: `suite_model="gpt-5.4-mini"`, cases recorded on `gpt-5.4-mini`, limits set → the row is `ok`. `test_a_suite_off_its_own_model_names_the_suite_key`: `suite_model="gpt-5.4-mini"`, cases on `claude-sonnet-5` → `warn`, detail contains `check suites.alpha.source_model`.
  - `test_compare_command.py`: `test_freshness_measures_against_the_suites_own_source_model` — the over-cap project with `greet` carrying `source_model: gemini-2.5-pro` and cases recorded on `gemini-2.5-pro`; output has no `no case recorded on`.
- [x] **Step 2: Watch them fail.**
- [x] **Step 3: Implement.** `suite_freshness` takes the key and builds the two `no_source_model_case` messages. `doctor` passes `cfg.models_for(name)`'s `source` / `source_key`. `_freshness_lines` takes a `SuiteModels` instead of `source_model: str | None`; `compare` passes `cfg.models_for(selected_suite)` — the freshness lines already key on the selected suite, and that stays — and the comment above the call becomes "Staleness is measured against the suite's configured source model, as doctor and sync do; --from only picks what this run calls."
- [x] **Step 4: Green.** `test_no_case_on_the_source_model_is_its_own_finding` stays untouched (substring).
- [x] **Step 5: Commit** — `feat(cli): doctor and compare check suite freshness against the suite's own source model`

---

### Task 6: Judge family per suite — `doctor` and `validate`

**Files:**
- Modify: `src/evalshift_cli/models/family.py`, `src/evalshift_cli/cli/commands/doctor.py` (`_judge_family_checks`), `src/evalshift_cli/cli/commands/validate.py` (`_judge_family_overlaps`)
- Test: the file that already tests `judge_family_overlaps` (`grep -rl judge_family_overlaps tests/unit`), `tests/unit/test_doctor.py` (`TestJudgeFamilyCheck`)

**Interfaces:**
- `JudgeFamilyOverlap` gains `suite: str | None = None`.
- `configured_judge_overlaps(cfg: EvalShiftConfig) -> list[JudgeFamilyOverlap]`.

- [x] **Step 1: Failing tests.**
  - `configured_judge_overlaps` on a config whose top-level pair is Anthropic→Anthropic with a Gemini judge, and a suite `router` on `gemini-2.5-flash` → `gemini-2.5-pro`: one overlap, `suite == "router"`, `roles == ("source", "target")`.
  - Same judge overlapping at the top level *and* for a suite that inherits the pair → reported once, `suite is None`.
  - A suite whose pair is incomplete (no target anywhere) contributes nothing.
  - `describe_overlap` of a suite overlap starts with `suite router: `.
  - `doctor`: extend `_write_judge_config` with a `suites: str = ""` YAML tail; a third-family judge at the top level plus a suite on the judge's family → one `warn` row whose detail starts `suite router: `.
- [x] **Step 2: Watch them fail.**
- [x] **Step 3: Implement.** `configured_judge_overlaps` walks `(None, *cfg.suites)`; for each, `models = cfg.models_for(name)`, skip when either half is `None`, `judges = [j.judge_model for j in cfg.evaluators_for(name).llm_judge]`, run `judge_family_overlaps`, drop any `(judge_model, roles)` already reported, tag the rest with `suite=name` (never for `None`). `doctor` and `validate` call it instead of reading `cfg.defaults`. Doctor's early return becomes: no judges configured, or no entry in the walk has a complete pair → `[]`. The "N judge models from a third family" `ok` row is unchanged.
- [x] **Step 4: Green.**
- [x] **Step 5: Commit** — `feat(cli): judge-family check covers each suite's own model pair`

---

### Task 7: Hosted bundle — hash the resolved pair

**Files:**
- Modify: `src/evalshift_cli/hosted/bundle.py` (`_evaluator_config_snapshot` and its one call)
- Test: `tests/unit/test_bundle_shape.py` (new class beside `TestBundleResolvesPerSuiteEvaluators`, same `_bundle` idiom)

- [x] **Step 1: Failing tests** — `TestBundleResolvesPerSuiteModels`, config = a `defaults` pair plus `suites.main_chat` with `target_model: gpt-5.6-luna`:
  - `test_snapshot_defaults_carry_the_suites_pair`: `bundle["evaluator_config"]["defaults"]["target_model"] == "gpt-5.6-luna"`, `source_model` is the default.
  - `test_a_suite_pair_moves_the_hash`: the hash for `suite_name="main_chat"` differs from the hash of the same config with the `target_model` line removed.
  - `test_a_raw_suite_path_run_hashes_the_defaults_pair`: `suite_name=None` → snapshot `defaults` equals the configured `defaults`.
  - `test_a_suite_key_equal_to_the_default_does_not_move_the_hash`: suite `target_model` set to the default's value → same hash as without the key.
- [x] **Step 2: Watch them fail.**
- [x] **Step 3: Implement.** `_evaluator_config_snapshot(cfg, evaluators, models: SuiteModels)`: copy `dumped["defaults"]` and overwrite its `source_model` / `target_model` with `models.source` / `models.target`; caller passes `cfg.models_for(state.suite_name)`. Extend the docstring: the pair is resolved for the same reason the evaluators are. No key added, none removed.
- [x] **Step 4: Green** — including the three pinned-hash tests, untouched.
- [x] **Step 5: Commit** — `feat(hosted): eval_config_hash covers the suite's configured model pair`

---

### Task 8: Docs and changelog

- [x] `docs/configuration.md`: new "### Per-suite models" directly after "### Per-suite `evaluators`" (the YAML from spec §1, per-field inheritance, precedence, `null` = inherit, the non-migrating-suite caveat, and that the pair is resolved by `--suite-name` — the same rule as per-suite evaluators); "### `managed`" — add `source_model` / `target_model` to the carried-forward exception beside `trace_invariants`; the `defaults` table rows; "Bounded suites" and its Guardrail paragraph — "the suite's source model" and both new warning texts.
- [x] `DOCS.md` and `llms-full.txt` (kept in step): the config table's `suites` row, the bounded-suites paragraph, the `capture sync` step 9 text, and the `doctor` / `compare` / `capture sync` command references.
- [x] `docs/getting-started.md` (the bounded-suites sentence near line 151; the "loop over suites" passage — each suite runs on its own pair).
- [x] `docs/github-action.md`: matrix jobs select by `suite-name`, so each picks up its suite's pair; requires a CLI with this change. No new action input.
- [x] `docs/hosted.md`: `eval_config_hash` covers the suite-resolved pair (spec §5).
- [x] `src/evalshift_cli/cli/commands/_agents.py` (`EVALSHIFT.md` template): in "Let commands own `evalshift.yaml`'s `suites:` block", add that `source_model` / `target_model` on a suite are hand-written and kept by sync. Update any test that pins the template.
- [x] `CHANGELOG.md` under `## [Unreleased]`: **Added** per-suite models; **Changed** `eval_config_hash` for suites that set a model key, and the reworded warnings. Say in the entry that a bare run on a one-suite project needs `--suite-name` to pick the suite's pair up.
- [x] Commit — `docs: per-suite source and target models`

---

### Task 9: Verify end to end, then review

- [x] `make ci` and `pre-commit run --all-files`; paste the output.
- [x] By hand in a scratch project: two captured suites on two models, `capture sync`, add `source_model` / `target_model` to one entry, `capture sync` again (keys still there, no guardrail warning), `evalshift doctor`, `evalshift compare --suite-name <each>` — confirm each `state.json` records its own pair.
- [x] `git add -f` the spec and this plan; commit `docs: spec and plan for per-suite models`.
- [x] Request code review against **Review Focus**. Findings applied: judge overlaps name every suite they are specific to and never a suite for an inherited arm; `doctor`'s ok count covers compared judges only; an unknown `--suite-name` is not offered as a place to set models; `capture sync` resolves through `models_for`; the changelog notes the resume `config_hash`; doc corrections; tests for `validate`, bare `compare`, markup in names and an explicit `null`. ES-97 filed for the pre-existing region bug.

## As committed

The per-task commits above were grouped by file, because Tasks 2–6 change the same
modules and each commit should pass on its own: `feat(config)` (Task 1), `feat(cli)`
capture sync (Tasks 3–4), `feat(cli)` run / compare / doctor / validate (Tasks 2, 5, 6),
`feat(hosted)` (Task 7), `docs:` (Task 8), and the spec and this plan (Task 9).

## Out of scope

- Epic ES-93: ES-94 (auto-selected suite name), ES-95 (stray capture and the sync guardrail), ES-96 (warning without capture limits), ES-97 (an unparsable managed region is silently rewritten; found in code review). Fixed later, separately.
- A "not migrating" marker for a suite, and skipping it in the CI matrix.
- Per-round models inside one captured turn.
- `capture sync` writing `source_model` itself from what the captures recorded.
- `from` / `to` inputs on `evalshift-action`.
- `evalshift-server/BUNDLE_SPEC.md` wording, the hosted UI check, and the action's default `evalshift-version` bump (spec "Follow-ups outside this repo").
- `init` scaffold changes: a fresh project has one pair, and the warnings now lead to the suite key.
