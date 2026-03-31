# Evidence Rules

Use this file when deciding how strong a claim should be.

## Confidence levels

### Confirmed

Use `Confirmed` when the statement is directly supported by at least one of:

- SQL statements
- mapper XML
- ORM annotations or generated queries with clear behavior
- repository / DAO code
- migration files
- schema definitions
- tests that prove the read/write path
- runtime logs or traces if they are available in the task context

Examples:

- A mapper XML updates `order_info.status`
- A repository method inserts into `refund_record`
- A migration adds `coupon_id` to `user_benefit`

### Hypothesis

Use `Hypothesis` when the statement is inferred but not proven directly.

Common reasons:

- naming strongly suggests a meaning but no direct comment or usage confirms it
- a call chain suggests a write path but the underlying implementation is not visible
- a field appears in a branch condition and likely acts as a status flag, but there is no direct business explanation

Examples:

- `biz_type` likely distinguishes order scenarios, but the codebase does not define the enum clearly
- `deleted` likely indicates logical deletion based on common patterns, but no explicit delete path has been found yet

### Needs confirmation

Use `Needs confirmation` when the repository alone cannot support a reliable conclusion.

Common reasons:

- the field meaning depends on external systems or undocumented business rules
- the write happens in another service or repository not available in the current task
- the observed code is contradictory or incomplete

Examples:

- a status transition is triggered by an external callback whose implementation is missing
- a field is populated but the business meaning is not documented anywhere in the code

## Evidence preferences

Prefer stronger evidence over weaker evidence in this order:

1. SQL / mapper / repository implementation
2. schema / migration definitions
3. tests
4. service-layer usage
5. naming inference

When stronger evidence becomes available, replace weaker assumptions.

## Writing rules

- State evidence plainly.
- Keep claims proportional to the evidence.
- Do not turn familiarity with common backend patterns into fake certainty.
- If two possible interpretations exist, list both and mark the uncertainty.
- If the code suggests a side effect but the destination is unclear, record the side effect as a hypothesis instead of omitting it.
