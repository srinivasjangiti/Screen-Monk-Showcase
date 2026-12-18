# Engineering case study

[← Screen Monk overview](../README.md)

## Problem definition

A desktop activity tracker is fundamentally a time-series reconstruction problem. The operating system exposes a current foreground state, but useful analytics depend on the duration and interpretation of that state. The application must deal with rapid window changes, idle periods, tracking pauses, restarts and application-level classification.

The design separates native state observation, session construction, persistent history and presentation.

## Activity data lifecycle

| Stage | Responsibility | Practical consideration |
| :--- | :--- | :--- |
| Observation | Poll foreground application and user idle state through native Windows integration. | Not every foreground state represents intentional user activity. |
| Classification | Interpret application identity and exclude unsuitable system or unavailable window states. | Avoid presenting desktop-shell transitions as productive application sessions. |
| Accumulation | Extend active intervals, close them at activity changes, and filter short-lived transitions. | Prevent inflating application history with transient window flicker. |
| Persistence | Record finalized activity data in a local SQLite database. | Preserve history across restarts and support structured queries. |
| Analytics | Summarize retained records for daily and historical views. | Make totals and trends interpretable rather than exposing raw native observations. |

The resulting activity sessions are appropriate for usage estimates. They are not proof of task completion or of an individual's productivity.

## Desktop architecture

The Electron main process owns native tracking, application lifecycle and local persistence. The React/TypeScript renderer owns the interactive experience. A preload-mediated bridge provides access to desktop functionality, and the desktop window is configured with context isolation enabled and Node integration disabled.

Native calls use Win32 integration through a Node.js bridge. SQLite uses a native driver; the persistence layer enables write-ahead logging and foreign-key enforcement and contains transactional operations, backup and recovery handling.

These boundaries reduce coupling between the UI and the operating system. They do not constitute a comprehensive security audit.

## Data stewardship

Activity history is stored locally. The implementation includes tracking pause/resume, retention management, CSV and JSON export, and transactional data import. These are product-level controls designed to make local history manageable; they should not be interpreted as guarantees about every possible network interaction in every version.

## Engineering trade-offs

| Decision | Benefit | Trade-off |
| :--- | :--- | :--- |
| Periodic native observation | A straightforward model for reconstructing activity intervals. | Very short interactions can be underrepresented; accuracy depends on sampling and OS behavior. |
| SQLite for history | Structured local queries and transactional writes without a remote activity database. | Database maintenance, migration and recovery remain desktop responsibilities. |
| Electron desktop runtime | Familiar web UI tooling with access to desktop capabilities. | Packaging, native dependency compatibility and runtime resource usage require attention. |
| Local-first activity storage | Core history can remain on the user's device. | Cross-device synchronization is not implied by the local data model. |

## Validation approach

The private implementation includes tracking simulations and focus-session tests, including pause/resume behavior, session state and repeated-action handling. The test sources were reviewed for this case study; no fresh pass/fail or benchmark result is claimed.

See the [verification guide](verification.md) for externally observable checks. Internal source, configuration, detailed native interfaces and test fixtures are intentionally not reproduced.
