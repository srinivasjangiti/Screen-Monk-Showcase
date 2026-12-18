# Product review and verification

[← Screen Monk overview](../README.md) · [Engineering case study](engineering.md)

A reviewer can inspect the [Microsoft Store listing](https://apps.microsoft.com/detail/9p0zb405dsfr?hl=en-GB&gl=IN), the [product website](https://screenmonkwebsite.vercel.app), and the installed Windows application when available. No source checkout is needed.

## Suggested review scenarios

These are proposed manual checks, not reported test results. Use non-sensitive activity on a Windows device where installing the application is permitted.

| Scenario | How to inspect | Expected product behavior |
| :--- | :--- | :--- |
| Activity switching | Use two ordinary desktop applications for identifiable intervals. | Application history reflects the observed activity rather than only the most recent window. |
| Idle handling | Leave the device idle, then resume activity. | Idle time is handled separately from active application usage. |
| Tracking control | Pause tracking, switch applications, and resume. | The paused interval does not contribute as normal tracked activity. |
| Focus session | Start a timed focus session; inspect pause and completion behavior. | Session controls and the resulting state remain consistent. |
| Persistence | Close and reopen the application after recording activity. | Retained history remains available. |
| Export | Where the installed version exposes export, inspect a locally saved file using test records. | The exported records are readable and correspond to the selected history. |

## What the showcase evidence supports

- The included [dashboard](../assets/activity-dashboard.webp) and [focus interface](../assets/focus-session.webp) demonstrate the desktop product experience.
- The [product-site preview](../assets/product-website.webp) shows the public distribution journey.
- The engineering document describes reviewed implementation boundaries, not an independently reproduced build.

The screenshots are portfolio captures, not a live feed. Exact installed features and interface details may vary by release. No new runtime validation, measured tracking accuracy, performance benchmark or third-party security assessment is presented in this repository.
