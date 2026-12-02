# Haven Language v4.0 Specification & Standard Reference Manual
*Sovereign Innovations, Object-Oriented & Distributed Systems Edition*

**Haven (Heaven Language)** is a general-purpose, natural-English programming language engineered for mission-critical distributed systems, offline-first architectures, enterprise services, and digital continuity. It combines everyday English readability with advanced design-by-contract verification, deterministic finite state machines, fine-grained reactive signals, resilient circuit breakers, statistical anomaly detection, zero-dependency AI vector math, and tamper-evident Merkle state storage.

---

## 1. Natural English Grammar Core

| Concept | Haven Natural-English Syntax | Target Runtime Equivalent |
| :--- | :--- | :--- |
| **Contracts: Preconditions** | `require amount > 0 otherwise "Positive amount"` | `if not (amount > 0): raise ContractViolationError(...)` |
| **Contracts: Postconditions** | `ensure balance >= 0 otherwise "No overdraft"` | `if not (balance >= 0): raise ContractViolationError(...)` |
| **Contracts: Invariants** | `invariant system_ready otherwise "Faulted"` | `if not (system_ready): raise ContractViolationError(...)` |
| **State Machines** | `define state_machine Flow:` | Subclass of `StateMachine` with transition guards |
| **Reactive Signals** | `set c to Signal(10)` / `set d to Computed(fn)` | Fine-grained dependency tracking & reactivity |
| **Resilience / Circuit Breaker** | `@circuit_breaker(failure_threshold=3, recovery_time_s=2.0)` | Fail-fast protection & fallback routing |
| **Time-Series / Telemetry** | `set w to RollingWindow(capacity=50)` | Moving averages, percentiles, z-score anomaly detection |
| **AI / Vector Mathematics** | `cosine_similarity(v1, v2)` / `knn_search(...)` | Zero-dependency vector similarity and nearest neighbor |
| **Declarative Validation** | `Schema({"email": EmailRule()}).validate(data)` | Sanitization & structured field-level error mapping |
| **Merkle State Store** | `set ms to MerkleStore()` | Cryptographic SHA-256 state roots & integrity checks |
| **Interfaces & Contracts** | `define interface IOrderService:` / `define contract ...` | `class IOrderService(_abc.ABC):` with abstract methods |
| **Type-Safe Enums** | `define enum Priority: LOW, MEDIUM, HIGH, CRITICAL` | `class Priority(_enum.Enum):` |
| **Classes & Objects** | `define class BankAccount:` / `class VIP(Account):` | `class BankAccount:` / `class VIP(Account):` |
| **Constructors** | `define init(self, owner, balance=0.0):` | `def __init__(self, owner, balance=0.0):` |
| **Methods** | `define deposit(self, amount):` | `def deposit(self, amount):` |
| **Bind Variable** | `set user to "Alice"` / `let port be 8080` / `remember KEY as "val"` | `user = "Alice"` |
| **Multi-Variable Unpack** | `set [first, last] to ["Ada", "Lovelace"]` | `[first, last] = ["Ada", "Lovelace"]` |
| **Update Number** | `increase counter by 1` / `decrease quota by 5` | `counter += 1` / `quota -= 5` |
| **Output** | `say "Hello, {user}!"` / `show status` / `print "OK"` | `print(f"Hello, {user}!")` |
| **Repeat Loop** | `repeat 4 times:` (gives 1-based `iteration`) / `forever:` | `for iteration in range(1, 5):` / `while True:` |
| **Collection Loop** | `for each item in items:` / `for each i in range_of(1, 5):` | `for item in items:` |
| **Conditionals** | `whenever balance is at least 100:` / `unless offline:` | `if balance >= 100:` / `if not offline:` |
| **Loop Controls** | `stop` (break) / `skip` (continue) | `break` / `continue` |
| **Invariants & Checks** | `verify count >= 0 otherwise "Must be non-negative"` | `assert count >= 0, "Must be non-negative"` |
| **Error Recovery** | `try:` ... `on error as err:` / `recover:` / `always:` | `try:` ... `except Exception as err:` ... `finally:` |
| **Null-Coalescing** | `name or else "Guest"` | `_haven_coalesce(name, "Guest")` |
| **Durations & Sleep** | `wait 250 milliseconds` / `wait 2 seconds` / `wait 1 minute` | `_time.sleep(...)` |

---

## 2. Next-Gen Sovereign Concepts

### A. Contract-Driven Programming (Design by Contract)
Ensure mathematical and architectural correctness by declaring preconditions, postconditions, and class invariants natively in natural English:
```haven
define safe_vault_transfer(sender_balance, recipient_balance, amount):
    require amount is greater than 0 otherwise "Amount must be strictly positive"
    require sender_balance is at least amount otherwise "Insufficient funds"
    
    set new_sender to sender_balance - amount
    set new_recipient to recipient_balance + amount
    
    ensure new_sender + new_recipient is equal to sender_balance + recipient_balance otherwise "Value conservation violated"
    give back [new_sender, new_recipient]
```

### B. Deterministic Finite State Machines (`define state_machine`)
Declare workflow states, transition triggers, and state histories with zero external dependencies:
```haven
define state_machine OrderLifecycle:
    initial: "draft"
    states: ["draft", "paid", "shipped", "delivered", "cancelled"]
    
    transition pay: "draft" -> "paid"
    transition dispatch: "paid" -> "shipped"
    transition complete: "shipped" -> "delivered"
    transition cancel: ["draft", "paid"] -> "cancelled"

set order to OrderLifecycle()
order.transition("pay")
order.transition("dispatch")
say order.current_state  // "shipped"
```

### C. Fine-Grained Reactive Signals (`Signal`, `Computed`, `Effect`)
Automatic dependency tracking and cached computation:
```haven
set base_price to Signal(100)
set tax_rate to Signal(0.18)
set total_cost to Computed(lambda: base_price.value * (1.0 + tax_rate.value))

say total_cost.value  // 118.0
base_price.set(200)
say total_cost.value  // Automatically updates to 236.0!
```

### D. Distributed Resilience (`CircuitBreaker`, `@circuit_breaker`)
Prevent cascading failures across mesh and cloud microservices:
```haven
@circuit_breaker(failure_threshold=3, recovery_time_s=2.0, fallback=lambda *a: {"status": "CACHED_FALLBACK"})
define fetch_remote_metrics(node_url):
    give back fetch_json(node_url)
```

### E. Time-Series Windowing & Anomaly Detection (`RollingWindow`)
Compute streaming moving averages and detect statistical spikes (z-score testing):
```haven
set sensor to RollingWindow(capacity=100)
for each reading in telemetry_stream:
    sensor.add(reading)

set is_outlier to sensor.is_anomaly(current_temp, threshold_deviations=3.0)
whenever is_outlier:
    say "ALERT: Abnormal temperature spike detected!"
```

### F. Zero-Dependency Vector Mathematics & AI Semantic Search
Calculate cosine similarity, Euclidean distance, and execute k-Nearest Neighbor search over embeddings without NumPy or PyTorch:
```haven
set query_vec to [1.0, 0.9, 0.1]
set matches to knn_search(query_vec=query_vec, dataset=documents, vector_key="embedding", top_k=3)
say "Top Match: {matches[0]['title']} (Score: {matches[0]['_score']})"
```

### G. Declarative Schema Validation Engine
Validate and sanitize incoming HTTP payloads and data structures:
```haven
set user_schema to Schema({
    "username": StringRule(min_len=3, max_len=20),
    "email": EmailRule(),
    "age": NumberRule(min_val=18, max_val=120, is_integer=true),
    "role": ChoiceRule(["admin", "developer", "maintainer"])
})

set res to user_schema.validate(request_payload)
whenever not res.is_valid:
    say res.errors
```

### H. Cryptographic Merkle Key-Value State Store (`MerkleStore`)
Maintain local state with cryptographic verification and deterministic SHA-256 Merkle roots:
```haven
set config to MerkleStore()
config.set("network.port", 8080)
config.set("network.nodes", 8)
say config.root_hash()
verify config.verify_integrity() is equal to true
```

---

## 3. General-Purpose Standard Library Batteries

### 1. Math, Statistics & Trigonometry
- `sqrt(x)`, `power(base, exp)`, `abs_val(x)`, `floor(x)`, `ceil(x)`, `round_to(x, digits=0)`, `clamp(val, min, max)`
- `sin(x)`, `cos(x)`, `tan(x)`, `PI`, `EULER_E`
- `mean(coll)`, `median(coll)`, `variance(coll)`, `stdev(coll)`
- `range_of(start, end, step=1)`

### 2. HTTP & Web Networking
- `fetch_get(url, headers=None, timeout=10)` — Returns `{status, ok, text, json, headers}`
- `fetch_post(url, payload=None, headers=None, timeout=10)` — Handles JSON, form data, and raw bytes
- `fetch_json(url, headers=None, timeout=10)` — Directly returns parsed API JSON

### 3. Data Processing (JSON & CSV)
- `parse_json(text)` / `to_json(obj, indent=2)` / `to_compact_json(obj)`
- `read_csv(filepath)` — Reads CSV rows into a list of dictionaries
- `write_csv(filepath, rows, headers=None)` — Writes records to CSV file

### 4. Filesystem & OS Automation
- `current_directory()`, `list_directory(path=".")`
- `file_exists(path)`, `directory_exists(path)`, `create_directory(path)`, `delete_file(path)`
- `file_size(path)`, `file_extension(path)`, `file_name(path)`, `path_join(*parts)`
- `read_lines(path)`, `write_lines(path, lines)`
- `save <expr> to "<path>"`, `append <expr> to "<path>"`, `read text from "<path>" as <var>`
- `execute_command(cmd)` — Runs shell command, returning `{exit_code, ok, stdout, stderr}`

### 5. Cryptography, Hashing & Encodings
- `base64_encode(data)` / `base64_decode(data)`
- `hash_sha256(data)`, `hash_sha512(data)`, `hash_md5(data)`
- `url_encode(text)`, `url_decode(text)`

### 6. Regex & String Case Transformation
- `regex_match(pat, text)`, `regex_find(pat, text)`, `regex_find_all(pat, text)`, `regex_replace(pat, repl, text)`
- `snake_case(text)`, `camel_case(text)`, `kebab_case(text)`, `title_case(text)`

---

## 4. CLI Toolchain Commands

| Command | Purpose |
| :--- | :--- |
| `haven run <file.hvn>` | Execute Haven source file on the Haven VM |
| `haven test [dir/file]` | Run automated test suite with individual timing and summary |
| `haven new <project_name>` | Scaffold a complete professional Haven project with manifest & tests |
| `haven format <file.hvn>` | Clean and format Haven source code |
| `haven compile <file.hvn>` | Transpile Haven source to standard Python 3 |
| `haven lint <file.hvn>` | Validate syntax and AST compliance |
| `haven repl` | Launch supercharged interactive REPL with live evaluation |
| `haven info` / `--version` | Display enterprise runtime system report |
