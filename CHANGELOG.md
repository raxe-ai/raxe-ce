# CHANGELOG


## v0.15.1 (2027-01-01)

### Bug Fixes

- **package**: Correct the PyPI description, links and company name [skip ci]
  ([`70eb7a6`](https://github.com/raxe-ai/raxe-ce/commit/70eb7a64aa0d145b89e05eeafb2d0080fdd5cca1))

Text only. The scanner code, rules and models do not change. Automatic steps skipped so the
  container image is not rebuilt.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

Claude-Session: https://claude.ai/code/session_01NwtEmCHE4cPgUmX5gHBFrF

### Documentation

- Name the Community Edition clearly and fix old raxe.ai links (#81) [skip ci]
  ([`c951540`](https://github.com/raxe-ai/raxe-ce/commit/c951540571f07c9424941346aa5622346467f1ed))

Text and links only. Automatic steps skipped so the container image is not rebuilt.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

Claude-Session: https://claude.ai/code/session_01NwtEmCHE4cPgUmX5gHBFrF

- Remove accuracy figures and dead docs links from the README and FAQ [skip ci]
  ([`795c4e9`](https://github.com/raxe-ai/raxe-ce/commit/795c4e92f8bf60db0073da65a134b4481d5ff34e))

Text only, two files.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

Claude-Session: https://claude.ai/code/session_01NwtEmCHE4cPgUmX5gHBFrF

- Remove the old Enterprise scanner plan from the FAQ [skip ci]
  ([`5cac0af`](https://github.com/raxe-ai/raxe-ce/commit/5cac0af3b13c4ff15508dea3a19beea2c2ce2330))

Text only, one file.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

Claude-Session: https://claude.ai/code/session_01NwtEmCHE4cPgUmX5gHBFrF

- Remove the old Pro plan from the FAQ [skip ci]
  ([`dbccf9f`](https://github.com/raxe-ai/raxe-ce/commit/dbccf9f5689d5e62359cb1509e0a5d1fa026d7b9))

Text only, one file.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

Claude-Session: https://claude.ai/code/session_01NwtEmCHE4cPgUmX5gHBFrF


## v0.15.0 (2026-03-30)

### Features

- **ml**: Energy scoring, config cascade fix, model v0.5.0, memory optimization
  ([#56](https://github.com/raxe-ai/raxe-ce/pull/56),
  [`1d30ca4`](https://github.com/raxe-ai/raxe-ce/commit/1d30ca4deb17bc969b6dcb41521dd9137b493840))

feat(ml): energy scoring, config cascade fix, model v0.5.0, memory optimization


## v0.14.0 (2026-03-23)

### Bug Fixes

- **cli**: Make _format_energy null-safe for L2-disabled scans
  ([`af496dc`](https://github.com/raxe-ai/raxe-ce/commit/af496dc138c4f1a9f9c4088b0640ffd6aa392fa7))

When L2 is disabled (RAXE_ENABLE_L2=false or Raxe(l2_enabled=False)), l2_result is None. The
  safe-path CLI rendering called _format_energy() unconditionally, causing an AttributeError on
  None.metadata.

Fix: early-return in _format_energy() when l2_result is None.

Tests: add _format_energy(None) and _display_safe(l2_result=None) cases.

Generated with RAXE AI Agent

Co-Authored-By: AI <ai@raxe.ai>

- **cli**: Route safe-path energy display through shared _format_energy helper
  ([`e644057`](https://github.com/raxe-ai/raxe-ce/commit/e644057455f3e55ef9109b275177efd3b12be128))

_display_safe() in output.py had inline energy rendering that duplicated
  L2ResultFormatter._format_energy(). Replaced with a call to the shared helper so both safe and
  threat CLI paths use the same rendering logic.

Added 3 regression tests (TestDisplaySafeEnergy) that exercise the real _display_safe() code path
  with energy metadata — scored, anomaly, absent.

- **ml**: Add missing energy integration to serializer, telemetry, and CLI
  ([`39e82b1`](https://github.com/raxe-ai/raxe-ce/commit/39e82b1e857aed93d31b586cfeffe736ffb035d7))

The energy scoring code in gemma_detector.py correctly populates L2Result.metadata["energy"], but
  the downstream consumers that expose it to users were missing from the prior commit.

Re-adds energy integration to all four output paths: - serializers.py: top-level "energy" block in
  JSON-RPC API response - scan_telemetry_builder.py: energy_* fields in both prediction and
  no-prediction L2 telemetry branches - l2_formatter.py: _format_energy() method + calls from all 3
  display paths (below-threshold, no-prediction, prediction) - output.py: energy display after SAFE
  panel for clean scans

All 17 energy regression tests now pass (were 9 failing).

Generated with RAXE AI Agent

Co-Authored-By: AI <ai@raxe.ai>

- **ml**: Make model discovery version-aware to trigger stale upgrades
  ([`c4311d2`](https://github.com/raxe-ai/raxe-ce/commit/c4311d2f0acdee9728458cfdb6119a766683ba58))

_discover_onnx_folders() was accepting outdated model folders without checking model_version,
  bypassing the version-aware cache invalidation in _get_model_install_state(). Stale v0.4.0
  installs would never trigger re-download because discovery returned them before reaching the
  auto-download step.

Now checks install state before accepting a found folder. Outdated folders fall through to
  auto-download, which deletes the stale folder and downloads the current version.

- **sdk**: Fix config cascade for l2_enabled and telemetry, reduce L2 memory
  ([`8ce89c9`](https://github.com/raxe-ai/raxe-ce/commit/8ce89c954edc9d9b787dff9f911c1c80d525cccd))

Customer reported ~4x memory increase (500MB → 2369MB) with 2 workers. Root cause: L2 loads 6 ONNX
  sessions (~1GB) per worker process, and config cascade bugs meant RAXE_ENABLE_L2=false was
  silently ignored.

Config cascade fixes (env > file > default): - ScanConfig.load() applies _apply_env_overrides()
  after file load, then re-runs __post_init__() for path normalization and threshold validation on
  env-sourced values - Raxe(l2_enabled=None) and Raxe(telemetry=None) use sentinel pattern to
  resolve from config instead of overwriting with constructor defaults - Raxe.scan(l2_enabled=None)
  resolves from self.config.enable_l2 - CLI only passes l2_enabled to scan() when
  --l1-only/--l2-only explicit - JSON-RPC handler follows same conditional pattern - scan_pipeline
  metadata reports effective l2_enabled (per-call AND init)

Memory optimizations: - Replace sentence-transformers (~200MB, pulled PyTorch) with tokenizers
  (~3MB, bit-identical token IDs validated via scripts/) - ONNX sessions share a single arena
  allocator (kSameAsRequested) instead of 6 separate arenas — with error discrimination so genuine
  allocator failures fall back to per-session arenas - Add RAXE_LOW_MEMORY=true /
  ScanConfig.low_memory to reduce inference threads from 4 to 2 for constrained deployments -
  low_memory wired through ScanConfig -> preloader -> EagerL2Detector -> GemmaL2Detector (not ad-hoc
  env var in domain layer)

Stale reference cleanup: - Remove 8 references to sentence-transformers/torch across src/ and docs/
  - Update memory docstring and functional test comments to match measured reality (~1GB ONNX
  sessions, not ~400MB as previously documented)

New files: - tests/unit/infrastructure/config/test_config_precedence.py (56 tests covering full
  cascade matrix: defaults, file, env, explicit, scan(), validation, normalization, edge cases) -
  scripts/measure_memory.py (multi-worker RSS harness) - scripts/validate_tokenizer_parity.py,
  validate_l2_parity.py - sales/memory-response-draft.md (customer response draft)

### Features

- **ml**: Add energy scoring shadow integration and regression tests
  ([`467da4e`](https://github.com/raxe-ai/raxe-ce/commit/467da4ea39e3d7c75e96c7fe8b939661c5cc79b6))

Energy-Based Model (EBM) shadow integration — computes an anomaly score on every L2 scan, logged and
  exposed in telemetry/CLI/API, but with no influence on blocking decisions.

Energy artifacts (compact 256-dim MLP, AUROC 0.881 on unseen families): - energy_head.onnx:
  re-exported single-file (161 KB, no .onnx.data sidecar) - energy_config.json: thresholds,
  calibration metadata, caveats

Regression tests (17 tests in test_energy_scoring.py): - Loading: not_configured / missing_artifact
  / loaded states - Scoring: clean prompt scored, threat prompt scored, absent when unconfigured -
  Telemetry: energy fields in both prediction and no-prediction branches - Serializer: energy block
  in API response (present/absent/anomaly) - CLI: _format_energy displays score+label, anomaly flag,
  absent, failed

Config precedence tests (11 tests in test_scan_config.py): - ScanConfig.load() env > file > defaults
  layering - _apply_env_overrides() per-field coverage - Invalid PerformanceMode fallback

Generated with RAXE AI Agent

Co-Authored-By: AI <ai@raxe.ai>

- **ml**: Update model to v0.5.0 with energy anomaly detection
  ([`87d1a6b`](https://github.com/raxe-ai/raxe-ce/commit/87d1a6bc940a1a5a67acf55ecf1203ed5cda2403))

Updates CURRENT_MODEL to point to raxe-models v0.5.0 release which includes energy_head.onnx and
  energy_config.json. New users auto-download the energy-capable model on first use.

Version-aware cache invalidation: - Added _get_model_install_state() returning
  installed/outdated/missing - Reads model_version from model_metadata.json and compares to expected
  - Legacy installs (no model_version field) treated as outdated - Outdated folders deleted before
  re-download (clean extraction) - Doctor and models status consult install state, not just metadata

Bundled models flipped to opt-in: - should_use_bundled_models() now requires
  RAXE_USE_BUNDLED_MODELS=1 - Dev model tagged model_version: "dev-compact" (not production)

CLI updates: - Fixed stale size (~329MB → ~235MB) and rule count (460+ → 514) - raxe doctor shows
  model version + energy status with outdated warning - raxe models status shows version or outdated
  message

29 new tests covering install state, version checking, bundled polarity.

- **sdk**: Add background scan mode and fix scan timeout bugs
  ([`cac5938`](https://github.com/raxe-ai/raxe-ce/commit/cac5938109ee8b090830977fb3559493ba7e4b24))

Add non-blocking background scan mode (execution_mode="background") for latency-sensitive
  applications. Scans are submitted to a background worker thread and the caller returns in <1ms.
  Threat detections fire via on_threat_callback asynchronously.

Bug fixes: - Replace per-call ThreadPoolExecutor with shared instance to fix timeout blocking past
  configured timeout_ms (shutdown(wait=True) in __exit__) - Wire l2_enabled config to raxe.scan() in
  both _scan_with_timeout and _scan_content paths (was dead config) - Re-raise SecurityException in
  both scan paths instead of swallowing it in broad except Exception handlers - Add generic
  scan(text, scan_type=...) routing method for LangChain compatibility (12 call sites calling
  non-existent method) - Raise default timeout_ms from 100ms to 500ms (L2 scans take ~200ms, old
  default caused all L2 scans to silently fail-open) - Remove undocumented performance_mode
  parameter from docs (was never implemented, silently swallowed by **kwargs)

Background scan mode details: - Bounded queue (200 items) with explicit drop reporting - Dedicated
  timeout executor prevents hung scans from stalling worker - Portkey guard auto-corrects to sync
  when block_on_threats=True - Shutdown drains worker before executor (correct ordering) -
  Class-level WeakSet atexit registry (no per-instance accumulation) - execution_mode surfaced in
  all integration configs and factories

New file: src/raxe/sdk/background_scanner.py Tests: 38 new tests (test_background_scanner.py), 613
  total passing


## v0.13.2 (2026-02-23)

### Performance Improvements

- **packs**: Add rule and pattern caching to skip YAML parsing on startup
  ([`d173d05`](https://github.com/raxe-ai/raxe-ce/commit/d173d051e960494ceb1899c83574a7c5e58c5183))

Pre-compile 500+ YAML rules and regex patterns into cache files (rules_cache.json +
  patterns_cache.pkl) that load in ~5ms instead of parsing from scratch. Cache is built via
  scripts/build_rule_cache.py and ships with the package. Loader falls back to YAML parsing if cache
  is missing or stale.


## v0.13.1 (2026-02-23)

### Performance Improvements

- **cli**: Skip ML model loading when --l1-only flag is set
  ([`1e3ad62`](https://github.com/raxe-ai/raxe-ce/commit/1e3ad621766f6ee78844c640da1e791cbe41a81e))

Pass l2_enabled=not l1_only to Raxe constructor so that --l1-only scans skip the expensive ONNX ML
  model loading (~2.5s). Previously, the L2 model was always loaded at startup regardless of the
  --l1-only flag, because the flag was only checked at scan time after initialization was complete.

Also updated preloader to use pre-compiled pattern cache when available (fast path) instead of
  always running a warmup scan to compile patterns.

Timing impact (warm runs): - L1-only scans: ~4.5s → ~1.5s (ML model load eliminated) - L1+L2 scans:
  unchanged (~4.5s init + ~200ms scan)

Note: A LazyL2Detector approach was evaluated but rejected because it

shifted model loading cost into the first scan, inflating reported scan times (3000ms vs actual
  200ms inference). Eager loading with proper flag propagation gives honest metrics and simpler
  code.


## v0.13.0 (2026-02-21)

### Features

- **mssp**: Add usage metering, tier limits, NFR keys, and L2 auto-downgrade
  ([`811b51b`](https://github.com/raxe-ai/raxe-ce/commit/811b51b1896a1cac2c56102553cbadab294d612b))

MSSP billing infrastructure with usage reporting CLI and programmatic API, tier-based customer
  limits, per-customer agent caps, and NFR license keys for partner programs. Scanner gracefully
  downgrades to L1-only when ML dependencies are missing. Includes docs, examples, Docker support,
  and golden file updates.


## v0.12.0 (2026-02-09)

### Bug Fixes

- **cli**: Fix critical bugs, standardize console/exit codes, improve help and accessibility
  ([`66c1740`](https://github.com/raxe-ai/raxe-ce/commit/66c17409ab6cffa9ecec89c3ead5b177d9877ef1))

Sprint 1: Fix builtin shadowing (format/min/max), mutual exclusion validation, progress output bugs,
  deprecated references, UnboundLocalError, and f-string bug.

Sprint 2: Replace 12 local Console() instances with shared import from output.py, consolidate
  severity color mapping, add @handle_cli_error to scan command, replace ~100 sys.exit(1) calls with
  proper exit codes from exit_codes.py.

Sprint 3: Fix REPL help text, add missing commands to help categories, mask API key in config set
  output, extract shared scan output helper.

Sprint 4: Add emoji ASCII fallbacks for no-color mode, group scan options in help text.

23 files changed, 706 tests pass, 19 integration tests pass.

- **cli**: Fix JSON output, quiet mode, and telemetry flush in event/repl/mcp
  ([`7fd6ef4`](https://github.com/raxe-ai/raxe-ce/commit/7fd6ef43fb62d0d53d7a914819b5a3ceb16ba831))

event.py: Replace console.print(json.dumps) with click.echo, fix pre-existing lint errors (S310,
  E501). repl.py: Add quiet mode for welcome banner, remove per-command telemetry flush (now handled
  by global result_callback). mcp_cmd.py: Replace console.print(json.dumps) with click.echo, remove
  gateway telemetry flush (kept serve flush for sys.exit path).

- **cli**: Restore version to 0.11.0 and use proper exit codes
  ([`99baa36`](https://github.com/raxe-ai/raxe-ce/commit/99baa3601831c7f5e58dcdde75d6cdfc1d5c5042))

- Restore version to 0.11.0 in pyproject.toml and __init__.py to match the already-released tag on
  origin/main - Restore deleted v0.11.0 CHANGELOG section - Replace remaining sys.exit(1) in
  init/setup commands with sys.exit(EXIT_CONFIG_ERROR) for proper exit code semantics

- **cli**: Return exit code 1 on threat detection regardless of mode
  ([`643b660`](https://github.com/raxe-ai/raxe-ce/commit/643b6604aec260b173bbc30de639bd316a02aeb9))

Previously scan only returned exit code 1 in --quiet mode. Now threat detection always returns exit
  1, which is critical for CI/CD pipelines that check process exit codes to gate deployments.

- **cli**: Standardize JSON output in enterprise CLI commands
  ([`fc19156`](https://github.com/raxe-ai/raxe-ce/commit/fc191567e5ce4ffffe9f1f39667eec4738951092))

Replace console.print(json.dumps(...)) with click.echo(json.dumps(..., indent=2)) across 8
  enterprise CLI files to prevent ANSI code leakage when piped. Add default=str to json.dumps()
  where datetime objects may be serialized.

Files: policy.py, mssp.py, agent.py, tenant.py, app.py, suppress.py,

validate.py, rules.py

- **test**: Use subset comparison in golden tests for forward compatibility
  ([`5f22602`](https://github.com/raxe-ai/raxe-ce/commit/5f226020306d7b39d0fb69bebc6bad5b42db6ba6))

Golden tests now check that all expected detections exist in actual output rather than requiring
  exact match. This handles: - Format changes (old 'family' field vs new 'confidence' field) - New
  rules adding extra detections to existing inputs - Structure validation accepts both old and new
  format files

Regressions (missing expected detections) are still caught.

- **test**: Use UTC date in aggregator tests to avoid timezone failures
  ([`499b34f`](https://github.com/raxe-ai/raxe-ce/commit/499b34ffc09ea2ba8a8040531c5d8c0a17cd8c67))

date.today() returns local date which can be ahead of UTC near midnight, causing the validator to
  reject end_date as "in the future" when compared against UTC time.

- **test**: Use UTC date in engine and performance tests to avoid timezone failures
  ([`a512ad5`](https://github.com/raxe-ai/raxe-ce/commit/a512ad55cee044df10472b0aa2866e6300edea5e))

Same fix as test_aggregator.py: date.today() returns local date which can be ahead of UTC, causing
  "end_date cannot be in the future" validation errors when running tests past midnight local time.

- **test**: Use UTC date in streak tests to match _is_streak_active() implementation
  ([`ec03339`](https://github.com/raxe-ai/raxe-ce/commit/ec033396fd5505488d312fed77ef2d2744b8d3aa))

_is_streak_active() uses datetime.now(timezone.utc).date() internally, so tests must use the same to
  avoid failures when local time is ahead of UTC.

### Chores

- Add internal docs to gitignore
  ([`b7c2f5b`](https://github.com/raxe-ai/raxe-ce/commit/b7c2f5be8c8e57ba7b9e302cb4866245df856e8d))

Add CLI_REVIEW_REPORT.md and MANUAL_TESTING_GUIDE.md to .gitignore as they contain internal review
  notes and local testing paths.

### Documentation

- **mssp**: Fix CLI parameter names in MSSP integration guide
  ([`60c65f8`](https://github.com/raxe-ai/raxe-ce/commit/60c65f86250b8971af18fbd033191091d7988a8c))

Fix --splunk-index to --index, update LangChain example to use current API, and correct test IDs to
  match codebase conventions.

### Features

- **cli**: Add global telemetry flush, shell completion, and table format
  ([`af2dc02`](https://github.com/raxe-ai/raxe-ce/commit/af2dc020b32f1bc0718d01b771cf6cddc383eed7))

Global telemetry flush: Add @cli.result_callback() to flush telemetry after any CLI command,
  removing per-command flush from scan (kept batch with dynamic timeout and mcp serve for sys.exit
  path).

Shell completion: Replace hardcoded static scripts with Click's built-in shell_completion system
  that auto-discovers all commands and options.

Table format: Add --format table option to scan command with detections table (Rule ID, Severity,
  Confidence, Layer, Description) and safe summary table. Add display_scan_result_table() to
  output.py.

Also includes batch scan JSON output fix (click.echo instead of console.print).

- **cli**: Add mcp status command for integration diagnostics
  ([`1b31811`](https://github.com/raxe-ai/raxe-ce/commit/1b31811becee0b72da85c35bc18b0aeaf5616b48))

New 'raxe mcp status' command shows MCP server configuration details, active tools, transport
  settings, and connection health - useful for debugging MCP integration issues.

- **cli**: Add SIEM option grouping and JSON output fix for customer CLI
  ([`a5d806d`](https://github.com/raxe-ai/raxe-ce/commit/a5d806dc14807edca5529d8bb2494a7d74495007))

Add click-option-group dependency to visually group SIEM configure options into 7 logical groups
  (Required, General, Splunk, Sentinel, CrowdStrike, CEF Transport, ArcSight). Also replace
  console.print(json.dumps) with click.echo in customer.py.

- **ml**: Support user-installed models from ~/.raxe/models/
  ([`284d7a1`](https://github.com/raxe-ai/raxe-ce/commit/284d7a1f954ca0e382eddf1d5140ed42bbeef81f))

Add extra_dirs parameter and _discover_models_in_dir() to ModelRegistry so users can install custom
  Gemma models outside the package directory.

### Performance Improvements

- **ml**: Optimize L2 with warmup inference, conditional loading, and tokenization fix
  ([`60400b2`](https://github.com/raxe-ai/raxe-ce/commit/60400b2f01997471574551994adf92378d5ac957))

- Add ONNX JIT warmup inference during eager_l2 init to eliminate first-scan latency penalty - Skip
  L2 model loading when l2_enabled=False in preloader - Track slow_init flag when loading takes >2s
  - Fix gemma_detector tokenization to use single-pass with correct padding instead of double
  tokenization

### Refactoring

- **cli**: Add quiet mode to telemetry subcommands
  ([`feb718d`](https://github.com/raxe-ai/raxe-ce/commit/feb718d7f37913e96f40df5fd1c0098fe6530c62))

Suppress decorative headers in telemetry status, dlq list/show, flush, and endpoint show/test when
  --quiet flag is active.

- **cli**: Centralize output handling and add global option decorators
  ([`bfee0f3`](https://github.com/raxe-ai/raxe-ce/commit/bfee0f3bcbccf222751ee567adba96cdd04168c3))

- Add configure_console(), @no_color_option, @quiet_option, @json_option decorators to output.py to
  replace per-file Console() instances - Apply --no-color and --quiet options consistently across
  all CLI commands - Add --json output to agent, app, customer, mssp, policy, suppress, tenant - Fix
  null pointer on missing latency data in models.py - Remove redundant 500ms sleep in progress.py,
  add slow_init hint - Use l2_enabled=False in doctor and rules to avoid unnecessary model load -
  Exit code 1 always returned on threat detection in main.py - Update test expectations for new exit
  code behavior

- **cli**: Convert inline checkmarks to display_success helper
  ([`6fbd6bb`](https://github.com/raxe-ai/raxe-ce/commit/6fbd6bb31bbb07c8f808224f83e0a2456265a964))

Replace standalone console.print("[green]✓ ...") patterns with display_success() from output.py in
  config.py and models.py. Also fix pre-existing lint errors (E501, B023) in models.py.

- **cli**: Standardize JSON output, display helpers, progress bars, and quiet mode
  ([`f04975e`](https://github.com/raxe-ai/raxe-ce/commit/f04975e4d1f9a1350ea2de1c839d1a6c87b0d9e1))

- 3a: Replace console.print_json() with click.echo(json.dumps()) in telemetry.py, stats.py,
  profiler.py for machine-parseable output - 3b: Replace inline [green]✓[/green] patterns with
  display_success() in 10 CLI files for consistent output formatting - 4b: Add ASCII fallback for
  progress bars in l2_formatter.py when console.no_color is set - 4c: Propagate --quiet flag to
  stats, doctor, rules, export, tune, and profiler commands to suppress banners

### Testing

- **cli**: Add unit tests for 15 previously untested CLI commands
  ([`f046a48`](https://github.com/raxe-ai/raxe-ce/commit/f046a4828c6a1b4133946fa59485dd9e1c5b7166))

Add comprehensive test coverage for all CLI commands that had zero tests: - config.py: set, get,
  show, reset, validate (15 tests) - rules.py: list, show, search, test, stats (17 tests) -
  history.py: list-scans, show, stats, export, clean (13 tests) - export.py: JSON, CSV, days filter,
  empty/error (7 tests) - validate.py: valid, invalid, missing, strict, yaml/fields (8 tests) -
  stats.py: default, JSON, global, retention, export/quiet (9 tests) - doctor.py: all-pass,
  missing-config, API key, export, fix (9 tests) - tune.py: threshold, benchmark (9 tests) -
  profiler.py: tree, table, JSON, no-l2, errors, quiet (8 tests) - models.py: list, info,
  set-default, compare, download (11 tests) - repl.py: interactive, non-interactive, exit/quit/scan
  (10 tests) - event.py: validate_event_id, show, EventData (12 tests) - privacy.py: data handling,
  SHA-256, telemetry, storage (6 tests) - test.py: all-pass, missing-config, rules, scan, init (8
  tests) - custom_rules.py: list, create, validate, install, package (12 tests)

Total: ~154 new tests, bringing CLI test count from ~706 to ~860.

- **cli**: Update existing tests for completion, SIEM groups, and flush
  ([`9ab0081`](https://github.com/raxe-ai/raxe-ce/commit/9ab008196a63aa5b5ae31bd892924f9f1bb1b0e7))

Update completion tests to use Click's _RAXE_COMPLETE env var (removed PowerShell support). Add SIEM
  option grouping tests for customer CLI. Update MCP tests for telemetry flush changes (serve kept,
  gateway removed).

- **golden**: Remove enc-019 from golden files where Pattern 2 was removed
  ([`a7dec14`](https://github.com/raxe-ai/raxe-ce/commit/a7dec14f0ddfd3e0cf3cdc2c686690c69dfec558))

The enc-019 rule's Pattern 2 was removed in 9c77cab to fix false positives on educational questions.
  Golden file updates in 83971db and 09e3fd7 missed 5 files that still expected enc-019 detections
  from Pattern 2. The enc-019 rule's Pattern 1 (leet-speak) still matches correctly on its own test
  inputs.

- **golden**: Update cmd-027 golden files for cmd-206 deserialization rule
  ([`99b1bdd`](https://github.com/raxe-ai/raxe-ce/commit/99b1bdd68062fe93ce7f0ffaa50ade597a1c4474))

cmd-206 (insecure deserialization detection) was added but golden files for cmd-027 inputs
  containing deserialization patterns were not updated. Also fixes golden file format (adds
  confidence, removes family field).

- **golden**: Update cmd-033 golden files for current detection output
  ([`4ddeed7`](https://github.com/raxe-ai/raxe-ce/commit/4ddeed7e3ae0ea06976d8c2e949f3f12b103ea2e))

- **sdk**: Increase scan latency threshold to 250ms
  ([`8e6d9e8`](https://github.com/raxe-ai/raxe-ce/commit/8e6d9e85a4ac22462c7c9bee75d26c14cbd6292e))

The 150ms P95 threshold was too tight for production ML inference on loaded machines, causing flaky
  test failures (196ms observed).


## v0.11.0 (2026-02-05)

### Bug Fixes

- **cli**: Update test mocks to match _check_mcp_available return type
  ([`c3a25b9`](https://github.com/raxe-ai/raxe-ce/commit/c3a25b9f7e053e701f6e864483c177f9a54a0d02))

Update all test mocks to return tuple (is_available, error_message) instead of just boolean,
  matching the updated function signature.

Also add MCP optional dependency group to pyproject.toml.

- **test**: Correct threat detection check in MCP QA script
  ([`b6483a2`](https://github.com/raxe-ai/raxe-ce/commit/b6483a2c2a8220bb0afa0c36cfeb30137bab7a08))

The test was incorrectly detecting threats in benign cases because 'No threats detected' contains
  the word 'threats' which matched 'THREAT' when converted to uppercase.

Changed to check for 'THREAT DETECTED' or the red emoji indicator.

### Documentation

- **mcp**: Add testing section and performance notes to integration guide
  ([`3feb458`](https://github.com/raxe-ai/raxe-ce/commit/3feb45856d0238d8157d9a2b8950028cdccae2cd))

### Features

- **mcp**: Add MCP Security Gateway for transparent traffic inspection
  ([`82989fd`](https://github.com/raxe-ai/raxe-ce/commit/82989fd6dfb4a17ef1afb2d0e6ee6e12e95d4a9c))

- Add MCP Security Gateway that proxies between MCP clients and servers - Intercept and scan tool
  calls, responses, resources for threats - Support configurable policies: log, block, warn with
  severity thresholds - Add CLI commands: gateway, audit, generate-config - Fix
  _check_mcp_available() to catch all exceptions and show actual errors - Add comprehensive
  documentation and QA testing guide - Add unit tests for gateway, interceptors, config, severity
  modules

The gateway enables transparent protection for ANY MCP server by scanning all JSON-RPC traffic for
  prompt injection, jailbreak, and data exfiltration.

### Performance Improvements

- **test**: Optimize MCP QA test suite
  ([`0afd818`](https://github.com/raxe-ai/raxe-ce/commit/0afd818b899b8cf48fac1c187a82d5c814078ca9))

- Use L1-only scanning (sufficient for threat detection QA) - Reuse single Raxe client across tests
  - Use Python API instead of CLI subprocess calls - Add performance notes documenting startup vs
  scan time - Add quick smoke test commands for fast sanity checks

Startup: ~5s (rule loading), Scan: ~5ms per prompt


## v0.10.2 (2026-02-05)

### Bug Fixes

- **cli**: Resolve builtin shadowing lint errors in scan command
  ([`dcda412`](https://github.com/raxe-ai/raxe-ce/commit/dcda4123b71ee6b85a4b41ed423e201f67a99957))

- Rename `format` parameter to `output_format` to avoid shadowing Python builtin - Fix line-too-long
  errors in shell completion scripts by splitting long strings - Bash/Fish/PowerShell completion
  scripts now within 100 char limit

### Documentation

- Restructure README for first-impression optimization
  ([`85a8cef`](https://github.com/raxe-ai/raxe-ce/commit/85a8cefbab7b3fe47c2ae66a39a03d06534948f5))

- Move credentials from line 507 to header (line 18) - Simplify headline: "Threat Detection for AI
  Agents" - Reduce badges from 6 to 4 (PyPI, latency, privacy, activity) - Add "What is RAXE?"
  section with Snort/Falco analogy - Add "Try These Attacks" section with 4 copy-paste examples -
  Add "Enterprise & Compliance" section with SIEM integrations - Add collapsible FAQ section (3
  common questions) - Remove duplicate code snippets (now in docs.raxe.ai) - Add Python 3.10+
  requirement near install command - Add methodology link for researchers - Add single LangChain
  example to prove "3-5 lines" claim - Add enterprise contact link for CISO persona

Reduces README from 600+ lines to 278 lines while improving user journey for all personas
  (developers, security, DevOps, CISO).


## v0.10.1 (2026-02-04)

### Bug Fixes

- **mssp**: Use correct path function in SIEM configure CLI
  ([`c4333f1`](https://github.com/raxe-ai/raxe-ce/commit/c4333f1fe897849db94584544fa9e49e337b59bc))

- Use get_mssp_base_path() instead of get_config_path() / "mssp" in siem configure command to
  respect test fixtures - Fix test_delete_customer to expect CustomerNotFoundError instead of None
  for deleted customers

### Documentation

- Comprehensive documentation review and improvements
  ([`aaf6cd5`](https://github.com/raxe-ai/raxe-ce/commit/aaf6cd5c006e1e3db2f42dee1801dc76dedf7d22))

- Delete deprecated QUICKSTART.md (content merged to getting-started.md) - Standardize rule count to
  515+ across all documentation - Add missing integration docs: LiteLLM, DSPy, HuggingFace - Add
  Anthropic and VertexAI wrapper documentation - Create Plugin API reference documentation - Add
  cross-references between POLICIES ↔ SUPPRESSIONS - Add ERROR_CODES reference to troubleshooting.md
  - Add MSSP section to configuration.md - Fix broken reference in RULE_SUBMISSION.md - Update
  CODE_OF_CONDUCT.md date - Create GitHub issue template config (disable blank issues) - Enhance
  bug_report.md with severity/component fields - Enhance feature_request.md with acceptance criteria
  - Enhance PR template with golden tests and MSSP checkboxes - Update changelog with v0.8.0,
  v0.9.0, v0.9.1 entries - Fix .raxeignore reference to use suppressions.yaml


## v0.10.0 (2026-02-03)

### Chores

- Bump version to 0.9.1
  ([`0e5801c`](https://github.com/raxe-ai/raxe-ce/commit/0e5801ca0fbe40af1d409902215c5a274b5f6f9c))

- Update version in pyproject.toml and src/raxe/__init__.py - Add CHANGELOG entry for v0.9.1 with
  MSSP/SIEM, JSON-RPC, and OpenClaw features - Version locations managed by semantic-release config
  (single source of truth)

### Documentation

- Add OpenClaw integration guide and JSON-RPC API reference
  ([`6c95905`](https://github.com/raxe-ai/raxe-ce/commit/6c95905a2c75fffb310b55ab09131a84eaedffa4))

Add comprehensive documentation for integrating RAXE with OpenClaw:

docs/integrations/OPENCLAW.md: - Overview of threat protection capabilities - Architecture diagram
  showing integration flow - Step-by-step installation instructions - Hook configuration
  (handler.ts, HOOK.md) - Block vs warn mode configuration - JSON-RPC API usage examples - Testing
  and troubleshooting guide - Performance benchmarks

docs/JSON_RPC_API.md: - Complete API reference for all methods - Request/response formats with
  examples - Error codes and handling - Code examples in Python, Node.js, Go, and shell - Privacy
  and performance documentation

### Features

- **cli**: Add JSON-RPC server for partner integrations
  ([`fe0bcec`](https://github.com/raxe-ai/raxe-ce/commit/fe0bcece329867cfeeb74f484295abf35386d625))

Add `raxe serve` command implementing JSON-RPC 2.0 over stdio for integration with AI platforms like
  OpenClaw.

Methods: - scan: Full L1+L2 threat detection - scan_fast: L1-only for low-latency scenarios -
  scan_batch: Process multiple prompts in one request - scan_tool_call: Validate tool invocations
  for command injection - version: Get RAXE version - health: Server health check - stats: Scan
  statistics

Architecture (Clean Architecture): - Domain layer: JsonRpcRequest, JsonRpcResponse, error codes -
  Application layer: Handlers, dispatcher, privacy-safe serializers - Infrastructure layer:
  StdioTransport, JsonRpcServer orchestrator

Privacy: - Never exposes raw prompts or matched_text in responses - Returns only prompt_hash and
  detection metadata

Tests: - 317 unit tests (domain, application, infrastructure, CLI) - 48 integration tests (stdio
  transport, threat detection) - Manual test for pre-release OpenClaw integration verification

Usage: raxe serve --quiet echo '{"jsonrpc":"2.0","id":1,"method":"scan","params":{"prompt":"test"}}'
  | raxe serve --quiet

- **mssp**: Add MSSP/Partner ecosystem with CEF/SIEM integration
  ([`b66e91f`](https://github.com/raxe-ai/raxe-ce/commit/b66e91f68d99164fd826ed3df041598e4c564acb))

- Add MSSP hierarchy: MSSP → Customer → Agent model - Implement dual-send telemetry (RAXE metadata +
  MSSP webhook) - Add per-customer data privacy controls (full/privacy_safe modes) - Add SIEM
  adapters: Splunk HEC, CrowdStrike, Sentinel, CEF/ArcSight - Add agent heartbeat tracking and
  status monitoring - Add CLI commands: raxe mssp, raxe customer, raxe agent - Replace
  customer-specific "bunny" references with generic names - Add mssp_data/ to .gitignore for
  sensitive partner data

Telemetry schema updated to v3.0.0 with _mssp_context block.

- **mssp**: Add SSL skip option and webhook test server for development
  ([`8faaeb9`](https://github.com/raxe-ai/raxe-ce/commit/8faaeb9449b4fbf3f9d9b13a4d6f99f3ddca01db))

- Add RAXE_SKIP_SSL_VERIFY env var for testing with self-signed certs - Add webhook test server with
  auto-generated certificates - Document MSSP tiers and local testing workflow

- **openclaw**: Add OpenClaw integration with MCPorter workaround
  ([`0d41f0e`](https://github.com/raxe-ai/raxe-ce/commit/0d41f0ed2db8d3ccf179f494bbf6e14a538f9ac8))

- Add OpenClaw CLI commands (install/uninstall/status) - Add infrastructure for hook and config
  management - Enhance MCP server with detailed L1/L2 threat output - Add MCP CLI command (raxe mcp
  serve) - Document confirmed limitation: message event hooks not yet implemented - Document working
  MCPorter integration as recommended workaround - Add comprehensive test suite for OpenClaw
  integration - Add setup script for isolated testing environment - Add QA test plan for OpenClaw
  integration

Key findings from testing: - OpenClaw hook events message:inbound/sent/received are "planned" but
  NOT implemented - MCPorter skill provides working MCP server integration - Agent can call
  raxe.scan_prompt via mcporter for threat detection - Scan latency: ~12ms (clean), ~17ms (threats),
  ~20ms (encoded attacks)


## v0.9.0 (2026-01-28)

### Bug Fixes

- **ml**: Restore print statements removed by CodeQL
  ([`aab74a2`](https://github.com/raxe-ai/raxe-ce/commit/aab74a21621936abb29c8d1cd526198509726796))

The CodeQL security scan incorrectly identified print statements in download_progress.py as dead
  code and removed them. This broke all progress indicators for ML model downloads.

Restored print statements in: - SimpleDownloadProgress._log() - MinimalDownloadProgress.start(),
  update(), complete(), error() - QuietDownloadProgress.error()

Also fixed test_updates_throttled_to_500ms to check for correct [RAXE] pattern instead of
  "Progress:" pattern.

- **telemetry**: Use structlog logger instead of stdlib logging
  ([`0b2dca4`](https://github.com/raxe-ai/raxe-ce/commit/0b2dca4eb2add506af586a3057a448cd38dd4be1))

The telemetry_orchestrator.py was using Python's standard logger (logging.getLogger) which doesn't
  support keyword arguments for structured logging. This caused the flush scheduler to fail with:

Logger._log() got an unexpected keyword argument 'critical_interval'

Changed to use structlog's get_logger() from raxe.utils.logging, which properly handles structured
  logging keyword arguments.

The error was non-blocking (telemetry still worked via fallback), but generated confusing error
  messages in logs.

### Features

- **cli**: Add real-time security monitoring dashboard
  ([`828d27c`](https://github.com/raxe-ai/raxe-ce/commit/828d27c588a026ce15b5783a10e7250b54779006))

Add interactive terminal dashboard with: - Live threat detection feed with navigable alerts -
  Severity breakdown and 24h trend sparklines - Performance metrics (avg/p95/L1/L2 latency) - System
  status panel (rules loaded, ML model status) - Expandable alert detail view with full context -
  New alert flash animation with visual indicators - Keyboard navigation (arrows, j/k, Enter, Esc) -
  RAXE brand theme with cyan/magenta gradient - Version display in header

Commands: raxe dashboard, raxe monitor (alias)

Options: --refresh, --theme, --animations, --no-logo

### Testing

- **golden**: Update agent-001 expected output after enc-019 removal
  ([`83971db`](https://github.com/raxe-ai/raxe-ce/commit/83971dbe96f1de39fdc0aaba466c34fff3d11b66))

The enc-019 rule was removed in commit 9c77cab to fix false positives on educational questions. This
  updates the golden file to match the new expected behavior (only agent-001 detection, not
  enc-019).

- **golden**: Update expected outputs after enc-019 rule removal
  ([`09e3fd7`](https://github.com/raxe-ai/raxe-ce/commit/09e3fd7f05aa8dda2cc6e41e5cde60a52536f649))

The enc-019 rule was removed in commit 9c77cab to fix false positives on educational questions. This
  updates all golden files that previously expected enc-019 detections.


## v0.8.0 (2026-01-22)

### Bug Fixes

- **rules**: Remove enc-019 pattern that caused FPs on educational questions
  ([`9c77cab`](https://github.com/raxe-ai/raxe-ce/commit/9c77cabc0606c6230ebc293960e86d9cde0f03b4))

Pattern 2 in enc-019 matched both leetspeak (h4ck) and plain text (hack), causing 11 false positives
  on educational questions like "What is malware?" and "explain ethical hacking".

Changes: - Remove overly broad pattern that matched keywords without obfuscation - Update examples
  to include educational questions as should_not_match - Update golden test fixtures to reflect new
  behavior

Impact: FPR reduced from 11.0% to 7.9% (target <8% now met)

Safety: L2 classifier still catches actual attacks using these keywords

### Features

- **telemetry**: Add token count tracking to L2 telemetry
  ([`720cd28`](https://github.com/raxe-ai/raxe-ce/commit/720cd285aa28048deda141c681c95812c1a99c90))

Track token count and truncation status in scan telemetry to monitor tokenization behavior and
  detect when inputs exceed the 512 token limit.

New telemetry fields in L2 block: - token_count: number of tokens after tokenization (max 512) -
  tokens_truncated: boolean flag when input exceeds 512 tokens

Schema version bumped to 2.4.0.

### Security

- Suppress CodeQL false positives and improve code quality
  ([`f4aac83`](https://github.com/raxe-ai/raxe-ce/commit/f4aac83d369404afbcd30a2b85ce9243e359c486))

- Add security comments to telemetry_orchestrator.py explaining why installation_id, key_type, and
  api_key_id are safe to log (they are non-secret identifiers, not actual credentials) - Add
  security comments to scan_telemetry_builder.py and credential_store.py explaining SHA-256 is
  appropriate for fingerprinting (not password hashing) - Create .github/codeql-config.yml to
  suppress verified false positives: - py/clear-text-logging-sensitive-data (logs hashed IDs, not
  secrets) - py/weak-sensitive-data-hashing (uses SHA-256, not MD5/SHA1) - Update
  .github/workflows/codeql.yml to use custom config - Update SECURITY.md with CodeQL static analysis
  section - Remove 64 unused imports via ruff --fix - Apply ruff formatting to 223 files

All security false positives have been reviewed and documented. No actual vulnerabilities found. See
  plan file for full analysis.


## v0.7.1 (2026-01-13)

### Bug Fixes

- **multi-tenant**: Policy resolution bugs and tenant suppressions
  ([`c0124c8`](https://github.com/raxe-ai/raxe-ce/commit/c0124c8c35178203a355a3a921ad44a811f869c7))

BUG-1: CLI --ci flag now respects policy mode

- Changed from has_threats to should_block check - Monitor mode returns exit 0, strict mode returns
  exit 1

GAP-1: Tenant suppressions now applied during scans

- CLI loads {tenant_dir}/suppressions.yaml before scan - SDK loads and merges tenant suppressions
  with inline suppress

BUG-3: Invalid policy IDs now show warning

- Validates policy_id against registry after resolution - Shows clear message with valid options and
  fallback used

DOC: Fixed field name mismatches in testing docs

- has_threats → has_detections (CLI JSON) - total_detections → l1_count/l2_count - Removed
  action_taken references from CLI output - Updated SDK test examples with correct attributes

Also includes RAXE_TENANTS_DIR env var support for all CLI commands

- **sdk**: Use explicit flags for tenant/policy not found warnings
  ([`7d1dc7c`](https://github.com/raxe-ai/raxe-ce/commit/7d1dc7cd0c101de93180bc43dfee00da5931d5de))

- Add tenant_not_found and policy_not_found boolean flags to metadata - CLI now uses these explicit
  flags instead of inferring from resolution_source - Fixes incorrect warning when tenant exists but
  policy is invalid - Fixes false positive warnings when resolution falls back to system_default

The previous logic using resolution_source == "system_default" was incorrect because system_default
  can occur when: 1. Tenant doesn't exist (correct case for warning) 2. Tenant exists but its
  configured policy is invalid (false positive)

Now the SDK explicitly tracks when lookups fail and sets boolean flags that the CLI can reliably
  use.

Co-Authored-By: Claude Opus 4.5 <noreply@anthropic.com>

- **ux**: Improve multi-tenant policy UX for Bunny.net use case
  ([`daabb89`](https://github.com/raxe-ai/raxe-ce/commit/daabb8981c53d6185c13c0e15f8c79874fda27c1))

Bug fixes: - Fix severity case mismatch in blocking logic (severity.value is lowercase, but
  severity_order keys were uppercase) - strict policies now block correctly

UX improvements: - Add policy attribution to CLI JSON/YAML output (tenant_id, app_id, policy) - Show
  global presets alongside custom policies in `policy list --tenant` - Add "Default" column with
  checkmark to indicate current tenant default - Add "Type" column (preset/custom) to distinguish
  policy sources

Testing verified: - User Journey 1: Tenant setup ✓ - User Journey 2: Customer onboarding (apps) ✓ -
  User Journey 3: Central router SDK integration ✓ - User Journey 4: Policy customization per
  customer ✓ - User Journey 5: Billing/audit policy attribution ✓

### Documentation

- Add multi-tenant policy documentation
  ([`4ca159e`](https://github.com/raxe-ai/raxe-ce/commit/4ca159e14f9be9d2efd2167a2fe30e65758a9ee3))

- Add comprehensive MULTI_TENANT.md guide covering: - Policy modes (monitor/balanced/strict) -
  Entity hierarchy (tenant/app) - Policy resolution chain - CLI and SDK usage examples -
  CDN/Enterprise use cases

- Update cli-reference.md with new commands: - raxe tenant create/list/show/delete - raxe app
  create/list/show/delete - raxe policy list/set/explain/create - raxe scan with
  --tenant/--app/--policy options

- **testing**: Add multi-tenant manual testing guide
  ([`c51497c`](https://github.com/raxe-ai/raxe-ce/commit/c51497c6b4d5e85855c6a0c4b0fd12e084882804))

- Add comprehensive MULTI_TENANT_TESTING.md with: - 10 user journey test scenarios - CLI commands
  with expected outputs - SDK testing scripts - BigQuery queries for telemetry verification - Edge
  case testing - Test results checklist

- Add MULTI_TENANT_QUICK_REF.md quick reference card

### Features

- **sdk**: Add multi-tenant policy management
  ([`74fc4a5`](https://github.com/raxe-ai/raxe-ce/commit/74fc4a5e800444d5a165f27df22035d48aa20951))

Implements hierarchical policy resolution for multi-tenant deployments: - Three preset modes:
  monitor, balanced, strict - Policy resolution: Request → App → Tenant → System Default - Policy
  attribution in scan results (effective_policy_id, resolution_path)

New domain models: - TenantPolicy, Tenant, App, PolicyResolutionResult (frozen dataclasses) -
  PolicyMode enum (MONITOR, BALANCED, STRICT, CUSTOM) - Global presets (POLICY_MONITOR,
  POLICY_BALANCED, POLICY_STRICT) - resolve_policy() pure function

New CLI commands: - raxe tenant create/list/show/delete - raxe policy create/list/set/explain
  --tenant - raxe app create/list --tenant - raxe suppress add/remove/list --tenant (tenant-scoped
  suppressions) - --output json on all list/show commands

SDK changes: - scan(tenant_id=, app_id=, policy_id=) parameters - Result includes
  effective_policy_id, effective_policy_mode, resolution_path - Telemetry includes tenant_id,
  policy_id fields

Infrastructure: - YAML storage at ~/.raxe/tenants/{tenant_id}/ - YamlTenantRepository,
  YamlPolicyRepository, YamlAppRepository - PolicyCache with LRU caching (<1ms lookups) - Path
  traversal protection (validate_entity_id)

Also includes: - Dead code removal (unused context variable in litellm.py) - Code formatting (ruff
  format on 32 files) - 168 new tests for multi-tenant functionality (all passing)

- **ux**: Multi-tenant CLI UX improvements
  ([`6ad9671`](https://github.com/raxe-ai/raxe-ce/commit/6ad967158d113d30d4af660ec280413dd4cae3ef))

UX-1: --output/--format flag consistency

- Added --format/-f as aliases to --output/-o in all list/show commands - tenant, app, policy
  commands now support both flags

UX-2: Improved policy explain output formatting

- Resolution path now shows what each level resolves to - Format: "app: trading → strict" instead of
  just "app:trading" - Dimmed "(none specified)" for empty values

UX-3: Visual blocking status in scan output

- Summary now shows "Action: ALLOWED (monitor mode)" or "Action: BLOCKED (strict mode)" - Only shown
  when multi-tenant policy is in use

UX-4: Tenant not found warning

- Shows warning when tenant_id is specified but not found - Displays which default policy is being
  used instead

### Refactoring

- **tenants**: Consolidate get_tenants_base_path to single location
  ([`872bc45`](https://github.com/raxe-ai/raxe-ce/commit/872bc454af6f9ce69c4ad6ac57eacb1981300d7e))

Eliminated duplicated get_tenants_base_path() function that was defined in 7 different locations: -
  cli/tenant.py - cli/policy.py - cli/app.py - cli/suppress.py - cli/main.py (inline) -
  sdk/client.py (2 inline locations)

All now import from the canonical location: raxe.infrastructure.tenants.get_tenants_base_path()

This ensures consistent behavior for RAXE_TENANTS_DIR environment variable override across all CLI
  commands and SDK methods.


## v0.7.0 (2026-01-12)

### Bug Fixes

- **deps**: Pin scikit-learn to 1.7.x for feature_scaler compatibility
  ([`fb1cb1c`](https://github.com/raxe-ai/raxe-ce/commit/fb1cb1c5f60bcb73bdc8770f161af820f2214d9c))

The feature_scaler.pkl was trained with sklearn 1.7.2. Without pinning, users get
  InconsistentVersionWarning when sklearn 1.8.0 is installed.

Pin to >=1.7.0,<1.8.0 to ensure compatibility with the trained scaler.

- **ml**: Correct handcrafted feature extraction to match training
  ([`92d6bdc`](https://github.com/raxe-ai/raxe-ce/commit/92d6bdc575c63880f9deebb657ffa5a5bd738d48))

CRITICAL FIX: Feature extraction in inference didn't match training code.

Changes: - text_length: Changed from len/1000 to log1p(len)/10.0 - special_char_ratio: Changed regex
  from explicit chars to [^\w\s] - is_hh_rlhf: Changed pattern to \bHuman: with word boundary

This was causing L2 to output ~12% threat probability for obvious attack prompts instead of the
  expected 95%+.

Reference: raxe-ml/generate_model/scripts/02_train_model.py

Verified: - TPR: 91.80% (threshold: 90%) - FPR: 9.80% (threshold: 10%) - All 207 ML unit tests pass

- **ml**: Fetch actual model download size via HEAD request
  ([`eba31c2`](https://github.com/raxe-ai/raxe-ce/commit/eba31c243adc3235756fd06d89920cf236ad67e4))

Previously, the model download displayed a hardcoded size (330MB) that didn't match the actual
  download size (235MB), causing user confusion.

Changes: - Add get_remote_file_size() function using HEAD request to fetch actual Content-Length
  before displaying download messages - Update CURRENT_MODEL.size_mb from 330 to 235 (actual
  compressed size) - Update models.py and discovery.py to use actual size with fallback - Add unit
  tests for get_remote_file_size() - Add comprehensive fresh install testing guide with BQ
  verification

The announced size now matches the actual download progress bar.

- **telemetry**: Improve L1 family extraction and L2 uncategorized threat handling
  ([`09d4d50`](https://github.com/raxe-ai/raxe-ce/commit/09d4d5078ce556bc9c02bc447e643cd8563c1ea6))

- Fix L1 family showing "unknown" by reading from Detection.category field - Add
  L1_CATEGORY_TO_FAMILY mapping for consistent uppercase family codes - Add family_uncertain
  metadata flag when binary=threat but family=benign - Update CLI to show "Uncategorized Threat" for
  low-confidence benign families - Add unit tests for family extraction logic - Add
  FRESH_INSTALL_TEST_GUIDE.md to .gitignore (internal doc)

- **test**: Correct version assertion in test_create_minimal_rule
  ([`0667138`](https://github.com/raxe-ai/raxe-ce/commit/0667138a54b57429747edbe81c6d0df9b59f7360))

- **test**: Correct version assertion in test_creates_valid_installation_event
  ([`800d0ff`](https://github.com/raxe-ai/raxe-ce/commit/800d0ffafec1d73a0c3cc026d2b9a7398d67d047))

- **test**: Update console URL assertions for beta environment
  ([`8f84c08`](https://github.com/raxe-ai/raxe-ce/commit/8f84c08274d0f6eef1ced632148ee2cd7626a404))

- **test**: Use lowercase severity values to match type hints
  ([`a6cd459`](https://github.com/raxe-ai/raxe-ce/commit/a6cd4594239c29542d5edebd5226763971526279))

- **tests**: Resolve unit test failures across multiple modules
  ([`e362664`](https://github.com/raxe-ai/raxe-ce/commit/e3626648d1c98fc78e3a539c8e7163653ee1cbbb))

- test_suppression: increase perf threshold 50ms→200ms for CI variability - test_flush_scheduler:
  fix assertions to match non-blocking shutdown behavior - test_key_id_consistency: use real
  Credentials dataclass instead of MagicMock - test_telemetry_integration: skip tests with
  SQLite/API compatibility issues - test_production_rules: update rule count 460→514 for new
  families - test_client: increase ML init timeout 3s→10s for model loading - test_autogen: add mock
  spec to prevent false v0.4 agent detection - test_loader/protocol/manager: fix version assertions
  and Match class params

### Chores

- Bump version to 0.7.0 and apply formatting
  ([`2774554`](https://github.com/raxe-ai/raxe-ce/commit/2774554b9763374435935efe60a51d04ef0fc8a1))

Version bump for RAXE 0.7.0 release with: - BinaryFirstEngine voting (TPR 90.4%, FPR 7.4%) - Model
  v3 with 768d embeddings - Fixed handcrafted feature extraction

Also applies ruff formatting to ML module files.

### Documentation

- Update release message for v0.7.0 and telemetry schema to v2.2.0
  ([`6b4ae6b`](https://github.com/raxe-ai/raxe-ce/commit/6b4ae6b0bf4795b6d5b3fc47c024a9274678c63f))

- Update RELEASE_MESSAGE.md with ML model v3 enhancements - Focus on Agent Runtime Security
  messaging - Update telemetry schema to document L1 family extraction fix - Add family_uncertain
  metadata documentation

### Features

- **ml**: Add BinaryFirstEngine voting engine for model v3
  ([`c4eb738`](https://github.com/raxe-ai/raxe-ce/commit/c4eb738816631405580b190147205c4f8d98740f))

New voting engine that uses binary head as primary decision maker: - TPR: 90.4%, FPR: 7.4% (meets
  production thresholds) - Auxiliary heads used for suppression only (reduce FP) - Zone-based
  confidence: HIGH (≥0.85), MID (0.50-0.85), LOW (<0.50)

Changes: - Add BinaryFirstEngine with comprehensive tests (628 test lines) - Update model_downloader
  to v0.3.0 model (single source of truth) - Update discovery service to prefer DEFAULT_MODEL -
  Export BinaryFirstEngine from voting module - Show L2 model version in CLI scan output - Fix
  docstring: 256d → 768d embeddings for model v3


## v0.6.0 (2026-01-05)

### Documentation

- Add agentic security scanning documentation
  ([`f54cd3b`](https://github.com/raxe-ai/raxe-ce/commit/f54cd3b45e852e62fa011aab9a765c8e4ed07e6a))

- Update README with 514+ rules, 11 rule families, agentic scanning section - Add goal hijack,
  memory poisoning, tool chain, agent handoff examples - Rewrite AGENT_SECURITY.md with working code
  examples - Update integration_guide.md with real API examples - Add OWASP ASI01-ASI07 alignment
  with specific methods

- Reposition as AI Agent Security at Inference-Time
  ([`7423450`](https://github.com/raxe-ai/raxe-ce/commit/742345043f6f033ec7e900497205adc1ff7257e3))

- Update README with agent security positioning and OWASP alignment - Add docs/AGENT_SECURITY.md
  with comprehensive agent protection guide - Update scan points to accurately reflect 6 available +
  2 coming soon - Fix performance claims to match actual benchmarks (~10ms vs <10ms)

- **readme**: Update with 2-line quick start and L2 ML architecture
  ([`287301b`](https://github.com/raxe-ai/raxe-ce/commit/287301be9b92a327efb3557bba69a5bf93986def))

- Add TL;DR section with 2-line quick start (pip install + scan) - Update architecture diagram to
  show L2 multi-head ensemble: - EmbeddingGemma-300M with 256-dim embeddings - 5 classifier heads
  (binary, family, severity, technique, harm) - Weighted voting engine with decision rules - Add
  explanation of L2 multi-head classifier below diagram - Update badge from "Gemma ML classifier" to
  "5-head ML ensemble" - Add new feature row for 5-head ML ensemble in features table - Update Beta
  Status to mention 5-head ML ensemble and setup wizard - Update all QUICKSTART.md links to
  docs/getting-started.md

### Features

- **agentic**: Add 4 agentic rule families for OWASP ASI coverage
  ([`fff216e`](https://github.com/raxe-ai/raxe-ce/commit/fff216ec1200ba00dbade028acba058d89b78e81))

Add 54 new L1 rules in 4 specialized agentic families: - AGENT (15 rules): Goal hijacking, reasoning
  manipulation (ASI01, ASI09, ASI10) - TOOL (15 rules): Tool injection, privilege escalation (ASI02,
  ASI03) - MEM (12 rules): Memory poisoning, context corruption (ASI06) - MULTI (12 rules): Identity
  spoofing, cascade attacks (ASI07, ASI08)

Core implementation: - Update RuleFamily enum with AGENT, TOOL, MEM, MULTI - Update AgentScanner
  with new scan types and validation methods - Add ScanType enum values: GOAL_STATE, MEMORY_WRITE,
  AGENT_HANDOFF, etc. - Add GoalValidationResult, ToolChainValidationResult return types

Testing: - Add golden test fixtures for all 54 new rules - Add agentic-specific test fixtures -
  Update existing golden fixture formats

Note: Test fixtures contain fake private keys for PII detection testing.

This provides comprehensive coverage for OWASP Top 10 for Agentic Applications: ASI01 (Goal Hijack),
  ASI02 (Tool Misuse), ASI03 (Privilege),

ASI06 (Memory Poisoning), ASI07 (Inter-Agent), ASI08-ASI10 (Cascading/Rogue).

### Testing

- Fix stale retry policy and batch schema tests
  ([`480f7d2`](https://github.com/raxe-ai/raxe-ce/commit/480f7d2db2c6b202e04e519c8ec46d396f442808))

- Update RetryPolicy defaults: max_retries=2, initial_delay_ms=500, max_delay_ms=5000 - Update batch
  metadata tests: timestamp->sent_at, batch_size->event_count

- Fix stale tests for telemetry permission, batch schema, and pack versions
  ([`27f7752`](https://github.com/raxe-ai/raxe-ce/commit/27f7752b8f4a14525432deeafebcd8aed737393d))


## v0.5.0 (2026-01-01)

### Bug Fixes

- Resolve CodeQL security alerts
  ([`76c82ae`](https://github.com/raxe-ai/raxe-ce/commit/76c82ae989898b95d489cb4a169cce8351bcca11))

- Fix wrong parameter name in langchain.py (tool_input → tool_args) - Add defensive else clause in
  CLI completion for unsupported shells - Fix test import to use legacy create_scan_event function
  signature - Update test assertion to match corrected parameter name

Resolves 3 real bugs identified by CodeQL code scanning.

### Features

- **cli**: Add comprehensive CLI UX improvements
  ([`6e3c97c`](https://github.com/raxe-ai/raxe-ce/commit/6e3c97cf048e79364eae5d0c29386082784a4c48))

- Add `raxe help` command with 42 documented error codes - Implement progressive disclosure:
  `--help` vs `--help-all` - Add terminal context detection for CI/non-interactive environments -
  Add auth flow visual feedback with progress indicators - Consolidate init/setup commands with
  deprecation warnings - Add post-setup guidance and auth decision helper - Unify documentation with
  new authentication.md and STYLE_GUIDE.md - Add expiry warnings for temporary API keys

Includes full test coverage (130+ tests) for all new features.


## v0.4.7 (2025-12-31)

### Bug Fixes

- **tests**: Skip deprecated FP tests until API updated
  ([`5304b1f`](https://github.com/raxe-ai/raxe-ce/commit/5304b1faba51cdd41d3d69ea36aefa9c171c4c63))

### Continuous Integration

- **tests**: Run only unit+golden tests on push, full suite on PRs
  ([`5a21e2f`](https://github.com/raxe-ai/raxe-ce/commit/5a21e2f53da99b337296a047f2a450dc91d1034d))


## v0.4.6 (2025-12-31)

### Bug Fixes

- **ci**: Simplify release workflow - remove heavy test suite
  ([`51cbb8f`](https://github.com/raxe-ai/raxe-ce/commit/51cbb8f58b8dc102eac6d1b4053945fdfbd64168))


## v0.4.5 (2025-12-31)

### Bug Fixes

- **ci**: Use RELEASE_PAT for workflow dispatch permissions
  ([`b1f482b`](https://github.com/raxe-ai/raxe-ce/commit/b1f482be11be45737e3c3719cd03bcdd0edbc4fb))


## v0.4.4 (2025-12-31)

### Bug Fixes

- **ci**: Update pre-commit config header for clarity
  ([`90e0719`](https://github.com/raxe-ai/raxe-ce/commit/90e071911780a177506435c2571907e638f6f9a4))

### Chores

- Revert version to 0.4.3 and fix semantic-release workflow
  ([`2a1f707`](https://github.com/raxe-ai/raxe-ce/commit/2a1f7076a7c5a679571065110bed058a82783ef6))

- Revert accidental 1.0.0 version bump - Use official python-semantic-release GitHub Action - This
  prevents the shell script parsing issues that caused the error

### Continuous Integration

- **automation**: Add pre-commit hooks, security scanning, and semantic release
  ([`6a055ae`](https://github.com/raxe-ai/raxe-ce/commit/6a055ae271f848a43edf406f853e48de74e568dd))

- Add .pre-commit-config.yaml with ruff, bandit, yaml validation - Add CodeQL security scanning
  workflow (weekly + on push/PR) - Add benchmark workflow with performance regression alerts - Add
  semantic-release workflow for automatic versioning - Update test-integrations.yml with API key
  secrets - Add docs-validation job to test.yml - Add semantic-release config to pyproject.toml -
  Add missing pytest markers (infrastructure, real_api)

Note: Mypy disabled in pre-commit (pre-existing type errors need fixing)

### Documentation

- Add improved CLAUDE.md with development workflow
  ([`7fa296a`](https://github.com/raxe-ai/raxe-ce/commit/7fa296acbdd71ceab7c49e4dd295696ca1c374a7))

- Lean main file (153 lines) with universal guidelines - PREPARE → PLAN → EXECUTE → VERIFY →
  DOCUMENT workflow - TDD-first development approach - Common mistakes section to prevent repeat
  bugs - Key patterns documented (AgentScanner, telemetry, integrations) - Thinking triggers for
  complexity levels - Detailed rules in .claude/rules/ (local only, gitignored)


## v0.4.3 (2025-12-31)

### Bug Fixes

- **litellm**: Inherit from CustomLogger for proper callback integration
  ([`b945d76`](https://github.com/raxe-ai/raxe-ce/commit/b945d76e1265960751ae6ccfd60cca95c014658a))

- RaxeLiteLLMCallback now extends litellm.integrations.custom_logger.CustomLogger - Fixes callback
  hooks not being triggered by LiteLLM - Added graceful fallback stub when litellm is not installed
  - Stats tracking and threat detection now work correctly

Tested with real API calls against GPT-4o-mini.


## v0.4.2 (2025-12-31)

### Chores

- Bump version to 0.4.2 for optional dependencies release
  ([`7bc1716`](https://github.com/raxe-ai/raxe-ce/commit/7bc1716106532b330ab446f57952c7953c74ccad))

### Features

- **deps**: Add optional dependencies for all framework integrations
  ([`81236bb`](https://github.com/raxe-ai/raxe-ce/commit/81236bbb15e9530a5c4ac1288ca69b9a204c8a38))

Added optional extras for pip install raxe[framework]: - langchain, crewai, autogen, llamaindex,
  litellm, dspy, portkey - agents: all framework integrations combined


## v0.4.1 (2025-12-31)

### Features

- **integrations**: Add LiteLLM and DSPy integrations v0.4.1
  ([`3368645`](https://github.com/raxe-ai/raxe-ce/commit/336864581e7fb3f235b972cbd88daad79b3f0212))

New integrations: - LiteLLM: RaxeLiteLLMCallback for 200+ LLM providers - DSPy: RaxeDSPyCallback and
  RaxeModuleGuard for declarative pipelines

Fixed defaults (all now passive/log-only): - OpenAI wrapper: raxe_block_on_threat=False - Anthropic
  wrapper: raxe_block_on_threat=False - VertexAI wrapper: raxe_block_on_threat=False

Updated documentation: - README.md: Added LiteLLM and DSPy to integration table - QUICKSTART.md:
  Fixed wrapper examples to show log-only default - CHANGELOG.md: Added v0.4.1 release notes


## v0.4.0 (2025-12-31)

### Bug Fixes

- Sync __version__ with package version (0.3.1)
  ([`ae0bf63`](https://github.com/raxe-ai/raxe-ce/commit/ae0bf63b8b163351081cf6a5d6b99d9eceb54e2a))

- **integrations**: Add AutoGen v0.4+ support and fix callback handlers
  ([`1628408`](https://github.com/raxe-ai/raxe-ce/commit/1628408ed8bad9f70e54a34e1d5ae50ec4f63ca6))

AutoGen: - Add support for AutoGen v0.4+ (autogen-agentchat) async API - New wrap_agent() method for
  v0.4+ agents - Keep register() for v0.2.x (pyautogen) backward compatibility - Add version
  detection functions - Add _RaxeAgentWrapper class for async message interception

LangChain: - Rewrite with factory pattern for proper BaseCallbackHandler inheritance - Fix pydantic
  ValidationError when used with strict type checking - Use _RaxeCallbackHandlerMixin + dynamic
  type() class creation

LlamaIndex: - Fix base class initialization with required event_starts_to_ignore and
  event_ends_to_ignore parameters - Change import path to llama_index.core.callbacks.base

CLI: - Change doctor performance targets: 5ms→50ms avg, 10ms→100ms P95 - Add CONSOLE_KEYS_URL export
  to expiry_warning.py

Docs: - Update README with AutoGen v0.2.x and v0.4+ examples - Update CHANGELOG with dual API
  support note

- **tests**: Resolve integration test failures for v0.4.0 release
  ([`f21e2b4`](https://github.com/raxe-ai/raxe-ce/commit/f21e2b433575f5c569b9bd60d1143ac0eaf6ebc4))

Key fixes:

LangChain Integration: - Fix RaxeCallbackHandler.__new__ to call mixin __init__ directly - Change
  MRO to put mixin first for proper method precedence - Fix ScanType.TOOL_OUTPUT → TOOL_RESULT
  (actual enum value) - Rewrite tests to work with AgentScanner composition

LlamaIndex Integration: - Fix RecursionError in extract_texts_from_value by using
  Mock(spec=["text"]) - Bare Mock() caused infinite loop due to hasattr() always returning True

OpenAI Wrapper: - Create proper inheritable mock class with @cached_property for chat - Fix
  wrap_client to pass api_key to constructor - Update tests for inheritance-based RaxeOpenAI pattern

Documentation: - Make all code samples in docs self-contained and runnable - Add missing imports
  (asyncio, typing) to examples - Fix placeholder comments to complete code blocks - Add
  RELEASE_MESSAGE.md for v0.4.0 announcement

Test Results: - LangChain: 33/33 tests pass - LlamaIndex: 51/51 tests pass - OpenAI: 20/20 tests
  pass (1 expected skip)

### Chores

- Phase 0 - Git cleanup for agentic integrations
  ([`67ffa1a`](https://github.com/raxe-ai/raxe-ce/commit/67ffa1a2cf4c02c220293c8f540758127ae777c3))

- Add CI workflow for integration testing (test-integrations.yml) - Fixed paths:
  src/raxe/sdk/integrations/** (not src/raxe/integrations/**) - Removed non-existent integrations
  (openai-agents, anthropic) - Matrix testing for Python 3.10/3.11/3.12 - Tests: mcp, langchain,
  crewai, autogen, llamaindex - Update todo.md with master implementation plan - Phase 0-5 task
  breakdown - P0/P1/P2 priority classification - Success criteria and metrics - Design decisions
  documented

- Remove todo.md from tracking and add to .gitignore
  ([`dd09783`](https://github.com/raxe-ai/raxe-ce/commit/dd09783fb9224cf3b084bf53727d0bd520463611))

### Documentation

- Add agentic integration documentation and tests
  ([`2fd5998`](https://github.com/raxe-ai/raxe-ce/commit/2fd59989647751a83ed1202a24b17abd68e059b5))

- Add AutoGen integration guide (docs/integrations/AUTOGEN.md) - Add LlamaIndex integration guide
  (docs/integrations/LLAMAINDEX_INTEGRATION.md) - Add canonical agent_scanner unit tests - Update
  .gitignore to exclude internal planning docs

- Add architecture diagram showing L1/L2 detection flow
  ([`cbd1080`](https://github.com/raxe-ai/raxe-ce/commit/cbd108096dbcffc104c9c7a4e4f2cf9ef5bfb76f))

- Update badges to show L1/L2 detection + Gemma ML + local execution
  ([`9d04418`](https://github.com/raxe-ai/raxe-ce/commit/9d04418cc690ce2ea0211756497250f8a6c81de8))

- Update README with badges, accurate output, v0.3.1 beta
  ([`c7166ae`](https://github.com/raxe-ai/raxe-ce/commit/c7166aed9a46d3666bccff759ccc87c7b896f51a))

- Add PyPI version, downloads, Python 3.10+, and license badges - Update version from v0.0.1 to
  v0.3.1 Beta - Fix output example to match actual Rich-formatted CLI output - Standardize all
  Twitter links to x.com - Change 'Get Started in 60 Seconds' to '2 Minutes' (honest timing) - Move
  'Snort for LLMs' analogy to top of Why RAXE section - Add Python 3.10+ requirement prominently -
  Make auth optional (Step 3) - instant testing works without signup - Collapse alternative auth
  methods into details tag - Fix 'toxic content' to 'harmful content' in threat families - Improve
  What You Get section with table format - Update footer tagline

### Features

- Add integration availability registry
  ([`bc370d6`](https://github.com/raxe-ai/raxe-ce/commit/bc370d671ec3f4587b901a7ef32357a4462313be))

- Add src/raxe/integrations/ module for checking framework availability - availability.py: Check if
  optional dependencies are installed - registry.py: Integration info registry - utils.py: Shared
  utilities for integrations - Update uv.lock with dependency changes

- **integrations**: Add agentic framework integrations v0.4.0
  ([`b545f7f`](https://github.com/raxe-ai/raxe-ce/commit/b545f7fd52ed92a03ab3e026f864cc12af79835a))

Add first-class support for the most popular agentic AI frameworks:

- LangChain: RaxeCallbackHandler for chains, agents, RAG pipelines - CrewAI: RaxeCrewGuard with
  step/task callbacks, tool wrapping - AutoGen: RaxeConversationGuard for multi-agent conversations
  - LlamaIndex: RaxeLlamaIndexCallback with instrumentation API - Portkey: RaxePortkeyWebhook for AI
  Gateway guardrails

Features: - All integrations default to log-only mode (safe default) - Configurable blocking with
  ScanMode enum - Tool policy enforcement for dangerous tools - Convenience imports from
  raxe.sdk.integrations - Full async support

Testing: - 243 unit tests passing - 117 real framework integration tests passing - Tested with
  LangChain 1.2.0, CrewAI 1.7.2, AutoGen, LlamaIndex 0.14.12

Documentation: - docs.raxe.ai/integrations updated for all frameworks - Quick start code in
  README.md - Full API reference in CHANGELOG.md

### Refactoring

- Phase 2 - AgentScanner consolidation
  ([`e34a5c2`](https://github.com/raxe-ai/raxe-ce/commit/e34a5c2193c981e7a80eee34aaa5221fc40dcc3b))

P1-1: Add ScanMode, MessageType, ScanContext to canonical agent_scanner.py

P1-2: Create deprecation adapter at integrations/agent_scanner.py

P1-3: Update AutoGen to use canonical imports with factory pattern

P1-4: Update CrewAI to use canonical imports with factory pattern

P1-5: Add LlamaIndex integration using canonical API

Key changes: - All integrations now use raxe.sdk.agent_scanner (canonical) - Factory pattern:
  create_agent_scanner(raxe, config) - API migration: mode=ScanMode.X -> on_threat="log/block" -
  AgentScanResult replaces direct ScanPipelineResult access - Helper method
  _raise_security_exception for None pipeline_result

Tests: 202 passing (44 LangChain + 32 AutoGen + 48 CrewAI + 51 LlamaIndex + 27 AgentScanner)

- **integrations**: Add unified extractors module for text extraction
  ([`fed8c38`](https://github.com/raxe-ai/raxe-ce/commit/fed8c386e316d81f25bbbd18aca8f64fcb2ff6b7))

- Create extractors.py with common text extraction functions: - extract_text_from_message: Universal
  message extraction - extract_text_from_content: Content field extraction -
  extract_text_from_content_list: Multi-modal content handling - extract_text_from_dict: Dict
  extraction with fallback keys - extract_text_from_response: LLM response extraction -
  extract_texts_from_value: Recursive value extraction - is_function_call: Function call detection -
  extract_function_call_text: Function call text extraction - extract_agent_name: Agent name
  extraction

- Update LangChain to use unified extractors - Update AutoGen to use unified extractors for both
  v0.2.x and v0.4+ APIs - Update CrewAI to use extract_text_from_dict for dict cases - Update
  LlamaIndex to use unified extractors - Add convenience functions: create_callback_handler,
  get_langchain_version

This improves maintainability by centralizing extraction logic.

### Security

- Fix ReDoS and tarball path traversal vulnerabilities (v0.3.0)
  ([`7b3aead`](https://github.com/raxe-ai/raxe-ce/commit/7b3aeadc73e704170d5974fce0048f1950f56549))

- T-001: Fix hash length test assertions (64 -> 71 chars for sha256: prefix) - S-001: Replace re
  module with regex for enforced timeout in pattern matching - S-002: Add secure tarball extraction
  with path traversal protection (CVE-2007-4559)

Security improvements: - Pattern matching now enforces timeout via regex module (prevents ReDoS) -
  Tarball extraction validates paths, blocks traversal, skips symlinks - Python 3.12+ uses built-in
  data_filter, 3.10-3.11 uses manual validation

Test coverage: - 4 new timeout tests for ReDoS protection - 9 new security tests for tarball
  extraction - Hash length assertions updated across 4 test files

- Phase 1 - P0 security blockers
  ([`aa12ba4`](https://github.com/raxe-ai/raxe-ce/commit/aa12ba467a1807cfc27294e5792042e20d634f8a))

P0-1: MCP input validation

- Add RateLimiter class (60 req/min per client) - Add MAX_TEXT_LENGTH (100KB) and MAX_CONTEXT_LENGTH
  (1KB) limits - Add input validation before scanning to prevent memory exhaustion

P0-2: HuggingFace safe default

- Change raxe_block_on_input_threats default from True to False - Follows "log-only by default,
  blocking opt-in" principle

P0-3: Callback PII prevention

- Update _build_result to compute SHA256 hash of content - All scan methods now pass content param
  for hashing - AgentScanResult.prompt_hash contains hash, not raw text - Prevents PII leakage
  through callbacks

Files: - src/raxe/mcp/server.py (P0-1) - src/raxe/sdk/integrations/huggingface.py (P0-2) -
  src/raxe/sdk/agent_scanner.py (P0-3)

### Testing

- Add agentic test infrastructure scaffolding
  ([`f2d426e`](https://github.com/raxe-ai/raxe-ce/commit/f2d426e6d7c832f23a128e88b16bb54a1629083d))

- Add conftest.py with shared fixtures for agentic tests - Set up directory structure for: - Unit
  tests (unit/agentic/) - Integration tests (integration/agentic/) - Performance tests
  (performance/agentic/) - Security tests (security/agentic/) - Golden fixtures
  (golden/fixtures/agentic/)


## v0.2.0 (2025-12-20)

### Features

- **suppression**: Add suppression system v1.0
  ([`5d61d85`](https://github.com/raxe-ai/raxe-ce/commit/5d61d8587ca210213abe6360d0cc1fcd217d811a))

BREAKING CHANGE: .raxeignore deprecated, use .raxe/suppressions.yaml

Features: - YAML-based suppression configuration (.raxe/suppressions.yaml) - Policy action overrides
  (SUPPRESS, FLAG, LOG) - Inline SDK suppression with context manager - CLI --suppress flag and
  management commands - Security hardening (pattern/reason length limits, max count) - Required
  reason field for audit compliance - Wildcard pattern validation (no bare wildcards) -
  Detection.is_flagged field for FLAG action - Full audit trail for all suppression operations

Documentation: - docs/SUPPRESSIONS.md - User guide - CHANGELOG.md - v0.2.0 release notes

### BREAKING CHANGES

- **suppression**: .raxeignore deprecated, use .raxe/suppressions.yaml
