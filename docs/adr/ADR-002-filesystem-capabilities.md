# ADR-002: Filesystem capabilities

- Status: **Accepted**
- Date: 2026-12-05
- Depends on: [ADR-001](ADR-001-project-definition.md)

## Context

Kartr must allow AI clients to consume dedicated inputs and persist outputs, including research and study documents, without granting general filesystem access.

## Decision

- **Read:** Only dedicated, explicitly declared files are readable.
- **Create:** Undeclared files may be created only within the permitted filesystem boundaries. Creation must target a new file.
- **Conflict:** If a target already exists, refuse creation without modifying the existing file. Creation must not silently overwrite a file, including under concurrent requests.
- **Excluded:** General directory discovery, arbitrary reads, deletion, movement and shell execution are not v1 capabilities.
- **Overwrite:** Any exceptional authorisation mechanism is deferred to [ADR-003](ADR-003-authentication-and-passkeys.md). Until that decision is accepted, overwriting remains prohibited.

## Consequences

Creating a file does not automatically grant permission to read it. Existing documents are protected from unapproved replacement. Filesystem capability checks must be enforced by the backend, not merely by AI-facing instructions.

## Open items

- Declaration and permitted output boundary configuration.
- Concrete path validation and atomic creation implementation.
- Updating existing Personalisation state is not authorised by this ADR; its write semantics require a subsequent decision.
