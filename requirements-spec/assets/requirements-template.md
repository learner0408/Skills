# Requirements: <project name>

> Created by the `requirements-spec` skill. Section names must stay stable —
> architecture-doc, product-builder, and test-case-writer read this file to
> plan, build, and test against it.

## 1. Goals
What the system must accomplish, in the user's terms.

## 2. Non-goals
What is explicitly excluded from this system.

## 3. Scope
What is in and out for this build.

## 4. Features
Build in numbered dependency order.

### 4.1 <Feature name>
- Depends on: [feature numbers, or "none"]
- Acceptance criteria:
  - [observable behavior that defines done]
  - [error/edge behavior, e.g. "rejects invalid input with a clear error"]

### 4.2 <Feature name>
- Depends on: 4.1
- Acceptance criteria:
  - [observable behavior that defines done]

## 5. Open Questions
Anything undecided at write time that must be resolved before the build
starts.
