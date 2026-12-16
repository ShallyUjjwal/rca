# Product Requirements Document (PRD)
## Improving AI Agent Change Management in Freebuff

**Product:** Freebuff
**Feature:** AI Agent Change Review
**Document status:** Proposed concept
**Platform:** Desktop
**Version:** 1.1 (16 December 2026)

> **Evidence and status.** Everything in section 1 is **Observed** by one user (about three months of use) and is **not yet checked against Freebuff's documentation**. Nothing here is **Documented** or **Validated**. Every requirement is a **proposed concept**, not a claim about what Freebuff does today. Wireframes: [wireframes/](wireframes/).

---

## 1. Background and context

Freebuff provides an AI-powered workspace for developers to work with AI agents on software development tasks.

During approximately three months of hands-on use, I evaluated its development workflow and identified friction around discovering, inspecting and recovering from AI-generated changes.

In my latest-version evaluation:

- I struggled to discover the Changes panel. **(Observed)**
- I could not access visible file differences. **(Observed)**
- I could authorise an agent action, but found the workflow confusing. **(Observed)**
- I could not locate a rollback option. **(Observed, not proof it is absent)**

These findings represent one user's experience. They do not establish that the relevant capabilities are absent from Freebuff.

## 2. Problem statement

Developers need to understand and control modifications made by AI agents.

In my evaluation, the transition between authorising an agent action and reviewing its resulting changes was not sufficiently clear. I struggled to discover where to inspect modifications and how to recover from unwanted changes. **(Provisional until tested with other users.)**

**User need:**

"I want to understand what the AI agent intends to do, see exactly what it changes and have a reliable way to recover from unwanted modifications."

## 3. Product goal

Design a more discoverable and understandable change-management experience that helps developers:

1. Find AI-generated changes.
2. Understand which files were modified.
3. Inspect additions and deletions.
4. Distinguish permission from review.
5. Decide whether to keep or revert changes.

## 4. Target users

**Primary user:** Developers using AI agents to modify project files. **(Inferred; I am one.)**

**Secondary user:** Indie developers and technical builders who rely on AI-assisted development but want visibility and control over generated changes. **(Inferred.)**

## 5. Goals and non-goals

### Goals

- Improve discoverability of change-management controls.
- Make file modifications easier to inspect.
- Clearly separate action authorisation from outcome review.
- Provide an understandable recovery workflow.
- Increase developer confidence in reviewing AI-generated changes. *(Measured by the confidence rating in section 9.)*

### Non-goals

- Redesign the entire Freebuff application.
- Change the underlying AI model or agent architecture.
- Build a new code editor.
- Replace version control systems such as Git.
- Guarantee that every agent action can be reversed.
- Automatically deploy, commit or publish code.
- Offer per-file revert in v1 (see open questions).

## 6. Proposed user journey

Task definition
→ Permission request
→ Agent execution
→ Change summary
→ File-level inspection
→ Review decision
→ Keep or revert
→ Confirmation and feedback

## 7. Functional requirements

### FR-01: Discoverable Changes panel *(Wireframe 1)*

The interface should provide a clearly identifiable entry point for viewing AI-generated changes.

- Changes navigation should be easy to find.
- Display the number of affected files when available.
- Highlight the selected Changes section.
- Provide access to the full list of modified files.

### FR-02: Change summary *(Wireframes 1, 4)*

The system should communicate what happened after agent execution.

- Display task completion status.
- Show the number of affected files.
- Identify added, modified and deleted files.
- Summarise additions and deletions where available.
- Clearly distinguish successful execution from failed or incomplete execution. *(Failed and incomplete states are not yet wireframed.)*

### FR-03: File-level change inspection *(Wireframe 2)*

- Display a list of affected files.
- Identify the selected file.
- Show original and updated content.
- Distinguish added, removed and unchanged lines, without relying on colour alone.
- Allow navigation between changed files.

### FR-04: Permission clarity *(Wireframe 3, stage 1)*

The system should explain the requested action before execution.

- Identify the requested operation.
- Identify the affected file or resource when applicable.
- Explain why the action is needed.
- Explain relevant consequences.
- Provide clear Allow and Decline actions.

### FR-05: Post-execution review *(Wireframe 3, stage 2)*

- Show a completion summary.
- Identify actual modifications.
- Allow users to inspect changes.
- Keep execution permission separate from acceptance of the final output.

### FR-06: Keep and revert *(Wireframe 4)*

- Allow users to keep reviewed changes. *"Keep" means the user accepts the result. It does not commit or deploy anything. Whether it triggers any technical action is an open question.*
- Provide a way to revert all eligible modifications from a task (all-or-nothing in v1).
- Explain which modifications will be affected.
- Require confirmation before potentially destructive recovery.
- Communicate whether the operation succeeded, failed or partly succeeded. *(Failure and partial states are not yet wireframed.)*
- Preserve an appropriate recovery path when technically supported.

### FR-07: Review state persistence

- A completed task keeps its review state ("not yet reviewed", "kept", "reverted") if the user closes the workspace before deciding.
- The state is visible again when the workspace is reopened.

## 8. User stories and acceptance criteria

### US-01: Discover changes

As a developer, I want to find the Changes panel easily so that I can inspect modifications made by the AI agent.

- Given that an agent has modified project files, when I open the workspace, then I can identify the Changes entry point.
- Given that changes exist, when I open the Changes panel, then I can see the affected files.
- Given that no changes exist, when I open the panel, then I see an appropriate empty state. *(Not yet wireframed.)*

### US-02: Inspect file differences

As a developer, I want to compare original and updated file content so that I understand what the agent modified.

- Given a modified file, when I select it, then I can inspect its differences.
- Added and removed lines are visually distinguishable.
- The selected file is clearly identified.
- I can navigate to other changed files.

### US-03: Understand permissions

As a developer, I want to understand the action requested by the AI agent before authorising it.

- The requested operation is described.
- The affected resource is identified when applicable.
- The user can approve or decline.
- Approval does not automatically mean acceptance of the final output.

### US-04: Review completed changes

As a developer, I want to review completed agent modifications separately from execution permission so that I can make an informed decision.

- A completed task has a clear review state.
- Actual modified files are listed.
- The user can inspect differences before deciding.
- Permission approval and review decisions are tracked separately.

### US-05: Recover from unwanted changes

As a developer, I want to revert unwanted AI-generated modifications so that I can recover my project safely.

- I can revert all eligible changes from a task in one action.
- The confirmation states which files will be reversed and which will be removed or restored.
- A confirmation step is shown before recovery.
- The system communicates the result.
- If recovery fails or only partly succeeds, the user sees which files were not restored and can retry or inspect them.
- Edits the user made after the task are never silently overwritten.

## 9. Success metrics

These are proposed metrics. No baseline or actual results have been collected.

| Metric | Definition |
|---|---|
| Changes discovery rate | Percentage of test users who find the Changes panel without assistance. |
| Diff inspection rate | Percentage of completed tasks where users inspect file differences. |
| Review completion rate | Percentage of eligible changes reaching a clear review decision. |
| Permission comprehension | Percentage of users who correctly explain the action they are authorising. |
| Successful recovery rate | Percentage of attempted eligible reversions completed successfully. |
| Recovery time | Time taken to recover from an unwanted modification. |
| Confidence rating | Users' own rating (for example 1 to 5) of how confident they feel reviewing agent changes. |

**Guardrail metrics** (to make sure review does not add harmful friction):

| Guardrail | Why |
|---|---|
| Time to complete a task | A review stage must not slow small, low-risk tasks. |
| Decline rate on permission requests | A sudden rise may signal confusing wording. |
| Review-skipping rate | Shows whether users bypass the review stage. |

## 10. Edge cases and risks

- Agent execution fails midway.
- A task modifies multiple files.
- A file is deleted or renamed.
- Multiple agent actions affect the same file.
- A user attempts recovery after making additional manual edits.
- The original file state is unavailable.
- The workspace changes while a review is in progress.
- Recovery is partially successful.
- The user closes the workspace before making a review decision. *(Covered by FR-07.)*

The recovery design must account for file conflicts and avoid silently overwriting later user changes.

## 11. Dependencies

- Reliable identification of agent-generated file changes.
- Access to original and modified file states.
- A technically safe recovery mechanism.
- Clear handling of concurrent manual and agent edits.
- Accurate execution and review status information.
- **The agent must be able to state its intent before acting** (required by FR-04's "why").

These dependencies require engineering investigation.

## 12. Prioritisation (provisional)

My judgement in plain High, Medium and Low terms. Nothing is measured, and no numeric RICE scores are used because I have no reach data. Frequency is assumed from how agents work. Confidence is Low for all items because nothing is tested. Effort needs engineering input.

| # | Opportunity | Impact | Frequency | Confidence | Effort | Priority |
|---|---|---|---|---|---|---|
| 1 | Permission vs review clarity (FR-04, FR-05) | High | Every task | Low | Low | MVP |
| 2 | Discoverable Changes entry (FR-01) | High | Every task | Low | Low | MVP |
| 3 | Change summary (FR-02) | Medium | Every task | Low | Low | MVP |
| 4 | File-level diff (FR-03) | High | Most tasks | Low | Medium | MVP |
| 5 | Keep and revert (FR-06) | High | Occasional, costly | Low | High | Next, after a feasibility check |

Recovery has the highest impact but the highest uncertainty, so it follows a technical feasibility check.

## 13. Traceability

| Observation | Requirement | Wireframe | Metric |
|---|---|---|---|
| Changes panel hard to find | FR-01, FR-02 | 1 | Changes discovery rate |
| Could not find visible diffs | FR-03 | 2 | Diff inspection rate |
| Permission or review confusion | FR-04, FR-05, FR-07 | 3 | Permission comprehension, review completion rate |
| Could not locate rollback | FR-06 | 4 | Successful recovery rate, recovery time |

## 14. Validation plan

Before implementation, test the proposed workflow with developers.

1. Find the Changes panel.
2. Identify which files the agent modified.
3. Explain the difference between permission and review.
4. Inspect a file difference.
5. Keep a modification.
6. Revert a modification in a safe test project.

Observe task completion, errors, time taken and user understanding. Check Freebuff's documentation first, and record the product version and date, because the findings may change.

## 15. Risks and trade-offs

- Too many notifications could interrupt development.
- An overly detailed change summary could overwhelm users.
- Reverting an entire task may discard useful modifications.
- A review workflow may add friction to small, low-risk tasks.

The design should balance user control with workflow efficiency.

## 16. Out of scope for this version

- AI-generated code quality scoring.
- Automated code security auditing.
- Git commit and branch management redesign.
- Multi-user approval workflows.
- Automated production deployment.
- Per-file revert (moved to open questions).

## 17. Open questions

- Which agent actions require explicit permission?
- Should revert be per file as well as per task? Reverting selected files may introduce inconsistencies.
- What does "Keep" do technically, if the changes are already applied?
- How should manually edited files be handled during recovery?
- Should review happen after every task or only when changes are detected?
- What is the safest recovery mechanism for the existing architecture?

These need validation before engineering implementation.

---

**PRD conclusion**

The proposed AI Agent Change Review experience aims to improve transparency, user control and recoverability in AI-assisted development.

The recommendation is to prioritise discoverability, file-level inspection, permission clarity and a feasibility check for safe recovery, before expanding into more advanced change-management features.
