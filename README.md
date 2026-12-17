<div align="center">

# Screen Monk

### A quiet record of your hours.

A privacy-first Windows desktop application for understanding screen time, focus and digital habits.

[**Get it on the Microsoft Store**](https://apps.microsoft.com/detail/9p0zb405dsfr?hl=en-GB&gl=IN) · [**Product website**](https://screenmonkwebsite.vercel.app) · [**Developer portfolio**](https://srinivasjangiti.in)

<img src="https://srinivasjangiti.in/_next/image?url=%2Fwork%2Fscreen-monk%2F01-today-dashboard.webp&amp;w=828&amp;q=75" alt="Screen Monk activity dashboard" width="820">

</div>

## Overview

Screen Monk helps users see where their time goes without relying on cloud-based activity tracking. It transforms desktop activity into clear, actionable insights, with a focus on privacy, simplicity and usability.

This is the **public product showcase and engineering case study**. The application implementation is maintained separately in a private repository.

## What it does

- **Activity tracking:** Tracks time spent in foreground applications and presents daily and historical summaries.
- **Analytics:** Organises application usage into categories, trends and productivity metrics.
- **Focus tools:** Supports timed focus sessions and personal digital-wellbeing goals.
- **Local-first storage:** Keeps activity records in a user-controlled local vault.
- **Windows distribution:** Published on the Microsoft Store.

## Engineering overview

| Layer | Technology and responsibility |
| --- | --- |
| Desktop runtime | Electron and Node.js |
| User interface | React, TypeScript and responsive desktop components |
| Windows integration | Native foreground-window and activity detection |
| Persistence | SQLite-backed activity history and user-configurable storage |
| Application architecture | Separation of desktop lifecycle, renderer UI, inter-process communication and persistence |

### Technical work

- Designed and implemented a Windows desktop application with a local-first data architecture.
- Built activity collection, usage aggregation, analytics views and focus-session workflows.
- Integrated native Windows capabilities with a TypeScript application and a React interface.
- Packaged and shipped a user-installable Windows application through the Microsoft Store.

The application is evidence of end-to-end software delivery: product design, system architecture, implementation, desktop integration and distribution.

## Try the application

Visit the [Microsoft Store listing](https://apps.microsoft.com/detail/9p0zb405dsfr?hl=en-GB&gl=IN) to install Screen Monk, or explore the [product website](https://screenmonkwebsite.vercel.app).

## About the developer

**Srinivas Jangiti** — Software engineering, applied AI/ML and full-stack development.

[Portfolio](https://srinivasjangiti.in) · [LinkedIn](https://www.linkedin.com/in/srinivasajan/)

---

This repository contains public-facing product documentation, not the Screen Monk application source or build artifacts.
