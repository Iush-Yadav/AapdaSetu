<div align="center">

# 🚨 AapdaSetu

### IncidentSync · SentinelQA

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=19&pause=1100&color=22C7B8&center=true&vCenter=true&width=850&lines=One+incident.+One+shared+operational+picture.;Coordinate+responders+with+live+field+intelligence.;Verify+the+system+with+independent+evidence." alt="Animated AapdaSetu tagline" />

**A real-time emergency coordination platform, powered by drone intelligence and backed by evidence-driven quality assurance.**

[Overview](#-the-big-picture) · [IncidentSync](#-incidentsync--the-live-response-workspace) · [SentinelQA](#-sentinelqa--quality-you-can-prove) · [Architecture](#-inside-the-system) · [Technology](#-technology-stack) · [Run locally](#-run-the-project)

<br/>

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=111827)
![TypeScript](https://img.shields.io/badge/TypeScript-typed%20services-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-runtime-339933?logo=nodedotjs&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-realtime-010101?logo=socketdotio&logoColor=white)
![Cesium](https://img.shields.io/badge/Cesium-geospatial-6CADDF)
![Docker](https://img.shields.io/badge/Docker-containerized-2496ED?logo=docker&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-testing-2EAD33?logo=playwright&logoColor=white)

</div>

---

## 🌐 The big picture

Emergencies are chaotic. Information often arrives from different people, devices, and locations — while responders still need to make decisions together.

**AapdaSetu is designed to turn those disconnected updates into one coordinated incident.** An incident owner brings responders into a shared workspace. Teams see the same operational map, receive drone intelligence, exchange instructions and field reports, and retain a record of what happened. SentinelQA then tests whether that shared experience is actually correct for every participant.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🛰️ IncidentSync</h3>
      <strong>Coordinate the response.</strong><br/>
      A live incident workspace for responders, drone pilots, hazmat leads, and external agencies — joined through a link, without requiring participant accounts or an app installation.
    </td>
    <td width="50%" valign="top">
      <h3>🛡️ SentinelQA</h3>
      <strong>Verify the experience.</strong><br/>
      A multi-user quality framework that checks what participants see against independent system truth, and produces evidence when something goes wrong.
    </td>
  </tr>
</table>

### AapdaSetu in one view

```mermaid
flowchart LR
    A[🚨 Incident begins] --> B[🔗 Owner shares incident link]
    B --> C[👥 Response teams join]
    C --> D[🗺️ Shared live incident picture]
    D --> E[🚁 Drone video & telemetry]
    D --> F[📢 Orders, alerts & acknowledgements]
    D --> G[📸 Voice notes & field reports]
    E --> H[🔄 Coordinated response]
    F --> H
    G --> H
    H --> I[📚 Incident record]
    I --> J[🛡️ SentinelQA verifies workflows]
```

> **The central idea:** everyone involved should be able to work from the same incident picture — and the platform should be able to demonstrate that it delivered the right information.

---

## 🎬 The incident story

Imagine a fire incident that needs coordination across the field. The incident owner creates a live incident and shares one link. Fire crews, a drone pilot, a hazmat lead, and supporting agencies join the same workspace.

<div align="center">

| ① CREATE | ② CONNECT | ③ UNDERSTAND | ④ COORDINATE | ⑤ REVIEW |
|:---:|:---:|:---:|:---:|:---:|
| 🚨 | 🔗 | 🗺️ | 📡 | 📜 |
| Incident opened | Teams join | Shared map & live data | Orders and field updates | Replay and export |

</div>

### What each participant gets

| Participant | What they can do in the shared incident |
|---|---|
| **Incident owner** | Bring participants into an incident through a shareable link and coordinate the response. |
| **Fire / field crew** | View the shared operational picture, receive orders, acknowledge alerts, and send field reports. |
| **Drone pilot** | Contribute drone video and telemetry, and respond to requests for a particular drone view. |
| **Hazmat lead / partner agency** | Join the same incident context and coordinate alongside other teams. |
| **Reviewer** | Revisit the incident through its immutable record after it closes. |

### Why the details matter

- **No-install participation:** responders can join from a link without creating an account or installing another application.
- **One shared map:** drones, crews, hazards, and zones appear in the same geographical context.
- **Freshness is visible:** telemetry and video are accompanied by freshness labels, so old information is not silently presented as current.
- **Orders are traceable:** delivery and acknowledgement receipts make it possible to distinguish a sent instruction from an acknowledged one.
- **Late arrivals can catch up:** joining later does not mean starting without context; participants receive an incident catch-up summary.
- **The response remains reviewable:** the closed incident can be replayed and its immutable record exported.

---

## 🛰️ IncidentSync — the live response workspace

IncidentSync is the operational side of AapdaSetu. It brings people, field intelligence, communication, and incident history into one shared experience.

### The operational picture

```mermaid
flowchart TB
    subgraph FIELD[Field activity]
      D[🚁 Drones]
      C[🚒 Response crews]
      H[⚠️ Hazards & zones]
      R[📷 Field reports]
    end
    subgraph INCIDENT[IncidentSync workspace]
      MAP[🗺️ Shared live map]
      TEL[📊 Telemetry with freshness]
      VID[🎥 Live drone video]
      MSG[📢 Orders & alerts]
      ACK[✅ Delivery / acknowledgement receipts]
      NOTE[🎙️ Voice notes]
    end
    D --> MAP
    C --> MAP
    H --> MAP
    D --> TEL
    D --> VID
    R --> MAP
    MSG <--> ACK
    NOTE --> INCIDENT
```

### Capability map

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🗺️ Situational awareness</h3>
      <ul>
        <li>Shared geographical map</li>
        <li>Drone, crew, hazard, and zone visibility</li>
        <li>Live drone telemetry</li>
        <li>Video with honest freshness labels</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>📣 Operational communication</h3>
      <ul>
        <li>Orders and alerts</li>
        <li>Delivery and acknowledgement receipts</li>
        <li>Voice notes</li>
        <li>Photo-based field reports</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🚁 Drone collaboration</h3>
      <ul>
        <li>Live drone video and telemetry</li>
        <li>Requests for specific drone views</li>
        <li>Drone and dock context on the map</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>📚 Continuity & accountability</h3>
      <ul>
        <li>Catch-up summary for late joiners</li>
        <li>Incident replay after closure</li>
        <li>Immutable record export</li>
      </ul>
    </td>
  </tr>
</table>

### Example applications

The following are example ways the available capabilities could be used; they are illustrative workflows, not claims of separate pre-built vertical modules.

| Scenario | How the platform can help |
|---|---|
| **Fire response** | Keep crews and drone operators aligned around a shared map, aerial video, hazards, and acknowledged instructions. |
| **Hazmat incident** | Give hazmat leads and supporting agencies a common incident context, with field reports and operational updates in one place. |
| **Multi-agency emergency** | Bring different responder groups into one incident without requiring every participant to install an application or create an account. |
| **Drone-assisted assessment** | Use drone view requests, video, and telemetry to share field visibility with the wider response team. |
| **Post-incident review** | Replay and export the incident record to support review of the response. |

---

## 🛡️ SentinelQA — quality you can prove

A real-time system can look correct on one screen while showing a different or stale view to another participant. Traditional checks that only confirm a page loads or a button responds are not enough for a multi-person incident workflow.

**SentinelQA tests the incident as a group experience.** It runs multi-person Playwright scenarios and compares what each participant sees with independent sources of truth — the simulator, fault controls, and the test's own action ledger.

### From user action to verification evidence

```mermaid
flowchart TD
    A[🧪 Test scenario] --> B[👥 Multiple browser participants]
    B --> C[🖱️ Actions inside the incident]
    C --> D[👀 Capture each participant's view]
    D --> E[🔎 Compare with independent truth]
    E --> F{Assertions satisfied?}
    F -->|Yes| G[✅ Scenario passes]
    F -->|No| H[❌ Mismatch recorded]
    G --> I[📄 JSON / HTML evidence]
    H --> I
```

### SentinelQA components

| Component | What it contributes |
|---|---|
| **Multi-person Playwright scenarios** | Exercises workflows from the perspective of multiple participants. |
| **Independent oracles** | Checks participant-visible state against the simulator, fault controls, and the test action ledger. |
| **Seeded explorer** | Supports reproducible exploratory runs through a supplied seed. |
| **JSON / HTML reports** | Produces structured test evidence for inspection. |
| **Blind mutation harness** | Checks whether the test suite can detect deliberately introduced faults. |

### Why independent truth matters

```mermaid
flowchart LR
    A[Simulator state] --> T[Independent test oracle]
    B[Fault controls] --> T
    C[Test action ledger] --> T
    D[Participant A view] --> V[Comparison]
    E[Participant B view] --> V
    T --> V
    V --> R[📄 Evidence report]
```

The test does not treat the application's own display as the only source of truth. It uses independent evidence to check whether the views shown to participants match the expected incident state.

---

## 🧠 Inside the system

AapdaSetu brings together a web cockpit, a real-time backend, a drone-and-dock simulator, a video streaming service, shared protocol types, and a separate verification framework.

### System architecture

```mermaid
flowchart TB
    subgraph PEOPLE[People]
      OWNER[Incident owner]
      RESP[Responders & partner agencies]
      PILOT[Drone operators]
    end

    subgraph APP[IncidentSync application]
      UI[React cockpit / incident UI]
      API[Express backend]
      RT[Socket.IO real-time channel]
      UI <--> RT
      RT <--> API
    end

    subgraph SIM[Simulation & media]
      DRONE[Drone and dock simulator]
      VIDEO[MediaMTX video service]
      PROTO[Shared TypeScript protocol]
      DRONE <--> API
      PROTO -. shared types .-> UI
      PROTO -. shared types .-> API
      PROTO -. shared types .-> DRONE
      VIDEO --> UI
    end

    subgraph QA[SentinelQA verification]
      PW[Playwright multi-user tests]
      ORACLE[Independent oracles]
      REPORT[JSON / HTML reports]
      PW --> ORACLE --> REPORT
      PW -. exercises .-> UI
      ORACLE -. compares .-> DRONE
    end

    OWNER --> UI
    RESP --> UI
    PILOT --> UI
```

### Real-time information flow

```mermaid
sequenceDiagram
    participant Drone as Drone simulator
    participant Backend as Backend / Socket.IO
    participant Cockpit as Incident cockpit
    participant Responder as Responder

    Drone->>Backend: Publish telemetry / state
    Backend-->>Cockpit: Broadcast real-time updates
    Cockpit-->>Responder: Update map and telemetry view
    Responder->>Cockpit: Submit report / acknowledge alert
    Cockpit->>Backend: Send participant action
    Backend-->>Cockpit: Deliver updated incident state
```

### The role of each service

| Service / layer | Responsibility | Main technologies |
|---|---|---|
| **Cockpit frontend** | Renders the map, drone information, video, and user interface. | React 18, TypeScript, Vite, Cesium |
| **Backend** | Provides application APIs, dashboard services, and real-time communication. | Node.js, Express, Socket.IO |
| **Simulator** | Models drone and dock state machines and produces telemetry for the application. | TypeScript / Node.js |
| **Video service** | Makes the bundled drone video streams available to the cockpit. | MediaMTX, FFmpeg, WebRTC (WHEP) |
| **Shared protocol** | Defines types for topics, payloads, and commands shared across services. | TypeScript |
| **Verification layer** | Automates multi-participant scenarios and checks results against independent truth. | Playwright, Node.js |
| **Runtime environment** | Builds and runs the services in containers. | Docker, Docker Compose; Nginx for the production-style frontend |

---

## 🧰 Technology stack

<div align="center">

| Frontend & mapping | Backend & realtime | Simulation & media | Testing & infrastructure |
|:---:|:---:|:---:|:---:|
| ![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=111) | ![Node](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=fff) | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=fff) | ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=fff) |
| ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=fff) | ![Express](https://img.shields.io/badge/Express-000?logo=express&logoColor=fff) | ![WebRTC](https://img.shields.io/badge/WebRTC-333?logo=webrtc&logoColor=fff) | ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=fff) |
| ![Cesium](https://img.shields.io/badge/Cesium-6CADDF) | ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?logo=socketdotio&logoColor=fff) | ![MediaMTX](https://img.shields.io/badge/MediaMTX-video%20server-263238) | ![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=fff) |

</div>

### Stack explained

- **React 18 + TypeScript** — builds the interactive cockpit UI with typed application data.
- **Vite** — powers the frontend development and build workflow.
- **Cesium** — provides the geospatial foundation for the map-based cockpit.
- **Node.js + Express** — runs the backend services and HTTP APIs.
- **Socket.IO** — carries real-time communication between the backend and connected clients / simulator.
- **TypeScript protocol package** — keeps topics, payloads, and command contracts consistent across the frontend, backend, and simulator.
- **MediaMTX + WebRTC (WHEP) + FFmpeg** — supports the drone video-streaming path using the bundled clips.
- **Playwright** — drives browser-based, multi-participant QA scenarios.
- **Docker + Docker Compose** — packages and runs the application services consistently.
- **Nginx** — serves the production-style static frontend in the documented Docker configuration.

---

## 🗂️ Repository map

```text
project-root/
│
├── frontend/                  # React + Cesium cockpit
│   └── src/
│       ├── pages/             # Cockpit pages
│       └── components/        # UI components, including telemetry
│
├── backend/                   # Express + Socket.IO services
│   └── src/
│
├── simulator/                 # Drone and dock state machines
│   └── src/
│
├── video/                     # MediaMTX video-streaming setup
│
├── protocol/                  # Shared topics, payloads & commands
│
├── sentinelqa/                # Playwright QA, exploration & mutation
│
├── deploy/                    # Deployment configuration
├── docs/                      # Requirements, architecture, security & runbooks
│
├── docker-compose.yml
├── docker-compose.qa.yml
├── .env.example
└── README.md
```

### Where to explore

| Want to understand… | Start here |
|---|---|
| Product requirements and feature coverage | [`docs/01-requirements-matrix.md`](docs/01-requirements-matrix.md) |
| System design and service boundaries | [`docs/02-architecture.md`](docs/02-architecture.md) |
| SentinelQA and its verification approach | [`docs/07-sentinelqa.md`](docs/07-sentinelqa.md) |
| Security considerations | [`docs/08-security-review.md`](docs/08-security-review.md) |
| Production deployment | [`docs/09-deployment-runbook.md`](docs/09-deployment-runbook.md) |
| Telemetry freshness rules | [`docs/freshness-policy.md`](docs/freshness-policy.md) |
| Control API, faults, socket protocol, and extension points | [`docs/reference.md`](docs/reference.md) |

---

## 🔍 Design principles

These principles describe the behaviours the project is built to support:

| Principle | How it appears in AapdaSetu |
|---|---|
| **Shared context** | Responders join the same incident and view the same map-based operational picture. |
| **Visible freshness** | Drone video and telemetry carry freshness information instead of implying that every value is current. |
| **Acknowledged communication** | Orders and alerts have delivery and acknowledgement receipts. |
| **Continuity** | Late participants receive catch-up context; closed incidents remain reviewable. |
| **Evidence-based verification** | SentinelQA compares participant views against independent truth sources. |
| **Reproducibility** | Seeded exploration makes selected exploratory runs repeatable. |

---

## 🚀 Run the project

The project-specific AapdaSetu entry point is the incident owner interface. The drone cockpit foundation also has a standalone simulator/control-panel workflow.

<details open>
<summary><strong>▶ Start AapdaSetu</strong></summary>

1. Create a local environment file and set the owner key:

   ```bash
   cp .env.example .env
   ```

   Set `OWNER_ACCESS_KEY` in `.env` before starting the application.

2. Build and start the services:

   ```bash
   docker compose up -d --build
   ```

3. Open the configured cockpit port and sign in at `/owner`.

For deployment configuration, HTTPS proxy setup, production environment, and backup / restore, see [`docs/09-deployment-runbook.md`](docs/09-deployment-runbook.md).

</details>

<details>
<summary><strong>🧪 Run SentinelQA</strong></summary>

Start the isolated QA stack using `docker-compose.qa.yml` and its documented command, then run:

```bash
cd sentinelqa
npm ci
npx playwright install chromium
npm run smoke
```

Other available suites:

```bash
npm run regression
npm run explore -- --seed 7
npm run mutation
```

</details>

<details>
<summary><strong>🚁 Run the standalone drone cockpit foundation</strong></summary>

The cockpit foundation can be run with Docker Compose Watch. This workflow is useful when working on the drone simulator, video, or control panel.

```bash
git clone https://github.com/FlytBaseAILabs/flytbase-ahc-swe-qa-hackathon.git
cd flytbase-ahc-swe-qa-hackathon
docker compose watch
```

When the logs show `Watch enabled`, open:

- Cockpit: <http://localhost:4010>
- Control panel: <http://localhost:4000/dashboard>

The first build downloads images and requires internet access. Docker, Git, and free ports `4000`, `4010`, `8554`, `8889`, and `8189` (TCP/UDP) are required. Node.js and npm are not required for this Docker workflow.

</details>

<details>
<summary><strong>🛠️ Useful development commands</strong></summary>

```bash
# Follow backend logs
docker compose logs -f backend

# Rebuild and start services
docker compose up --build

# Production-style frontend behind Nginx
docker compose -f docker-compose.yml up --build

# Stop services
docker compose down
```

With the standalone cockpit's `docker compose watch` workflow, frontend edits update in the browser, while backend and simulator edits restart their containers. Protocol changes affect the dependent services; changing a `package.json` triggers an image rebuild.

</details>

<details>
<summary><strong>🧯 Troubleshooting</strong></summary>

| Symptom | Check |
|---|---|
| Map is blank | Map tiles require internet. Try `MAP_TILES=osm` in `.env`. |
| Video is off | Inspect `docker compose logs video backend` and start video from the control panel. |
| Video is black on Windows | Verify Docker Desktop uses WSL2 and that ports `8889` and `8189` (TCP/UDP) are available. |
| Socket is disconnected | Check backend health with `curl localhost:4000/api/health`. |
| Port is already in use | Change the relevant port mapping in `docker-compose.yml` and update `API_URL` in `.env`. |
| Changes do not appear | Use `docker compose watch` or rebuild the affected service. |
| Frontend has a line-ending startup error | Check CRLF line endings; use the current repository `.gitattributes` / Dockerfile fix and rebuild the frontend without cache. |

</details>

---

## 💡 What makes the project interesting

AapdaSetu brings together several engineering challenges that are usually considered separately:

- **Real-time collaboration:** multiple participants need a consistent view of a changing incident.
- **Geospatial visualization:** drones, crews, hazards, and zones need to be understood in a shared map context.
- **Streaming and telemetry:** video and device data need to reach the cockpit with clear freshness information.
- **Operational messaging:** instructions need delivery and acknowledgement visibility, not just a send action.
- **Multi-user correctness:** the experience must remain consistent across different participants.
- **Independent quality verification:** test results need to be checked against sources beyond the UI itself.

That combination makes AapdaSetu more than a dashboard: it is a coordinated incident workflow paired with a way to verify that workflow.

---

<div align="center">

## 🚨 One incident. One connected response. One verifiable record.

**AapdaSetu — Connecting responders, synchronizing intelligence, and verifying every action.**

</div>
