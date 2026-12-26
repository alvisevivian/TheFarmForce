<div align="center">

# The Farm Force

### Designing a more connected, sustainable farm

An early-stage smart agriculture interface exploring the intersection of IoT, data visualization and AI-assisted decision-making.

![HTML](https://img.shields.io/badge/HTML-5-E34F26?style=flat-square)
![CSS](https://img.shields.io/badge/CSS-Responsive-1572B6?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-Interactive-F7DF1E?style=flat-square)
![Status](https://img.shields.io/badge/status-interface%20prototype-487B53?style=flat-square)

[Project overview](#the-idea) · [Interface](#explore-the-prototype) · [Run locally](#run-locally)

</div>

---

## The idea

The Farm Force imagines a single digital workspace in which farmers can understand environmental conditions, track equipment, plan everyday operations and investigate opportunities to use resources more efficiently. The concept combines agricultural sensors, local data processing, predictive insights and a user-friendly dashboard.

This repository contains the **front-end concept and demonstration interfaces**, developed in 2025. It is not a deployed IoT platform: its dashboards present sample values and simulated interactions.

## Explore the prototype

| Experience | What it demonstrates | Source |
| :--- | :--- | :--- |
| **Website** | Presentation of the smart-farming concept and its main features | [index.html](index.html) |
| **Technology** | Proposed sensors, local processing, precision irrigation and predictive insights | [features.html](features.html) |
| **System overview** | From data collection to recommendations: the proposed workflow | [how-it-works.html](how-it-works.html) |
| **Farm dashboard** | Crop health, soil moisture, nutrients, equipment status and task planning | [dashboard.html](dashboard.html) |
| **Tractor workspace** | An Italian-language equipment interface with status, charts and account views | [prova.html](prova.html) |
| **Contact** | A demonstration inquiry form with client-side feedback | [contact.html](contact.html) |

## Design concept

```mermaid
flowchart LR
    A["Farm sensors and<br/>equipment telemetry"] --> B["Local data processing"]
    B --> C["Analysis and<br/>decision support"]
    C --> D["Farm dashboard"]
    C --> E["Equipment interface"]
```

The diagram represents the intended architecture, not a backend implemented by this repository. The website explores how a complete system could combine soil and weather inputs with crop and fleet information. The two dashboard prototypes focus on how such information might be presented, including Chart.js visualizations and responsive navigation.

## Run locally

Clone the repository and serve the static files:

```bash
git clone https://github.com/alvisevivian/TheFarmForce.git
cd TheFarmForce
python3 -m http.server 8000
```

Open [the homepage](http://localhost:8000/) and [farm dashboard](http://localhost:8000/dashboard.html). The [tractor interface](http://localhost:8000/prova.html) is a separate prototype. Internet access is needed for the CDN-hosted styles, icons and charts; no account or backend installation is required.

## Project structure

```text
TheFarmForce/
├── index.html          Landing page and concept presentation
├── features.html       Proposed technologies and features
├── how-it-works.html   System architecture and workflow
├── dashboard.html     Farm management interface
├── prova.html         Tractor management prototype
├── contact.html       Contact form demonstration
└── video.mp4          Local landing-page media
```

## Current scope

The repository is a historical interface prototype. Login is simulated in the browser, the contact form does not send messages, subscription options are illustrative, and dashboard data is demonstrative. The proposed AI, IoT ingestion, equipment control and aquaponics capabilities are not operational implementations in this codebase. Actual deployment would require authenticated services, connected hardware, reliable data validation and a secure control architecture.

**Created by [Alvise Vivian](https://alvisevivian.com).**
