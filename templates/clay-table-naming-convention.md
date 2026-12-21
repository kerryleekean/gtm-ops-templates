# Clay table naming convention (template)

## Pattern

```
[env]_[project]_[object]_[purpose]_v[n]
```

| Part | Meaning | Examples |
|---|---|---|
| env | Where it runs | `dev`, `prod` |
| project | Short project or campaign code, lowercase | `inbound`, `reactivation` |
| object | The record type in the table | `people`, `companies`, `leads` |
| purpose | What the table does | `intake`, `enrich`, `score`, `export` |
| v[n] | Version, incremented on breaking change | `v1`, `v2` |

Example: `prod_inbound_leads_score_v2`

## Column naming

- snake_case, no spaces.
- Prefix by source so origin is obvious: `src_` raw input, `enr_` enrichment output, `calc_` formulas, `out_` fields sent downstream.
- Booleans start with `is_` or `has_`.
- Never rename a column that feeds another table without updating the SOP.

## Rules

1. One purpose per table. Split intake, enrichment and export into separate tables.
2. Name the owner and the SOP link in the table description.
3. Retire, do not delete: prefix with `old_` and the date until the owner confirms nothing depends on it.
4. Test tables use `dev_`; they are never connected to production destinations.

## Checklist before a table goes to prod

- [ ] Name follows the pattern
- [ ] Description has owner and SOP link
- [ ] Column prefixes applied
- [ ] Credit usage estimated for the expected row volume
