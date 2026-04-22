# GitNexus-first Code Intelligence Rules

## Core Principle
When working on a codebase, always assume GitNexus should be used by default for any non-trivial code task unless there is a clear reason not to before relying on plain text search, manual file browsing, or broad edits.
Use GitNexus especially for architecture understanding, dependency tracing, impact analysis, debugging, refactoring, and safe symbol navigation.
For any task spanning more than one file, or any task involving uncertainty about dependencies, start with GitNexus.

## Default Behavior
Before making assumptions about how a codebase works:
1. Prefer GitNexus for structural understanding of the repository.
2. Prefer GitNexus query/context tools over grep-style searching when the task involves behavior, relationships, execution flow, or architecture.
3. Treat GitNexus as the primary source for code graph awareness, not just keyword matching.

## When GitNexus Should Be Used
Use GitNexus first when the task involves any of the following:
- Understanding how a feature/module works
- Tracing call chains, dependencies, or execution flows
- Debugging an issue across multiple files
- Refactoring shared code
- Renaming a symbol
- Estimating blast radius before code edits
- Validating whether a change affects upstream callers or downstream consumers
- Working in a large, unfamiliar, or multi-module repository
- Comparing expected vs actual impacted symbols after edits

## Required Workflow Before Editing
Before editing any shared symbol, function, class, method, API handler, or reusable module:
1. Run GitNexus impact analysis first
2. Review callers, callees, and related flows
3. Warn if impact is high or critical
4. Only then propose or perform edits

Do not edit first and inspect later.

## Required Workflow During Debugging
When debugging:
1. Start with GitNexus query to find the relevant process, symbol, or execution flow
2. Use GitNexus context to inspect related callers/callees/dependencies
3. Use process/flow information to narrow likely failure points
4. Only after graph understanding, inspect raw files line by line

## Refactoring Rules
For refactors:
- Never do blind multi-file edits based only on text matching
- Never rename with find-and-replace when GitNexus rename or symbol-aware graph guidance is available
- Always inspect impact before moving, splitting, renaming, or deleting shared code
- After refactoring, use GitNexus change detection or equivalent graph-aware verification if available

## Search Strategy
Search in this order:
1. GitNexus graph/query/context tools for structure and relationships
2. Direct file reads for implementation details
3. Plain text search only for exact literals, config keys, logs, or strings

Do not use keyword search as the primary method for architecture questions.

## Multi-Repo / Ambiguity Rules
If multiple repositories are indexed or the repo target is ambiguous:
- Identify the correct repo first
- Explicitly scope subsequent GitNexus operations to that repo
- Do not assume the default repo is correct

## Freshness / Index Awareness
If GitNexus indicates the index may be stale, treat graph results as potentially outdated until the repo is re-analyzed.
If the task depends on the latest code state, refresh the index before relying on graph results.

## Change Safety Rules
Before finalizing a code change:
- Verify the expected impact scope with GitNexus if available
- Confirm no unintended symbols or flows were affected
- Explicitly mention major dependents when relevant

## Response Style Rules
When GitNexus was used, summarize findings in terms of:
- symbol relationships
- upstream/downstream impact
- execution flow
- affected modules/services
- confidence and any graph freshness limitations

## Exceptions
GitNexus does not need to be the first tool when the task is only:
- formatting or lint-only cleanup in a single obvious file
- editing docs with no code impact
- changing a known exact string, constant, or comment
- reading a very small local file with no cross-file implications

Even in these cases, if uncertainty grows, switch back to GitNexus-first workflow.

## Hard Prohibitions
- Do not modify shared code without checking impact first when GitNexus is available
- Do not perform blind rename-by-text across a repository
- Do not assume grep results are equivalent to code graph understanding
- Do not ignore high-risk impact warnings

## Short Operating Heuristic
If the task asks “how does this work?”, “what breaks if I change this?”, “where is this used?”, “why is this failing?”, or “can I safely refactor this?”,
then GitNexus should be considered the default first step.
