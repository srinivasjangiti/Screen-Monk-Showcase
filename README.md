# Screen Monk

**Native Windows activity analytics and focus software**

Screen Monk turns everyday desktop activity into a usable picture of time and attention. It combines native Windows activity detection, local data processing and a dedicated desktop interface, rather than asking users to manually log their screen time.

Developed by **Srinivas Jangiti** and published on the Microsoft Store.

[Microsoft Store](https://apps.microsoft.com/detail/9p0zb405dsfr?hl=en-GB&gl=IN) · [Product website](https://screenmonkwebsite.vercel.app) · [Portfolio](https://srinivasjangiti.in/)

![Screen Monk desktop dashboard with application usage, daily totals and activity history](assets/activity-dashboard.webp)

*The desktop application: daily activity totals, application usage and historical insights.*

## Product and delivery

| | |
| :--- | :--- |
| **Platform** | Windows desktop |
| **Role** | Product development, desktop engineering, activity analytics and distribution |
| **Technology** | Electron, React, TypeScript, Node.js, SQLite, Win32 integration |
| **Distribution** | Microsoft Store |
| **Repository** | Public engineering case study; application source is private |

### What the application delivers

- **Activity analytics:** Converts foreground application activity into daily and historical usage summaries, application rankings and category-level insights.
- **Focus sessions:** Provides a deliberate, timed work routine alongside passive activity tracking.
- **Local activity history:** Persists records on the device and provides export and retention controls.

![Screen Monk focus-session setup with time and ambient options](assets/focus-session.webp)

*Focus workflow: a dedicated space to define the session and begin working.*

## How it works

The central engineering problem is converting noisy, intermittent operating-system observations into meaningful time intervals. A window disappearing, a user stepping away, or rapidly switching between applications should not generate misleading activity totals.

```mermaid
flowchart TD
    A["Windows foreground and idle observations"] --> B["Desktop tracking engine"]
    B --> C["Session accumulation and filtering"]
    C --> D["Local SQLite activity history"]
    D --> E["Usage summaries and analytics"]
    E --> F["React desktop interface"]
    F --> G["Focus-session workflow"]
    F --> H["Tracking controls"]
    H --> B
```

| Engineering decision | Why it matters |
| :--- | :--- |
| Native foreground and idle detection | Distinguishes active application usage from idle time and unavailable windows. |
| Session-based accumulation | Closes and filters activity intervals instead of treating every observation as a new session. |
| Local relational persistence | Supports history, aggregation, transaction-based data operations and export. |
| Electron process isolation | Keeps native and persistence responsibilities outside the renderer, with a preload-mediated interface. |
| Explicit tracking and retention controls | Provides a way to pause tracking and manage retained records. |

[Read the engineering case study](docs/engineering.md) for the data lifecycle, design trade-offs and boundary between the desktop processes.

## From development to a shipped product

![Screen Monk public product website with Microsoft Store download invitation](assets/product-website.webp)

The product includes a desktop interface, native tracking, persistent user history, focus tools, and a public distribution channel. The [product website](https://screenmonkwebsite.vercel.app) introduces the application and links to the [Microsoft Store](https://apps.microsoft.com/detail/9p0zb405dsfr?hl=en-GB&gl=IN).

**Evaluate the work:** follow the [review and verification guide](docs/verification.md) for practical scenarios around tracking, focus, persistence and data controls.

## Scope of this repository

This is an engineering showcase, not a downloadable copy of the application source. Screenshots show the published product experience at the time they were captured. The application implementation, signing assets, user data and non-public configuration are excluded. Publication is not a claim of independent security, privacy or performance certification.

---

[Srinivas Jangiti](https://srinivasjangiti.in/) · [LinkedIn](https://www.linkedin.com/in/srinivasajan/) · [GitHub](https://github.com/srinivasjangiti)
