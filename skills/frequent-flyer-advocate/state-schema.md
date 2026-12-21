# Complaint bank schema

`frequent-flyer-advocate` owns both UTF-8 Markdown files under
`~/.claude/complaint-bank/`. The directory may link to shared storage.

| File | Store | Incident fields |
| --- | --- | --- |
| `complaints.md` | airline (default) | Airline, Flight, Flight Date, Route |
| `hotel-complaints.md` | hotel | Brand, Property, Reservation, Stay Dates, Loyalty Status, Category |

## Record format

One pair of `COMPLAINTS_START` and `COMPLAINTS_END` comments surrounds the records.
Each starts with a numbered heading and carries an integer `schema_version`.
The current version is **1**.

```markdown
### #<id> — [<CATEGORY>] <incident>
- **Schema version**: 1
- **Date Filed**: <YYYY-MM-DD>
- **Passenger**: <passenger>
- **Severity**: <severity>
- **Summary**: <summary>
- **Outcome Requested**: <request>
- **Resolution**: PENDING
```

New records also include the incident fields above. Category appears in
the heading for both stores and in a hotel bullet. Values occupy one line.
Resolution Note is optional. Missing legacy fields remain unknown, except
that `pending` treats absent Resolution as PENDING. Each file allocates the
next ID after its highest existing ID. Gaps and order are preserved.

## Writer and reader contract

All access goes through [complaints-bank.py](scripts/complaints-bank.py).
The advocate writes with `file`, `update`, and `resolve`. Readers use `list`,
`pending`, or `check` with `--json`. Put `--store hotel` before the subcommand
for hotel records. Only this skill runs `migrate`. Other callers must stop
on an error and report unavailable history. Never hand-edit the files.

## Migration

Before importing shared state, hold writers and retain the original exports.
Verify both complaint files and the existing travel credits inventory are
in place and linked before proceeding. Directory readiness alone cannot
confirm a complete import. Never initialize an empty replacement.

Run the owner command in [Step 1](SKILL.md#step-1--bootstrap-the-storage)
once with writers held. It checks all existing bank files, including on
single-store installations, without creating missing files. For a two-file
import verify both filenames in `stamped` before releasing writers.
The credits inventory is outside this migration.

Only an absent version is legacy. Migration inserts the version bullet
after each legacy heading and preserves all existing bytes. It validates
both files before replacing either. Each changed file is replaced atomically
with a private file in the same directory. After interruption, keep writers
held and rerun. A current bank returns `changed: false` and zero stamps.

Ordinary operations refuse legacy records with `migration_required`.
Unknown, malformed, or duplicate versions return `unsupported_schema`.
Invalid boundaries or duplicate IDs return `invalid_bank`. These failures
exit 5. Stop and check the original export or install a compatible reader.
