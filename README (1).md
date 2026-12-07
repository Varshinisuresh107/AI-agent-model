# AI Agent Threat Model Workspace

> Project 4 portfolio deliverable: threat modeling an internal IT support AI agent.

## Project overview

This workspace documents the security posture of an AI agent that reads employee emails, searches a vetted internal knowledge base, resets passwords, and updates ITSM tickets. The analysis is self-contained and uses explicit assumptions instead of live privileged integrations.

## Scenario architecture

The system is organized across four trust boundaries: external employee input, agent-to-retrieval, agent-to-privileged tools, and agent-to-memory/logs. The agent uses a scoped tool broker and every high-impact action is designed for human confirmation.

## OWASP ASI mapping

Eight findings are mapped to ASI01, ASI02, ASI03, ASI04, ASI06, ASI08, ASI09, and ASI10. The highest-risk vectors are indirect prompt injection and confused-deputy privilege abuse.

## Least-agency principles

1. Credential resets require human approval.
2. The agent cannot both open and close the same ticket.
3. Wildcard and forest-admin permissions are removed.
4. Tool calls are rate-limited, auditable, and bounded by a state machine.

## Limitations & assumptions

- No live mailbox, IAM, HRIS, or ServiceNow connection is enabled.
- Identity verification is modeled as signed claims and enterprise mail authentication.
- Risk ratings are qualitative and should be revalidated with production telemetry.

## Setup & verification

Open the workspace, inspect each register, and export the report or README for portfolio review. Use the architecture inspector to trace a component's inputs, credentials, failure modes, and ASI mappings.
