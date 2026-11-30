**HumanISE.info** is an information radiator software system designed to gather, consolidate, aggregate, and visualize research and development (R&D) activities. Its primary purpose is to enhance organizational agility in managing research operations, tracking performance, and aligning activities with strategic objectives.

The system serves two main user personas:
* **Researcher:** Explores R&D activities, personnel details, active projects, publication outputs, venues, and strategic alignment.
* **Coordinator (Manager):** Monitors organizational R&D performance, manages projects and personnel structures, tracks indicators (KPIs), identifies trends, and supports strategic planning and decision-making.

 
## System Landscape Overview

HumanISE.info acts as a centralized aggregation and visualization system situated between external data providers and end users. It processes raw administrative, scholarly, and strategic data, normalizes it, and presents it via interactive dashboards.

![HumanISE.info container diagram](images/c4-model.svg)

The [repository copy of the C4 diagram](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/docs/c4-model.svg) is also used in the project README. Update both copies when the integrated architecture changes.

See the [original architecture page](Original-Wiki-Technical-and-Design#humaniseinfo-architecture-overview) for the previous C4 diagram, the INESC TEC example dashboard, and the initial design.

### External Integrations

The [main repository](https://github.com/FEUP-MEIC-DS-2026-27/h.i) defines the integrated stack. Some services use published container images from team repositories, including People & Teams, Publications, Projects, Search, Project Status and Strategic Alignment.

- **Researchers and Teams:** A People & Teams administrator can configure a JSON URL or service-local file for manual researcher ingestion. The real institutional HR connector is a separate integration. [Researcher ingestion](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/docs/researcher-ingestion.md)
- **Publications and Venues:** Publications are imported from scholarly metadata providers, including ORCID, OpenAlex and Crossref. The conference importer extracts structured metadata from conference pages using Ollama. [Publications API](Publications-API) · [Conference importer](https://github.com/FEUP-MEIC-DS-2026-27/h.i/tree/main/federation-value-areas/services/conference-importer)
- **Projects and activities:** Projects owns the project records. Search indexes Projects and Events data in Elasticsearch and processes project updates from Kafka. Events and financial analytics also provide development fixture data.
- **Strategic goals and indicators:** VA4 runs strategic planning, metrics and dashboard services. Its metrics service imports publications indicators on a schedule and consumes indicator events. The checked-in stack includes event and measurement simulators for development.

## Architectural Layers & Container Breakdown

HumanISE.info is structured into three distinct operational layers: **Presentation Layer**, **Services Layer**, and **Data Ingestion Layer**.

### 1. Presentation Layer

The Presentation Layer follows a microfrontend architecture, allowing domain-specific UI components to be developed, deployed, and scaled independently.

The shell and its remotes use React, TypeScript, Rsbuild, Module Federation, and a shared Bootstrap theme. The shell owns navigation, routing, and account state. The four remotes publish versioned `./App` modules under `/va1` through `/va4`. The [original discussion](https://github.com/FEUP-MEIC-DS-2026-27/h.i/discussions/197) records the design decision.

#### 1.1 Dashboard UI
* **Technology / Type:** Microfrontend Shell (Frontend). 
* **Description:** The primary web interface for the system. It acts as the container application that provides navigation, global layout composition, and runtime integration of the individual microfrontends.
* **Interactions:**
  * Serves **Researchers** and **Coordinators**.
  * Dynamically loads and composes all microfrontend modules (Strategic Alignment, People & Teams, Publications & Venues, Projects & Grants).

The overview embeds VA4's commitments radar, the header can render VA2's notifications widget, and the global profile loads VA4's profile section alongside the My Events link. Customizable UI is a separate remote reached from the shell navigation.

#### 1.2 Microfrontends
* **Technology / Type:** Web Microfrontend (Frontend).
* **Description:** Provides views and dashboards for the four different value areas, namely: 
  - strategic objectives, R&D activity alignment, KPIs, and progress indicators; 
  - organizational structures, researcher profiles, team compositions, expertise maps, capacity planning, and institutional affiliations;
  - bibliometric data, scholarly publication outputs, publication venues, impact metrics, and associated indicators;
  - active and historical projects, consortium networks, active grant funding, proposal statuses, and financial distributions.
* **Interactions:**
  * Loaded by **Dashboard UI**.
  * Uses same-origin API paths through the shell's Nginx gateway in Docker.

The shell and VA1–VA3 are built from the main repository. The real VA4 frontend and backends are published by the [Strategic Alignment repository](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment). The main repository's `apps/va4` is a frontend development and CI stub. The [feature-team integration guide](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/docs/integration.md) describes the remote and session contracts.

### 2. Services Layer

The Services Layer implements a domain-driven microservices pattern. Each domain service manages its own dataset and exposes specialized REST APIs.

#### 2.1 API Gateway
The shell's Nginx container serves the SPA and routes `/remotes/`, public APIs, and protected APIs to their upstreams. It uses service names and internal HTTP ports on the Compose network. Browser traffic uses HTTP in local Compose and can use HTTPS through a separately managed TLS proxy. Project Status and VA4 metrics also use server-sent events for live updates. [Gateway configuration](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/deploy/nginx-shell.conf)

The shell owns `/login` and the protected `/profile` route. The authentication BFF manages an OIDC session backed by Redis and an HTTP-only browser cookie. Nginx verifies the session for `/api/protected/` routes and the domain service checks access to its resources. Development and demo login use Keycloak. The HTTPS overlay uses an external OIDC provider. [Authentication guide](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/docs/authentication.md)

#### 2.2 Services
* **Technology / Type:** Backend Service (Core Service)
* **Description:** Encapsulates business logic for each value area.
* **Interactions:**
  * Handles requests routed from **API Gateway**.
  * Performs CRUD operations on the **Databases**.
  * Consumes and produces domain events on the **R&D Event Streaming Platform**.

##### VA1 Researchers and Teams

- **People & Teams** owns researcher and team data, membership records, and VA1 role assignments. [People & Teams API contract](https://github.com/FEUP-MEIC-DS-2026-27/People_Teams_Service/blob/main/docs/api-contract.md)
- **Collaboration Network Service** (`collaboration-network-service`) provides the researcher and interactive graphs in **Collaborations** (`/va1/collaborations`). It reads researcher, project, topic, and publication data from People & Teams. The gateway validates the shared session for `/api/collaboration/*` and forwards the verified identity to the service. [Service repository](https://github.com/FEUP-MEIC-DS-2026-27/Collaboration_Network_Service) · [Compose services](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/compose.yaml#L567-L586) · [Gateway route](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/deploy/nginx-shell.conf#L166-L174)

**VA1 permissions.** The VA1 backend services manage and enforce access to the resources they own. The shared authentication layer validates the user's session and provides their verified identity. People & Teams manages the VA1 role assignments, and each VA1 service applies its own resource-level access rules using that identity. [Authentication and domain API integration](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/docs/integration.md#protected-domain-apis)

#### 2.3 Databases
Services own their storage. PostgreSQL is used by Publications, Projects, analytics, VA4 and the shared feedback service. Events uses MongoDB, Search maintains an Elasticsearch index, and the authentication BFF keeps sessions in Redis. [Compose service definitions](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/compose.yaml)

### 3. Data Ingestion Layer

The Data Ingestion Layer handles asynchronous data extraction, transformation, and event-driven data propagation into the core domain services.

#### 3.1 R&D Event Streaming Platform
Kafka supports asynchronous flows. The shared broker carries financial analytics, funding and strategic indicator messages. Project updates, Project Status and partner activity have separate brokers in the integrated stack. Search and the Project Status source consumer use the project updates stream after importing the current state through the Projects API.

#### 3.2 Data Processors
Ingestion depends on the domain. Some services read REST APIs or files, some jobs import on a schedule, and some consumers process Kafka events. For example, VA4's scheduled publications import reads the Publications API directly. Separate development simulators publish sample indicator events.

## Running the system

Local Docker Compose exposes the shell on port 80 by default. Rsbuild development starts the shell and four frontend remotes on ports 3000–3004. The VM deployment script generates an HTTP overlay, optionally with demo authentication, and the separately managed HTTPS setup uses an external TLS proxy and OIDC provider. [Getting started and deployment](https://github.com/FEUP-MEIC-DS-2026-27/h.i#run-the-integrated-application-locally) · [CI and development practices](devCoPs)

## Why this architecture: A Cook's Tour

More important than to know the architecture of the system, is to understand the architectural and design problems that it addresses, what were the options, and which decisions were made.

In order to design the architecture, we followed a pattern-based approach, addressing one problem at a time, selecting candidate patterns, choosing the best patterns for our context, recording the decisions using [a modified version of a minimal Architectural Decision Record](https://github.com/adr/madr), and then finally apply the patterns.

### How to manage the data involved? Where to store it?
**h.i** is a dashboard platform to visualize information gathered from, and stored in, several distinct data sources.

At its essence, a dashboard can be seen as a [data-centered style system](https://kilthub.cmu.edu/articles/An_Introduction_to_Software_Architecture/6603365/files/12093737.pdf), therefore having as its core component a data repository, either a database or a blackboard, or both, serving a set of applications.

### How to effectively decouple data, views and interaction?
**h.i** is expected to provide different views over different data sources and different ways of interacting with them. It is important to have all of them as independent as possible, with loose coupling.

The most common solution to the decoupling of different types of components is to organize them in [layers](https://en.wikipedia.org/wiki/Multitier_architecture), such as: presentation, services and data layers.

### How to easily design, integrate and deploy new perspectives, views, and indicators in the overall dashboard?
**h.i** is expected to allow the separation of views, data, and interaction, so that they can be developed independently and easily composable.

The most common solution to this problem is addressed by [Model-View-Controller design pattern](https://en.wikipedia.org/wiki/Model–view–controller).

### How to cope with data that evolves and may lead to inconsistencies?
**h.i** is expected to provide a consolidated perspective over a myriad of data, but the dynamics of each kind of data might be a challenge.

The most common solution to this problem is addressed by [Pipes-and-Filters design pattern](https://architectural-patterns.net/pipe-and-filter).

### How to organize the different areas into one or more deployable/executable components?
**h.i** is expected to deliver changes rapidly, frequently and reliably in order to keep up with the frequents change needs, and developed by many small, loosely coupled, cross-functional teams, automatically delivering into production servers as frequent as possible.

The most common solution to this problem is addressed by [Microservices architecture pattern](https://martinfowler.com/articles/microservices.html).

### How to scale frontend development so that many teams can work simultaneously on a large and complex product?
**h.i** is expected to be a single page application composing different smaller applications, e.g. developed as microservices, into a whole uniform and cohesive application that can developed and deployed independently by different teams concurrently.

The most common solution to this problem is addressed by [Micro Frontend architecture pattern](https://martinfowler.com/articles/micro-frontends.html).

### How to deploy a service to a host without polluting the hosting environment, possibly making it unable to host incompatible applications?
**h.i** is expected to be easy to deliver, piece by piece, team by team, without the burden of maintaing uniformity among different environments and maintaining consistency of different tools and their versions on many machines.

The most common solution to this problem is addressed by [Containerized Apps pattern](https://www.cnpatterns.org/infrastructure-cloud/containerized-apps).


### Record architecture decisions

Raise design questions in [GitHub Discussions](https://github.com/FEUP-MEIC-DS-2026-27/h.i/discussions). When the team makes a decision, document the problem, the decision, and its rationale in the relevant guide and link the discussion.





