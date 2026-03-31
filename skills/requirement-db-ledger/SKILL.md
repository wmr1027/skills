---
name: requirement-db-ledger
description: Maintain a requirement-level database impact ledger for backend development on existing projects. Use when analyzing unfamiliar business logic, tracing requirement-related data flow, reviewing AI-generated backend changes, or implementing changes that may affect database queries, writes, schema, ORM mappings, migrations, cache consistency, MQ consumers, scheduled jobs, or callback flows. The skill must identify involved tables and fields, explain their business meaning when possible, record CRUD precisely, and keep the ledger updated whenever coding work changes database behavior.
---

# Requirement DB Ledger

Maintain a requirement-scoped database impact document before and during backend work.
Use this skill to understand business logic in an unfamiliar codebase and to prevent database-related mistakes during vibecoding.

## Core outcome

Produce and maintain one ledger document for the current requirement that answers:

- Which tables are involved
- Which fields are involved
- What those fields mean in business terms
- Which reads and writes happen
- Where the evidence lives in code
- Which risks or unknowns remain

Prefer a correct, current ledger over a verbose work log.
Do not keep process diaries or per-edit AI activity logs.

## Workflow

### 1. Create or load the requirement ledger

Create or update a single file for the active requirement:

`docs/db-ledger/<requirement-slug>.md`

If the requirement name is unclear, derive a short slug from the feature or bug description.
If a relevant ledger already exists, extend it instead of creating a duplicate.

Before coding, ensure the ledger contains at least:

- Requirement name
- Requirement summary
- Initial list of related tables
- Initial list of related fields
- Initial evidence locations
- Open questions

Use `references/ledger-template.md` as the base template.

### 2. Discover the database surface area

Trace the requirement through the codebase.
Start from business entry points, then follow the read/write paths down to storage and side effects.

Look for evidence in:

- controllers, handlers, routers, RPC endpoints
- services, use cases, domain logic
- repositories, DAOs, mappers
- SQL XML files, query builders, ORM models, entities
- migrations, schema files, seed data
- scheduled jobs, consumers, event handlers, callbacks
- cache invalidation and cache population code
- MQ producers and consumers that cause database writes

Do not stop at the first matching SQL statement.
Continue until the main read path, write path, and downstream effects are mapped.

### 3. Record table-level understanding

For every relevant table, document:

- table name
- table purpose
- role in this requirement
- operation types involved: SELECT / INSERT / UPDATE / DELETE
- evidence locations in code
- notable risks or coupling

Use business language where possible.
Do not describe a table only in technical terms if the business purpose can be inferred from code or naming.

### 4. Record field-level understanding

For every field relevant to the requirement, document:

- fully qualified field name such as `order_info.status`
- business meaning
- how the field is used in this requirement
- whether it is read, inserted, updated, deleted, or used as a condition
- code evidence for that conclusion

Prioritize:

- primary keys and foreign keys
- status fields
- amount/count/value fields
- timestamps
- tenant, user, org, or business identifiers
- soft-delete fields
- audit fields
- fields that appear in conditions, joins, or branching logic

If a field meaning is uncertain, say so explicitly.

### 5. Maintain explicit CRUD sections

Keep separate sections for:

- SELECT
- INSERT
- UPDATE
- DELETE

Do not summarize writes vaguely.
For UPDATE and DELETE, record the condition and intended effect whenever evidence exists.
For DELETE, distinguish clearly between physical delete and logical delete.

When SQL is generated indirectly through ORM or builder APIs, still map it to CRUD behavior in the ledger.

### 6. Update the ledger during coding work

Whenever coding work changes database behavior, update the ledger immediately.
This includes newly discovered or newly modified:

- tables
- fields
- query conditions
- inserted columns
- updated columns
- deleted rows or soft-delete behavior
- join relationships
- transaction boundaries
- cache and DB consistency rules
- asynchronous write paths

Do not wait until the end to backfill the ledger from memory.

### 7. Reconcile before finishing

Before considering the task complete, compare the ledger with the actual code changes.

Verify that:

- every DB-related code change appears in the ledger
- every listed table and field has evidence or is marked uncertain
- CRUD classification matches the code
- side effects outside the main repository layer are covered
- risks and unknowns are still accurate

Use `references/review-checklist.md` before final delivery.
Use `references/evidence-rules.md` whenever certainty is ambiguous.

## Mandatory rules

- Do not modify database-related code before creating or updating the requirement ledger.
- Update the ledger immediately when discovering a new table, field, query, write path, or side effect.
- Record CRUD explicitly. Never describe write behavior only in general prose.
- Explain each relevant field in business terms when evidence exists.
- Mark uncertain claims as `Hypothesis` or `Needs confirmation`; do not present guesses as facts.
- Reconcile the ledger against the final code state before finishing.
- Prefer fewer high-signal entries over noisy low-value notes, but do not omit relevant tables or fields.

## Evidence rules

Use three confidence levels in the ledger when needed:

- `Confirmed`: directly supported by code, SQL, schema, or tests
- `Hypothesis`: inferred from naming, call chains, nearby logic, or incomplete evidence
- `Needs confirmation`: cannot be confirmed reliably from the current repository

Prefer direct evidence such as:

- SQL statements
- mapper XML or annotations
- repository or DAO methods
- migration files
- entity/model definitions
- tests that assert read/write behavior

If no direct evidence exists, state the uncertainty plainly.
Do not guess field meaning just because names look familiar.

## Output requirements

The maintained ledger should make it easy for a human reviewer to answer:

- Did the agent identify the full database impact of this requirement?
- Are all important fields explained?
- Are all reads and writes made explicit?
- Are risky or unclear parts clearly marked?

Keep the document concise, reviewable, and requirement-scoped.
Read the reference files as needed rather than expanding this file with long templates.
