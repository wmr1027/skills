# Requirement DB Ledger Template

## 1. Requirement information

- **Requirement name:**
- **Requirement slug:**
- **Summary:**
- **Current status:** Analysis / In progress / Done / Needs confirmation
- **Last updated:**

## 2. Impact overview

### Involved tables
- `table_name`

### Involved fields
- `table_name.field_name`

### Operation types
- SELECT
- INSERT
- UPDATE
- DELETE

### Risk level
- Low / Medium / High

## 3. Table-level analysis

### Table: `table_name`
- **Confidence:** Confirmed / Hypothesis / Needs confirmation
- **Purpose:**
- **Role in this requirement:**
- **Operations involved:** SELECT / INSERT / UPDATE / DELETE
- **Evidence:**
  - `path/to/file`
  - `Class.method`
- **Risks / coupling:**

#### Relevant fields

##### `table_name.field_name`
- **Confidence:** Confirmed / Hypothesis / Needs confirmation
- **Business meaning:**
- **Usage in this requirement:**
- **CRUD role:** Read / Insert / Update / Delete / Condition / Join key
- **Evidence:**
  - `path/to/file`

## 4. CRUD details

### SELECT
| Table | Fields | Conditions / joins | Code location | Purpose |
|---|---|---|---|---|

### INSERT
| Table | Fields | Value source | Code location | Purpose |
|---|---|---|---|---|

### UPDATE
| Table | Fields | Conditions | New value / rule | Code location | Purpose / impact |
|---|---|---|---|---|---|

### DELETE
| Table | Type | Conditions | Code location | Purpose / risk |
|---|---|---|---|---|

> Type must say `Physical delete` or `Logical delete`.

## 5. Data flow

1. Entry point:
2. Read path:
3. Validation / branching fields:
4. Write path:
5. Downstream effects:
   - Cache
   - MQ
   - Scheduled jobs
   - Callbacks
   - Search index
   - Other side effects

## 6. Risks and open questions

### Risks
- 

### Needs confirmation
- 

### Hypotheses
- 

## 7. Final review checklist

- [ ] All relevant tables are listed
- [ ] All relevant key fields are listed
- [ ] Each important field has a business explanation when evidence exists
- [ ] SELECT behavior is recorded
- [ ] INSERT behavior is recorded
- [ ] UPDATE behavior is recorded
- [ ] DELETE or soft-delete behavior is recorded
- [ ] Mapper / repository / DAO layer has been checked
- [ ] Entity / model / schema definitions have been checked
- [ ] Cache / MQ / scheduler / callback side effects have been checked
- [ ] Risks are marked
- [ ] Uncertainties are marked as Hypothesis or Needs confirmation
