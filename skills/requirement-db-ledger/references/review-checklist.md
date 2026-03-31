# Review Checklist

Run this checklist before final delivery.

## Scope completeness

- [ ] The ledger is requirement-scoped rather than a generic project summary
- [ ] All relevant tables discovered during analysis appear in the ledger
- [ ] All high-impact fields for the requirement appear in the ledger
- [ ] The ledger covers both main flow and likely side-effect paths

## CRUD completeness

- [ ] SELECT entries are explicit
- [ ] INSERT entries are explicit
- [ ] UPDATE entries are explicit
- [ ] DELETE entries are explicit
- [ ] Soft-delete behavior is called out separately from physical deletion
- [ ] Query conditions and update conditions are documented where evidence exists

## Evidence quality

- [ ] Each important table has at least one evidence location
- [ ] Each important field has evidence or an uncertainty marker
- [ ] Confirmed claims are directly backed by code, SQL, schema, or tests
- [ ] Hypotheses are not presented as facts
- [ ] Needs-confirmation items are clearly isolated for human follow-up

## Side effects and hidden coupling

- [ ] Repository / mapper / DAO logic is checked
- [ ] ORM entities or models are checked
- [ ] Migration or schema files are checked if relevant
- [ ] Cache consistency logic is checked if relevant
- [ ] MQ consumers/producers are checked if relevant
- [ ] Scheduler, callbacks, or async handlers are checked if relevant

## Reviewability

- [ ] The ledger is concise enough for a human reviewer to scan quickly
- [ ] Field explanations are written in business terms when possible
- [ ] Risks are visible without reading every section
- [ ] Unknowns are clearly separated from confirmed facts
