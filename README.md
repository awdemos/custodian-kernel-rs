# custodian-kernel (Rust port)

<!-- product-intro-video -->
<a href="https://github.com/awdemos/custodian-kernel-rs/releases/download/intro-video/awdemos-custodian-kernel-rs-intro.mp4?v=3"><img src="https://github.com/awdemos/custodian-kernel-rs/releases/download/intro-video/awdemos-custodian-kernel-rs-preview.gif?v=3" alt="Custodian Kernel intro video preview (click for full video with sound)" width="100%"></a>

<p align="center"><a href="https://github.com/awdemos/custodian-kernel-rs/releases/download/intro-video/awdemos-custodian-kernel-rs-intro.mp4?v=3">Watch or download the intro video with sound (MP4)</a> | <a href="https://github.com/awdemos/custodian-kernel-rs/releases/download/intro-video/awdemos-custodian-kernel-rs-poster.jpg?v=3">Poster image</a></p>
<!-- /product-intro-video -->


A Rust implementation of the [custodian-kernel](https://github.com/KeyArgo/custodian-kernel) authority-and-spend kernel for AI agents. It sits outside the agent and checks each proposed action against a policy before the action runs.

> **Disclaimer:** This is beta software. Use it at your own risk. It is not a substitute for financial, legal, or safety review, and the maintainers assume no liability for decisions made by agents governed by this crate.

The model proposes. The kernel decides. The ledger records. The kill switch stops.

## What it does

The crate enforces spend and authority rules outside the agent's own process. An agent, or any caller, submits a `SpendRequest`. The kernel evaluates it against a loaded policy, the current authority state, the daily spend envelope (the maximum total spend allowed in a day), the kill-switch state, and opt-in gates such as margin or self-dealing checks. A band is a spend and authority level, for example `L0` for read-only work up to `L4` for larger amounts. It returns one of three verdicts:

- `Autonomous`: execute now, no human involved.
- `EscalationRequired`: over a cap or band rule, so human approval is needed.
- `Denied`: kill switch engaged, self-dealing detected, margin too low, or the policy explicitly denies.

Every executed, denied, escalated, or failed action can be written to an append-only SQLite audit log. Each autonomous action can produce a SHA-256 receipt whose fingerprint covers the function name, band, amount, description, verdict, reason, timing, output hash, and claim proof.

The crate is at version 0.1.0 and the API may change.

## Quick start

Prerequisites: Rust 1.85 or newer (the crate uses edition 2024). Persistence uses SQLite through SQLx, which is pulled in as a dependency; no separate database server is required.

From the repository root:

```bash
cargo test
cargo run --example basic
```

`examples/basic.rs` is the maintained example and shows the main entry points in one place. `setup_database` and `CustodianConfig::validate` create the directories they need automatically.

## Configuration

Environment variables, all optional:

| Variable | Default | Purpose |
|----------|---------|---------|
| `CUSTODIAN_STATE_DIR` | `./state` | Directory for local state (mostly advisory today) |
| `CUSTODIAN_POLICY_PATH` | `./policy.yaml` | YAML policy file |
| `CUSTODIAN_DATABASE_URL` | `sqlite:./state/custodian.db` | SQLite database URL |
| `CUSTODIAN_PENDING_TTL_SECONDS` | `600` | Pending approval time to live (reserved for a future approval backend) |

## Policy YAML

```yaml
version: "1.0"
default_band: L2
bands:
  L0:
    name: L0
    max_spend: 0
    requires_approval: false
    description: "read-only"
  L1:
    name: L1
    max_spend: 5.00
    requires_approval: false
  L2:
    name: L2
    max_spend: 50.00
    requires_approval: false
    daily_envelope: 200.00
  L3:
    name: L3
    max_spend: 500.00
    requires_approval: true
    approval_backend: none
    description: "always escalates"
  L4:
    name: L4
    max_spend: 1000.00
    requires_approval: true
    approval_backend: none
rules:
  - order: 0
    match:
      skill: stripe-refund
    assign_band: L3
margins:
  minimum_margin: 5.00
  minimum_margin_pct: 20.0
policies:
  no_self_dealing: true
escalation:
  timeout_seconds: 600
  on_timeout: deny
```

`load_policy` validates the full schema before returning a policy.

## Usage

### Evaluate a request directly

`policy::decide` evaluates a `SpendRequest` against an `AuthorityState` and a `Policy` and returns a `Decision` with a `Verdict` and a reason.

```rust
use custodian_kernel::{
    policy::{decide, minimal_policy, storage::NoopDailyEnvelopeStorage},
    types::{Band, SpendRequest, AuthorityState},
};

#[tokio::main]
async fn main() {
    let policy = minimal_policy(Band::L2, 50.0);
    let state = AuthorityState {
        band: Band::L2,
        per_action_cap: 50.0,
        session_cap: 500.0,
        spent_this_session: 0.0,
    };
    let request = SpendRequest::new(25.0, "api call");

    let decision = decide(
        &request,
        &state,
        &policy,
        None,
        &Default::default(),
        false,
        Some(&NoopDailyEnvelopeStorage),
    )
    .await
    .unwrap();

    println!("{:?}: {}", decision.verdict, decision.reason);
}
```

### Wrap a call with `govern_call`

`govern::govern_call` wraps an arbitrary async closure in a `GovernContext`, so the action only runs when the verdict allows it, and can write to an `AuditLog`.

```rust
use custodian_kernel::{
    audit::AuditLog,
    govern::{govern_call, GovernContext},
    policy::{minimal_policy, storage::NoopDailyEnvelopeStorage},
    setup_database,
    types::{Band, Context},
};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let pool = setup_database("sqlite:./state/custodian.db").await?;
    let audit = AuditLog::new(pool);

    let ctx = GovernContext::<'_, NoopDailyEnvelopeStorage>::new(None, None)
        .with_audit(&audit);

    let result = govern_call(
        "charge_customer",
        "Charge customer",
        Band::L2,
        50.0,
        25.0,
        ctx,
        None,
        &Context::new(),
        false,
        || async move { Ok(serde_json::json!({"id": "inv_123"})) },
    )
    .await?;

    println!("verdict: {}", result.verdict);
    Ok(())
}
```

### Use a session

`session::CustodianSession` tracks spend across a sequence of requests and enforces a band ceiling on sub-sessions.

```rust
use custodian_kernel::{
    policy::{minimal_policy, storage::NoopDailyEnvelopeStorage},
    session::CustodianSession,
    types::{Band, Context, SpendRequest},
};

#[tokio::main]
async fn main() {
    let policy = minimal_policy(Band::L2, 50.0);
    let mut session = CustodianSession::new(Band::L2, 50.0);

    let r = session
        .request(
            SpendRequest::new(25.0, "step 1"),
            &policy,
            Some(&NoopDailyEnvelopeStorage),
            None,
            &Context::new(),
            false,
        )
        .await
        .unwrap();

    assert!(r.ok());
    println!("{}", session.log());
}
```

`policy::minimal_policy` builds a small in-memory policy for tests and examples.

## Project status

This is an early port of the core model of the Python kernel, not a full reproduction. See the upstream repository for the original scope.

### What is ported

- `Band` / `AuthorityState` / `SpendRequest` / `Decision` / `Verdict`
- YAML policy loading and validation (`Policy`, `BandConfig`, `Rule`, `MatchCondition`, `EscalationConfig`)
- Policy evaluation: per-band caps, session caps, daily envelope, margin gate, self-dealing detection, automatic downgrade after a task (`band_after_task`), rule-based band assignment, and fail-closed handling when a band is missing
- `GovernContext` and the `govern_call` wrapper for running arbitrary async work under kernel control
- `CustodianSession` and sub-sessions with parent-band ceiling enforcement
- SQLite-backed `AuditLog` and `KillSwitch` with embedded migrations
- `GovernedReceipt` with a SHA-256 fingerprint and `verify()`
- Three bundled skill stubs (`http_get`, `shell_exec`, `stripe_refund_placeholder`)
- A typed error hierarchy

### What is not implemented (for now)

- **Human approval backends.** Upstream ships a `twilio_verify` backend that sends a code to an operator's phone and confirms it before allowing an escalated spend. That backend is not implemented here, and the `EscalationRequired` branch of `govern_call` returns without contacting anything. Adding one means implementing the `ApprovalBackend` trait, wiring it into the `EscalationRequired` branch of `govern_call`, and reading `band_cfg.approval_backend` from the policy. The schema already reserves `approval_backend: "twilio_verify" | "none"`, so no schema change is needed.
- **The wider skill set.** Only the three stubs above exist. Adding a skill means implementing its executor and declaring a band and description in the registry.
- **Claim verification.** The deterministic claim verifier (`CONTRADICTED` / `VERIFIED` / `UNVERIFIABLE`) from upstream is not ported.
- **Web framework middleware.** The upstream ASGI (Asynchronous Server Gateway Interface) middleware for FastAPI, Flask, and Starlette is not ported.
- **Persistence beyond SQLite.** Upstream persisted `authority.json` and `pending_approval.json` on disk. Here session spend is held in memory; only audit and kill-switch state go to SQLite.

## Architecture notes

- **Tokio + SQLx**: async runtime with SQLite for audit and kill-switch persistence.
- **Migrations**: `migrations/20250101000001_init.sql`, applied automatically by `setup_database`.
- **Seams**:
  - `DailyEnvelopeStorage` is the seam for spend-window queries. `SqliteDailyEnvelopeStorage` and `NoopDailyEnvelopeStorage` are the two shipped adapters.
  - `govern_call` is the seam for wrapping arbitrary agent actions.
  - Policy loading is a seam; `load_policy` validates the YAML before returning.

## Known gaps

1. No human approval backend. Adding Twilio Verify is the most natural next step.
2. Session spend is in-memory only, so restarting the process resets the session budget.
3. Automatic band downgrade is simplified: the port downgrades on any recorded session spend rather than tracking per-agent state with a time to live.

## Testing

```bash
cargo test
```

The integration tests live in `tests/integration_tests.rs`. They cover:

- Self-approval regression
- Autonomous, escalation, and denied verdicts
- Kill switch
- Receipt tamper detection
- Sub-session band ceiling
- SQLite audit log and kill-switch persistence
- Margin gate

## License

MIT
