**HumanISE.info** is an information radiator software system designed to gather, consolidate, aggregate, and visualize research and development (R&D) activities. Its primary purpose is to enhance organizational agility in managing research operations, tracking performance, and aligning activities with strategic objectives.

The system serves two main user personas:
* **Researcher:** Explores R&D activities, personnel details, active projects, publication outputs, venues, and strategic alignment.
* **Coordinator (Manager):** Monitors organizational R&D performance, manages projects and personnel structures, tracks indicators (KPIs), identifies trends, and supports strategic planning and decision-making.

---

## System Landscape Overview

HumanISE.info acts as a centralized aggregation and visualization system situated between external data providers and end users. It processes raw administrative, scholarly, and strategic data, normalizes it, and presents it via interactive dashboards.

![C4 Model](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/docs/c4-model.svg)

### External Integrations

HumanISE.info integrates with four primary external data sources:
1. **HR Data Sources:** Institutional systems (e.g., INESC TEC HR) containing structural information on researchers, organizational centers, roles, and affiliations.
2. **Scholarly Metadata Sources:** External or institutional repositories containing publication details, venue indices, citation data, author lists, and research outputs.
3. **Projects & Grants Data Sources:** Systems hosting project portfolios, consortium details, funding allocations, proposals, and grant metrics.
4. **Strategic Planning Data Sources:** Repositories containing institutional strategic commitments, targets, and Key Performance Indicators (KPIs).

---

## Architectural Layers & Container Breakdown

HumanISE.info is structured into three distinct operational layers: **Presentation Layer**, **Services Layer**, and **Data Ingestion Layer**.

---

### 1. Presentation Layer

The Presentation Layer follows a microfrontend architecture, allowing domain-specific UI components to be developed, deployed, and scaled independently.

The microfrontend architecture can be implemented using [Modular Federation](#) ([NOTE: under decision](https://github.com/FEUP-MEIC-DS-2026-27/h.i/discussions/197)).

#### 1.1 Dashboard UI
* **Technology / Type:** Microfrontend Shell (Frontend). 
* **Description:** The primary web interface for the system. It acts as the container application that provides navigation, global layout composition, and runtime integration of the individual microfrontends.
* **Interactions:**
  * Serves **Researchers** and **Coordinators**.
  * Dynamically loads and composes all microfrontend modules (Strategic Alignment, People & Teams, Publications & Venues, Projects & Grants).

#### 1.2 Strategic Alignment Microfrontend
* **Technology / Type:** Web Microfrontend (Frontend).
* **Description:** Provides views and dashboards for strategic objectives, R&D activity alignment, KPIs, and progress indicators.
* **Interactions:**
  * Loaded by **Dashboard UI**.
  * Fetches domain data via **API Gateway** over `HTTPS/JSON`.

#### 1.3 People & Teams Microfrontend
* **Technology / Type:** Web Microfrontend (Frontend).
* **Description:** Renders organizational structures, researcher profiles, team compositions, expertise maps, capacity planning, and institutional affiliations.
* **Interactions:**
  * Loaded by **Dashboard UI**.
  * Fetches domain data via **API Gateway** over `HTTPS/JSON`.

#### 1.4 Publications & Venues Microfrontend
* **Technology / Type:** Web Microfrontend (Frontend).
* **Description:** Displays bibliometric data, scholarly publication outputs, publication venues, impact metrics, and associated indicators.
* **Interactions:**
  * Loaded by **Dashboard UI**.
  * Fetches domain data via **API Gateway** over `HTTPS/JSON`.

#### 1.5 Projects, Consortia & Grants Microfrontend
* **Technology / Type:** Web Microfrontend (Frontend).
* **Description:** Visualizes active and historical projects, consortium networks, active grant funding, proposal statuses, and financial distributions.
* **Interactions:**
  * Loaded by **Dashboard UI**.
  * Fetches domain data via **API Gateway** over `HTTPS/JSON`.

---

### 2. Services Layer

The Services Layer implements a domain-driven microservices pattern. Each domain service manages its own dataset and exposes specialized REST APIs.

#### 2.1 API Gateway
* **Technology / Type:** Cloud API Gateway (Backend)
* **Description:** Serves as the single backend access point for the Dashboard UI and Microfrontends. Handles request routing, security, and payload aggregation.
* **Interactions:**
  * Receives requests from all Microfrontends via `HTTPS/JSON`.
  * Routes incoming traffic to the respective domain backend services (`Strategic`, `People`, `Publications`, `Projects`) over `HTTPS/JSON`.

#### 2.2 Strategic Alignment Services
* **Technology / Type:** Backend Service (Core Service)
* **Description:** Encapsulates business logic for strategic objectives, organizational priorities, target KPIs, and activity mappings.
* **Interactions:**
  * Handles requests routed from **API Gateway**.
  * Performs CRUD operations on **Strategic Alignment Database**.
  * Consumes and produces domain events on the **R&D Event Streaming Platform**.

#### 2.3 Strategic Alignment Database
* **Technology / Type:** Relational Database (Database)
* **Description:** Stores strategic objectives, performance targets, mapping rules, and derived alignment indicators.
* **Interactions:**
  * Read/Write interactions restricted to **Strategic Alignment Services**.

#### 2.4 People, Roles & Teams Services
* **Technology / Type:** Backend Service (Core Service)
* **Description:** Manages core domain logic for researcher identities, organizational hierarchies, team assignments, skill taxonomies, and affiliations.
* **Interactions:**
  * Handles requests routed from **API Gateway**.
  * Performs CRUD operations on **People & Teams Database**.
  * Consumes and produces domain events on the **R&D Event Streaming Platform**.

#### 2.5 People & Teams Database
* **Technology / Type:** Relational Database (Database)
* **Description:** Stores persistent records of researchers, teams, roles, organizational units, and expertise tags.
* **Interactions:**
  * Read/Write interactions restricted to **People, Roles & Teams Services**.

#### 2.6 Publications & Venues Services
* **Technology / Type:** Backend Service (Core Service)
* **Description:** Manages data pipelines and queries related to research papers, conference/journal venues, author lists, and bibliometrics.
* **Interactions:**
  * Handles requests routed from **API Gateway**.
  * Performs CRUD operations on **Publications & Venues Database**.
  * Consumes and produces domain events on the **R&D Event Streaming Platform**.

#### 2.7 Publications & Venues Database
* **Technology / Type:** Relational Database (Database)
* **Description:** Holds records of scholarly works, venue classifications, bibliometric data, and author links.
* **Interactions:**
  * Read/Write interactions restricted to **Publications & Venues Services**.

#### 2.8 Projects, Consortia & Grants Services
* **Technology / Type:** Backend Service (Core Service)
* **Description:** Owns domain logic for projects, consortia partnerships, funding bodies, grant allocations, and proposals.
* **Interactions:**
  * Handles requests routed from **API Gateway**.
  * Performs CRUD operations on **Projects, Consortia & Grants Database**.
  * Consumes and produces domain events on the **R&D Event Streaming Platform**.

#### 2.9 Projects, Consortia & Grants Database
* **Technology / Type:** Relational Database (Database)
* **Description:** Persists project metadata, partner configurations, financial metrics, and grant status histories.
* **Interactions:**
  * Read/Write interactions restricted to **Projects, Consortia & Grants Services**.

---

### 3. Data Ingestion Layer

The Data Ingestion Layer handles asynchronous data extraction, transformation, and event-driven data propagation into the core domain services.

#### 3.1 R&D Event Streaming Platform
* **Technology / Type:** Apache Kafka (Event Streaming)
* **Description:** The central event backbone of the architecture. Decouples batch/streaming data ingestion processors from downstream domain microservices by handling standardized domain event delivery.
* **Interactions:**
  * Receives normalized domain events from all Data Processors.
  * Facilitates publish-subscribe communication with Core Domain Services.

#### 3.2 Strategic Alignment Data Processor
* **Technology / Type:** Data Collection Service (Data Collection)
* **Description:** Extracts raw planning data and KPI targets from source systems, normalizes the data into standard domain events, and publishes them to Kafka.
* **Interactions:**
  * Pulls data from **Strategic Planning Data Sources**.
  * Publishes and subscribes to events on the **R&D Event Streaming Platform**.

#### 3.3 People & Teams Data Processor
* **Technology / Type:** Data Collection Service (Data Collection)
* **Description:** Extracts HR structures, researcher updates, and affiliation changes, transforming them into standardized events.
* **Interactions:**
  * Pulls data from **HR Data Sources**.
  * Publishes and subscribes to events on the **R&D Event Streaming Platform**.

#### 3.4 Publications & Venues Data Processor
* **Technology / Type:** Data Collection Service (Data Collection)
* **Description:** Ingests scholarly metadata, publication updates, and venue information from external repositories.
* **Interactions:**
  * Pulls data from **Scholarly Metadata Sources**.
  * Publishes events to the **R&D Event Streaming Platform**.

#### 3.5 Projects, Consortia & Grants Data Processor
* **Technology / Type:** Data Collection Service (Data Collection)
* **Description:** Ingests grant details, funding allocations, and consortium membership updates from project management systems.
* **Interactions:**
  * Pulls data from **Projects & Grants Data Sources**.
  * Publishes events to the **R&D Event Streaming Platform**.
```
