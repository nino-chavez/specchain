---
status: source-reviewed
date: 2026-08-02
---

# Specchain as an implementation control

## Decision

Use Specchain after a product or strategy decision has a bounded specification
and an approved implementation scope. Do not use it to convert research,
prototype output, or agent confidence into product authority.

Specchain organizes the path from a feature brief through requirements,
specification, tasks, implementation, remediation, and verification. Work
Library preserves the decisions and evidence that authorize that path.

## What it contributes

The repository provides:

- staged specification and implementation commands;
- execution profiles for different depth and delegation needs;
- structured progress state and crash recovery;
- conflict detection for concurrent specifications;
- a capped verifier-to-implementer remediation loop;
- bidirectional traceability between source intent, tasks, reports, and code;
- stack-specific standards; and
- a worked user-profile example.

These mechanics make agent-assisted implementation easier to recover and audit.
They do not prove that the feature should exist or that a passing verifier
represents user acceptance.

## Work Library handoff

```text
Approved decision and evidence
  → bounded product and UX specification
  → Specchain tasks and implementation
  → mechanical and human verification
  → source lifecycle update
  → new exact Work Library revision
```

A case should not advance because an implementation report exists. It advances
when the owning source records the resulting evidence and authority state.

## Install-state correction

The repository package is named `create-specchain`, but a registry check on
August 2, 2026 returned `404 Not Found`. The current supported setup path is the
repository's `setup.sh` flow. The `npx create-specchain` path remains planned
until a published package can be fetched and cold-installed.

## Evidence boundary

The repository and self-tests establish the workflow shape and its deterministic
checks. They do not establish adoption, production-outcome improvement, or the
quality of every agent-produced specification and implementation.
