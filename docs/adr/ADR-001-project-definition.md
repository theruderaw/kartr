# ADR-001: Project definition

- Status: **Accepted**
- Date: 2026-12-05

## Context

AI systems can reason about operations without necessarily owning or controlling the resources on which those operations execute. Kartr establishes a locally controlled execution boundary independent of a particular model.

## Decision

Kartr is a self-hosted, model-independent execution and orchestration platform written in Python.

Its governing principle is: intelligence is interchangeable; execution is sovereign.

- Execution and resource access are controlled by Kartr rather than by the inference provider.
- Operations are explicitly defined and permissions are enforced by the application.
- Execution is auditable and persistent state remains under local control.
- Skills, documentation and execution are separate concerns.
- MCP is the initial AI-facing interface. Kartr does not require its own AI inference layer.

Version 1 is restricted to the filesystem capabilities defined in [ADR-002](ADR-002-filesystem-capabilities.md). Personalisation and research/study are motivating use cases, not additional grants of authority.

## Consequences

Kartr can remain independent of a particular AI client. The initial scope does not include general-purpose orchestration or arbitrary execution.

## Open items

- Whether Kartr needs a public SDK.
- Hosting and connectivity between the AI-facing interface and the local execution backend.
- Authentication and privileged operations, pending [ADR-003](ADR-003-authentication-and-passkeys.md).
