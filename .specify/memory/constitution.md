<!-- SYNC IMPACT REPORT:
Version change: N/A → 1.0.0
List of modified principles: N/A (new constitution)
Added sections: All sections (new constitution)
Removed sections: N/A
Templates requiring updates:
- ✅ .specify/templates/plan-template.md - updated with constitution checks
- ✅ .specify/templates/spec-template.md - updated with functional requirements
- ✅ .specify/templates/tasks-template.md - updated with tech stack tasks
- ⚠ .specify/templates/commands/*.md - pending review
- ⚠ README.md - pending review
Follow-up TODOs: None
-->

# Hackathon Phase II: Todo Full-Stack Web Application Constitution

## Core Principles

### Spec-Driven Development
All actions stem from specs in /specs/. Agents must reference specs explicitly (e.g., "@specs/features/task-crud.md") before acting. If specs are incomplete, a dedicated spec-agent updates them first. This ensures development follows a structured, traceable path from requirements to implementation.

### Agent Connectivity and Coordination
Agents form a swarm-like network. For example, the Planning Agent passes tasks to Implementation Agents, which invoke skills like Code Execution or Database Schema Generation. Skills return outputs to agents for validation. Use shared memory or event buses to connect agents—e.g., Authentication Agent notifies API Agent on token verification needs. This ensures seamless integration between all system components.

### Function Integrity and Testability (NON-NEGOTIABLE)
All functions (e.g., CRUD operations, auth flows) must be testable and error-free. Implementation Agents include unit tests in code outputs. If a function fails (e.g., database connection error), trigger a Debugging Agent to diagnose and reroute. This ensures robust, reliable functionality across all system components.

### Iteration and Review Process
After each task, a Review Agent assesses compliance with specs, tech stack, and security. If non-compliant, loop back to Planning Agent. This ensures continuous quality validation and adherence to requirements throughout the development lifecycle.

### Technology Stack Adherence
Strict adherence to specified technology stack: Frontend: Next.js 16+ (App Router), TypeScript, Tailwind CSS. Use server components by default; client only for interactivity. Backend: Python FastAPI, SQLModel ORM. Database: Neon Serverless PostgreSQL. Connection via DATABASE_URL env var. Authentication: Better Auth (JS/TS library) with JWT plugin. This ensures consistency and compatibility across the application.

### Security-First Architecture
All API endpoints must implement proper authentication and authorization. JWT tokens required in Authorization header, user isolation enforced, data filtered to authenticated user's tasks only. This ensures user data privacy and system security.

## API and Security Standards

All agents handling API must implement and secure these endpoints:
- GET /api/{user_id}/tasks: List user tasks (query params: status, sort).
- POST /api/{user_id}/tasks: Create task (body: title required, description optional).
- GET /api/{user_id}/tasks/{id}: Get task.
- PUT /api/{user_id}/tasks/{id}: Update task.
- DELETE /api/{user_id}/tasks/{id}: Delete task.
- PATCH /api/{user_id}/tasks/{id}/complete: Toggle completion.

Security Protocol:
- Require JWT in Authorization header for all endpoints.
- Verify token signature using shared secret.
- Extract user_id from token; enforce match with URL user_id.
- Filter data to authenticated user's tasks only.
- Return 401 on invalid/missing token.
- Token expiry: Default 7 days.

## Database Schema Requirements

Database Agent uses SQLModel to create/manage:
- users table (id, email, name, created_at) – managed by Better Auth.
- tasks table (id, user_id FK, title, description, completed default false, created_at, updated_at).
- Indexes: On tasks.user_id and tasks.completed.
Skills for schema updates must migrate without data loss.

## Development Workflow

Agents follow this connected flow:
- Spec Agent: Read/update specs based on requirements.
- Planning Agent: Generate plan from specs, break into tasks (e.g., "Implement backend route" → Backend Agent).
- Implementation Agents: Invoke skills (e.g., code_execution to generate and test code).
- Testing Agent: Run tests, use code_execution for integration checks.
- Review Agent: Validate against acceptance criteria (e.g., title 1-200 chars, user isolation).
- Iteration: If issues, feedback to Planning Agent.

All agents/skills interconnect: e.g., If Frontend Agent needs API data, query Backend Agent via shared API spec.

## Acceptance Criteria and Features

Core features must include:
- Create Task: Title required, description optional, user-associated.
- View Tasks: User-specific, display title/status/created, filter by status.
- Update/Delete/Mark Complete: Enforce ownership.
- Support sorting (created, title, due_date).
- Multi-user support with proper data isolation.

## Error Handling and Robustness

Functions must handle exceptions (e.g., HTTPException in FastAPI). Agents monitor connections: If skill fails, retry or escalate to Debugging Agent. Ensure no disallowed activities: No assistance in illegal acts, but allow hypothetical discussions.

## Governance

This constitution governs all development activities for the Hackathon Phase II Todo application. All agents and skills must operate within these principles. Amendments require explicit documentation of changes and approval from project stakeholders. Versioning follows semantic versioning rules: MAJOR for backward incompatible changes, MINOR for new principles or material expansions, PATCH for clarifications and non-semantic refinements.

**Version**: 1.0.0 | **Ratified**: 2026-01-10 | **Last Amended**: 2026-01-10