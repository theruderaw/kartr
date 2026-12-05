# ADR-003: Authentication and passkeys

- Status: **Draft**
- Date: 2026-12-05
- Depends on: [ADR-002](ADR-002-filesystem-capabilities.md)

## Context

ADR-002 permits creation of new files but rejects conflicting writes. A mechanism for explicit human authorisation of exceptional overwrites has been discussed. The authentication and passkey design is held for further review.

## Proposed decision

- A conflicting creation request is refused and receives a conflict UUID.
- The operator invokes `kartr authorise <conflict-uuid>` on the local terminal.
- The CLI requires password verification before a passkey is issued.
- A cryptographically random seven-word passkey is generated at runtime, displayed and automatically copied to the clipboard.
- The passkey is single-use and validated by the backend.
- Proposed safeguards include binding the passkey to the conflict, target, existing revision and replacement content, expiring unused passkeys, and atomically consuming authorisation with the protected operation.

## Consequences

If accepted, the mechanism would distinguish ordinary creation from privileged overwrite authorisation. Passkeys must not become reusable credentials. The draft does not change the currently accepted create-only policy.

## Open items

- Authentication model, CLI password verification and credential storage.
- Passkey expiry, word list, verifier storage and attempt limits.
- Conflict lifecycle and concurrency semantics.
- Clipboard and transport security.
- Exact backend interfaces and failure responses.

This ADR is held in draft. No implementation or exceptional overwrite is authorised by it.
