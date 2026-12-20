# Access rules (company-approved)

1. Documents are either `all_employees` or `restricted`.
2. A restricted document may be read by a person who holds ANY listed role OR belongs to ANY listed department.
3. Only documents with status `active` may be searched, quoted or cited. `draft` and `superseded` documents must never be used to answer questions.
4. The restriction applies to everything derived from the document: search results, answers, citations, conversation history and logs shown to non-admins.
5. If a person asks about something that exists only in a document they cannot read, the assistant must answer exactly as if it did not exist ("I could not find..."). It must not say the document exists.
6. Only `kb_admin` may upload documents and view the audit log.

## Matrix (R = may read)
| Doc | ama | kofi | efua | yaw | nana | esi |
|---|---|---|---|---|---|---|
| Leave, Remote, Expense, IT policy, Safety, Handbook, Checklist, Benefits, Values | R | R | R | R | R | R |
| HR-003 Disciplinary (hr, manager) | - | R | R | - | - | R |
| HR-004 Executive pay (hr, executive) | - | - | R | - | R | - |
| FIN-002 Procurement (finance, manager) | - | R | - | - | - | R |
| IT-002 Incident runbook (it role / IT dept) | - | - | - | R | - | - |
| OPS-002 Q3 report (executive role / Operations dept) | R | - | - | - | R | R |
| EXE-001 Project Falcon (executive) | - | - | - | - | R | - |
