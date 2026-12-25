# Change Log

Record every change that affects how the system works, what data it shows or how it is run. Newest entries go at the top.

## How to write an entry

Give the date, what changed, why, who made the change, and how to undo it. Mention any data refresh, including the number of records mapped and dropped. Leave out passwords, keys and personal data.

## Entry template

### [YYYY-MM-DD] Short title

- Change: what was changed
- Reason: the problem or request behind it
- Files or settings affected:
- Data refresh: records read, mapped, dropped (if any)
- Tested by:
- Rollback: how to reverse it

## Example

### 2026-03-02 Added density maps to the batch set

- Change: the batch script now draws density maps for follow-up priority
- Reason: reviewers asked for a clearer view of clusters than point maps give
- Files or settings affected: `scripts/generate_report_maps.py`
- Data refresh: none
- Tested by: [name or role]
- Rollback: restore the previous script from `rollback/2026-03-02`
