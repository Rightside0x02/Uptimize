# Security and data protection

Uptimize handles payroll and financial records, so the rules here matter before any client's data is loaded.

## Secrets

- All credentials live in `.env` on the host. `.env` is ignored by git.
- Never commit API keys, database keys, bot tokens, tunnel tokens or project identifiers.
- Before the first code commit, search every file for keys: `git grep -nE "sk-|eyJ|service_role|token"`.
- Rotate any key that has ever been pasted into a chat, a note or a commit.

## Database access

- Row-level security is enabled on all 10 tables, with read-access policies for the dashboard (build log, 14 June 2026).
- On 8 June 2026 the database provider reported one table without row-level security. The 14 June build log records it as fixed. Re-run the provider's security advisor to confirm.
- The dashboard must only ever use the public (anon) key. The service-role key stays on the host.

## Client separation (design, not yet built)

- Every record carries a client identifier and every query is scoped to it.
- Each client has their own storage bucket or top-level folder.
- Each client has their own Discord category with role-based permissions.

The current build serves one test client. Do not onboard a second client until the client identifier and matching row-level security policies are in place.

## Human review

Low-confidence results go to a person before they are trusted. Payroll summaries are reviewed before they are final.

## Privacy law

The Philippine Data Privacy Act of 2012 (RA 10173) applies to payroll and financial records. Before the first client:

- Sign a data processing agreement with the client.
- Record what personal data is stored, where, and for how long.
- Decide who at Uptimize can see client data.
- Confirm whether registration with the National Privacy Commission applies.

These four items are a starting list, not legal advice. Have a lawyer confirm them.

## Client documents

Never commit client documents to this repository. `uploads/`, `processed/` and `samples/private/` are ignored by git.
