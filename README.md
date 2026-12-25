# Geospatial Monitoring Dashboard Documentation Set

A set of documentation templates for a small web dashboard that maps humanitarian monitoring data, such as household assessments, post-distribution monitoring points and service facilities. The set was written for a working system and then made generic: hostnames, server paths, project names, record counts and contact details have been removed or replaced with placeholders.

Use it to document a similar system, or as a checklist of what a hand-over pack for a small monitoring dashboard should contain.

## Documents

| File | Audience | Content |
| --- | --- | --- |
| `01-architecture-overview.md` | Developers, MEAL leads | Components, data flow and where each part lives |
| `02-operations-runbook.md` | Whoever maintains the server | Install, restart, data refresh, backup, restore and rollback |
| `03-data-dictionary.md` | Analysts, developers | Fields in each map layer and summary file |
| `04-map-production-guide.md` | MEAL staff producing report maps | Three ways to produce report-grade maps and when to use each |
| `05-data-protection-note.md` | Data protection focal points | Personal data held, where, why, and controls |
| `06-change-log-template.md` | Maintainers | How to record changes and decisions |

Placeholders appear in square brackets, for example `[dashboard domain]` or `[app folder]`.

## Licence and citation

Released under the MIT License. Citation details are in `CITATION.cff`.
