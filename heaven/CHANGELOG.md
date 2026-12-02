# Haven (Heaven Language) Changelog

Release history for **Haven**, the general-purpose, natural-English programming language.

---

## [v4.0.0] — 2026-11-18 — Sovereign Innovations & Advanced Concepts Edition

### Added
- **Contract-Driven Programming (Design by Contract)**:
  - `require <condition> otherwise "<message>"`: Runtime precondition verification.
  - `ensure <condition> otherwise "<message>"`: Runtime postcondition verification.
  - `invariant <condition> otherwise "<message>"`: State invariant verification.
  - `ContractViolationError`: Precise error reporting on contract breaches without `-O` bypass.
- **Deterministic Finite State Machines (`define state_machine <Name>:`)**:
  - Declarative state machine syntax with `initial:`, `states:`, and `transition <event>: <from> -> <to>`.
  - Built-in `StateMachine` runtime engine with guard expressions, `can_transition()`, `history()`, and `on_transition()` event listeners.
- **Fine-Grained Reactive Signals (`Signal`, `Computed`, `Effect`)**:
  - Built-in reactive primitives with zero third-party dependencies.
  - `Signal(initial_value)`: Track value mutations and notify active subscribers.
  - `Computed(calculation_fn)`: Memoized reactive values with automatic dependency tracking.
  - `Effect(side_effect_fn)`: Automatic execution on dependent signal mutations.
- **Distributed Resilience & Circuit Breaker Pattern (`CircuitBreaker`, `@circuit_breaker`)**:
  - `CLOSED`, `OPEN`, and `HALF_OPEN` state handling.
  - Configurable `failure_threshold`, `recovery_time_s`, and fallback execution to prevent cascading faults.
- **Time-Series Windowing & Statistical Anomaly Engine (`RollingWindow`)**:
  - Fixed-capacity sliding window for real-time telemetry, IoT, and edge sensors.
  - Built-in `mean()`, `median()`, `variance()`, `stdev()`, `min()`, `max()`, `percentile()`, and moving averages.
  - Statistical z-score outlier detection (`is_anomaly()`).
- **Zero-Dependency Vector Mathematics & AI Semantic Search**:
  - `cosine_similarity(vec_a, vec_b)`, `euclidean_distance(vec_a, vec_b)`, `manhattan_distance(vec_a, vec_b)`.
  - `dot_product()`, `vector_magnitude()`, `vector_normalize()`.
  - `knn_search(query_vec, dataset, vector_key, top_k)` for nearest-neighbor document retrieval without NumPy/PyTorch.
- **Declarative Schema Validation & Sanitization Engine**:
  - `Schema`, `StringRule`, `NumberRule`, `EmailRule`, `ChoiceRule`, and `ValidationResult`.
  - Comprehensive field-level error mapping and data sanitization.
- **Cryptographic Merkle Key-Value State Store (`MerkleStore`)**:
  - Local state store with SHA-256 Merkle root recalculation on mutation.
  - `verify_integrity()` validating tamper-evident state proofs.
- **New Flagship Example Suite**:
  - `heaven/examples/11_sovereign_innovations_and_advanced_concepts.hvn` (100% verified across all 8 innovations).

---

## [v3.5.0] — 2026-11-18 — Enterprise Full-Stack Edition

### Added
- **Interfaces & Abstract Contracts**: `define interface <Name>:` / `define contract <Name>:` with `@abstractmethod`.
- **Type-Safe Enums**: `define enum <Name>:` with automatic value mapping.
- **Enterprise Decorators**: `@memoize`, `@retry(attempts, delay_ms)`, `@timed`, `@singleton`, `@deprecated`.
- **Fluent Stream API**: `Stream(items)` with chaining: `.filter()`, `.map()`, `.sort()`, `.unique()`, `.take()`, `.chunk()`, `.reduce()`.
- **Dependency Injection Container**: `ServiceContainer` for singleton and factory inversion-of-control.
- **Process Event Bus**: `EventBus.on(event, handler)` and `EventBus.emit(event, data)`.
- **Embedded SQLite Database**: `SqliteDatabase` active record with `.execute()`, `.query()`, `.insert()`.
- **Async Concurrency**: `async_task(fn)` and `run_parallel(tasks)` returning `FutureTask`.
- **Template Engine**: `render_template(template_str, context)` with `{{key}}` substitution.
- **Multi-line Chaining**: Preprocessor auto-continuation for lines starting with `.` or `|>`.
- **Flagship Example Suite**: `heaven/examples/10_enterprise_java_php_features.hvn`.

---

## [v3.0.0] — 2026-11-18 — General-Purpose Enterprise Edition

### Added
- **Full Object-Oriented Programming (OOP)**:
  - `define class ClassName:` and `class ClassName(Base):` syntax for domain modeling.
  - Automatic constructor mapping: `define init(self, ...):` translates to `def __init__(self, ...):`.
  - String representation mapping: `define to_string(self):` translates to `def __str__(self):`.
  - Property access in assignments: `set self.field to val` and `increase self.field by amount`.
  - Multi-variable unpacking: `set a, b to [10, 20]`.
- **General-Purpose Built-in Batteries (Zero External Dependencies)**:
  - **Math & Statistics**: `sqrt`, `power`, `sin`, `cos`, `tan`, `abs_val`, `floor`, `ceil`, `round_to`, `clamp`, `mean`, `median`, `variance`, `stdev`, `range_of`, `PI`, `EULER_E`.
  - **HTTP & Web Networking**: `fetch_get`, `fetch_post`, `fetch_json` built on standard library `urllib.request` with automatic JSON parsing and header handling.
  - **Data Processing**: `parse_json`, `to_json`, `to_compact_json`, `read_csv`, `write_csv`.
  - **Filesystem & OS Automation**: `current_directory`, `list_directory`, `file_exists`, `directory_exists`, `create_directory`, `delete_file`, `file_size`, `file_extension`, `file_name`, `path_join`, `read_lines`, `write_lines`, `execute_command`.
  - **Date & Time Utilities**: `current_date`, `current_time`, `current_timestamp`, `format_timestamp`, `parse_date`.
  - **Cryptography & Encodings**: `base64_encode`, `base64_decode`, `hash_sha256`, `hash_sha512`, `hash_md5`, `url_encode`, `url_decode`.
  - **Regex & String Casing**: `regex_match`, `regex_find`, `regex_find_all`, `regex_replace`, `snake_case`, `camel_case`, `kebab_case`, `title_case`.
  - **Enriched `_HavenStr` Object Methods**: `.to_snake_case()`, `.to_camel_case()`, `.to_kebab_case()`, `.to_title_case()`, `.to_base64()`, `.from_base64()`, `.to_int()`, `.to_float()`, `.sha256()`.
- **Enterprise Project Scaffolding Tool (`haven new <project_name>`)**:
  - Scaffolds complete project structure with `haven.json` manifest, `src/main.hvn`, `tests/test_main.hvn`, and `README.md`.
- **Code Formatter (`haven format <file.hvn>`)**:
  - Cleans up indentation, removes trailing whitespace, and normalizes file structure.
- **Enterprise Runtime Report (`haven info` / `--version`)**:
  - Comprehensive runtime report showing platform architecture, CPython VM version, and battery breakdown.
- **Interactive REPL Expansion**:
  - Added `:modules` command displaying all standard library batteries.
  - Added `:info` command for live system diagnostics.
- **New Flagship Example Suites**:
  - `heaven/examples/08_general_purpose_classes_and_oop.hvn`
  - `heaven/examples/09_data_processing_and_networking.hvn`

---

## [v2.5.0] — 2026-11-18 — Pattern Matching & Functional Pipelines

- Added `inspect / when / otherwise` pattern matching.
- Added functional collection transformers (`filter_by`, `map_by`, `take_first`, `sort_by`, `unique_items`, `sum_all`, etc.).
- Added durable record functional evolution (`copy record with (...)`).
- Added Write-Ahead Log checkpointing (`checkpoint record into ledger`).
- Added natural duration timers (`wait N milliseconds`).
- Added safe null-coalescing (`or else`).
- Added natural file I/O statements (`save`, `append`, `read text from`).
- Added automated test runner (`haven test`).

---

## [v2.0.0] — 2026-11-12 — Natural-English Syntax & Continuity VM

- Initial release of Natural English syntax (`set ... to`, `repeat N times:`, `whenever ...:`, `give back`, etc.).
- Pipelines (`|>`) with `_` placeholder.
- Immutable durable records (`durable record`).
- Digital continuity primitives (`PNCounter`, `ContinuityLedger`, `ZeroIntentLoss`).

---

## [v1.0.0] — 2026-10-15 — Universal 20-OS Binary Distribution

- Multi-OS standalone packages across Windows, Linux, macOS, BSD, Android, and WebAssembly.
