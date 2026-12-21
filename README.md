# gtm-ops-templates

Three generic templates for running GTM data work consistently: a Clay table naming convention, a build SOP, and a data quality tracker.

Written from scratch as starting points. They contain no client or employer material; adapt the names, fields and thresholds to your own team.

## Why it exists

Data pipelines get hard to hand over when tables are named inconsistently, builds are undocumented, and quality problems live in someone's head. These templates are the minimum structure I would put in place on day one.

## How to use

Copy the file you need into your own docs or sheet and edit it. No tooling required.

| Template | Use it when | File |
|---|---|---|
| Clay table naming convention | A workspace has more than one builder or more than a handful of tables | `templates/clay-table-naming-convention.md` |
| Build SOP template | You are about to build or hand over a pipeline and want one repeatable document | `templates/build-sop-template.md` |
| Data quality tracker | You need to log, triage and close data issues over time | `templates/data-quality-tracker.csv` |

The tracker is a CSV so it opens in Excel or Google Sheets. Its columns are listed at the bottom of the SOP.

## Licence

MIT.
