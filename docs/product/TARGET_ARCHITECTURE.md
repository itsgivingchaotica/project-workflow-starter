# Target architecture — <PROJECT NAME>

**Status:** Draft
**Stage:** 0.5 (backend shape) · **Level:** L<n> (D-001) · **Issue/PR:** —

Intended design. Each part is labelled **built** or **designed**. The as-built record is [ARCHITECTURE.md](../ARCHITECTURE.md).

## 1. Domain model

| Entity | Belongs to | Key fields | Lifecycle | Built? |
|---|---|---|---|---|
| | user | | created → archived | designed |

**Ownership root:** every query starts at …
**Reference data:** …

## 2. Sources of truth

| Figure or status shown to users | Computed in | Never computed by |
|---|---|---|
| | `Service` | the model |

## 3. Data flow
Import/sync, background jobs, real-time vs batch, idempotency and duplicates.

## 4. Components and hosting

| Component | Choice at L<n> | What changes at L<n+1> | Decision |
|---|---|---|---|
| Client | | | D-0nn |
| API | | | |
| Database | | | |
| Auth | | | |
| Background jobs | | | |
| AI services | | | |
| Hosting / regions | | | |
| CI / environments | | | |
| Monitoring / backups | | | |

## 5. Scalability notes

| Expected load at this level | First bottleneck we expect | Planned answer |
|---|---|---|
| | | |

## 6. Security and privacy
Auth, ownership checks, secrets, what's never logged.
