# Build SOP: [Pipeline name]

| Field | Value |
|---|---|
| Owner | |
| Reviewer | |
| Version | v1 |
| Last updated | |
| Status | Draft / In review / Live |

## 1. Purpose
One or two sentences: what problem this pipeline solves and for whom.

## 2. Inputs and outputs
| | Source or destination | Format | Frequency |
|---|---|---|---|
| Input | | | |
| Output | | | |

## 3. Architecture
Short description of the tables or workflows involved, in order. Add a diagram link if one exists.

| Step | Table or workflow | What it does | Depends on |
|---|---|---|---|
| 1 | | | |

## 4. Rules and logic
Filters, scoring, routing and dedupe rules written in plain language. Link to any config file.

## 5. Credentials and access
List the credentials by name only, never values. Say who can rotate them.

## 6. Cost
Estimated credits or API calls per run and per month, and the assumption behind the estimate.

## 7. Testing
- [ ] Ran on a small sample with known answers
- [ ] Edge cases covered (blank fields, duplicates, bad formats)
- [ ] Output checked in the destination system

## 8. Monitoring and failure handling
What to watch, where alerts go, and what to do when it fails.

## 9. Handover
How to pause it, how to roll back, and who to ask.

## Appendix: data quality tracker columns
`issue_id`, `date_found`, `table_or_workflow`, `field`, `issue_type`, `severity`, `rows_affected`, `owner`, `status`, `resolution`, `date_closed`
