**HumanISE.info** is an information radiator software system designed to gather, consolidate, aggregate, and visualize research and development (R&D) activities. Its primary purpose is to enhance organizational agility in managing research operations, tracking performance, and aligning activities with strategic objectives.

The system serves two main user personas:
* **Researcher:** Explores R&D activities, personnel details, active projects, publication outputs, venues, and strategic alignment.
* **Coordinator (Manager):** Monitors organizational R&D performance, manages projects and personnel structures, tracks indicators (KPIs), identifies trends, and supports strategic planning and decision-making.

 
## System Landscape Overview

HumanISE.info acts as a centralized aggregation and visualization system situated between external data providers and end users. It processes raw administrative, scholarly, and strategic data, normalizes it, and presents it via interactive dashboards.

![C4 Model](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/docs/c4-model.svg)

### External Integrations

HumanISE.info integrates with four primary external data sources:
1. **HR Data Sources:** Institutional systems (e.g., INESC TEC HR) containing structural information on researchers, organizational centers, roles, and affiliations.
2. **Scholarly Metadata Sources:** External or institutional repositories containing publication details, venue indices, citation data, author lists, and research outputs.
3. **Projects & Grants Data Sources:** Systems hosting project portfolios, consortium details, funding allocations, proposals, and grant metrics.
4. **Strategic Planning Data Sources:** Repositories containing institutional strategic commitments, targets, and Key Performance Indicators (KPIs).

## Architectural Layers & Container Breakdown

HumanISE.info is structured into three distinct operational layers: **Presentation Layer**, **Services Layer**, and **Data Ingestion Layer**.

### 1. Presentation Layer

The Presentation Layer follows a microfrontend architecture, allowing domain-specific UI components to be developed, deployed, and scaled independently.

The microfrontend architecture can be implemented using [Modular Federation](https://module-federation.io) ([NOTE: under decision](https://github.com/FEUP-MEIC-DS-2026-27/h.i/discussions/197)).

#### 1.1 Dashboard UI
* **Technology / Type:** Microfrontend Shell (Frontend). 
* **Description:** The primary web interface for the system. It acts as the container application that provides navigation, global layout composition, and runtime integration of the individual microfrontends.
* **Interactions:**
  * Serves **Researchers** and **Coordinators**.
  * Dynamically loads and composes all microfrontend modules (Strategic Alignment, People & Teams, Publications & Venues, Projects & Grants).

Example of an existing Dashboard from INESC TEC.

<img width="auto" height="auto" alt="SPA UI" src="https://github.com/user-attachments/assets/8be5424d-ba4c-44ef-bb7d-0c622494a17f" />

#### 1.2 Microfrontends
* **Technology / Type:** Web Microfrontend (Frontend).
* **Description:** Provides views and dashboards for the four different value areas, namely: 
  - strategic objectives, R&D activity alignment, KPIs, and progress indicators; 
  - organizational structures, researcher profiles, team compositions, expertise maps, capacity planning, and institutional affiliations;
  - bibliometric data, scholarly publication outputs, publication venues, impact metrics, and associated indicators;
  - active and historical projects, consortium networks, active grant funding, proposal statuses, and financial distributions.
* **Interactions:**
  * Loaded by **Dashboard UI**.
  * Fetches domain data via **API Gateway** over `HTTPS/JSON`.

### 2. Services Layer

The Services Layer implements a domain-driven microservices pattern. Each domain service manages its own dataset and exposes specialized REST APIs.

#### 2.1 API Gateway
* **Technology / Type:** Cloud API Gateway (Backend)
* **Description:** Serves as the single backend access point for the Dashboard UI and Microfrontends. Handles request routing, security, and payload aggregation.
* **Interactions:**
  * Receives requests from all Microfrontends via `HTTPS/JSON`.
  * Routes incoming traffic to the respective domain backend services (`Strategic`, `People`, `Publications`, `Projects`) over `HTTPS/JSON`.

#### 2.2 Services
* **Technology / Type:** Backend Service (Core Service)
* **Description:** Encapsulates business logic for each value area.
* **Interactions:**
  * Handles requests routed from **API Gateway**.
  * Performs CRUD operations on the **Databases**.
  * Consumes and produces domain events on the **R&D Event Streaming Platform**.

#### 2.3 Databases
* **Technology / Type:** Relational Database (e.g. [postgresql](https://www.postgresql.org), [ksql](https://www.confluent.io/blog/ksql-streaming-sql-for-apache-kafka/), ...)
* **Description:** Stores information useful for the services of each value area.
* **Interactions:**
  * Read/Write interactions to its respective value area's services.

### 3. Data Ingestion Layer

The Data Ingestion Layer handles asynchronous data extraction, transformation, and event-driven data propagation into the core domain services.

#### 3.1 R&D Event Streaming Platform
* **Technology / Type:** Apache Kafka (Event Streaming)
* **Description:** The central event backbone of the architecture. Decouples batch/streaming data ingestion processors from downstream domain microservices by handling standardized domain event delivery.
* **Interactions:**
  * Receives normalized domain events from all **Data Processors**.
  * Facilitates publish-subscribe communication with Core Domain Services.

#### 3.2 Data Processors
* **Technology / Type:** Data Collection Service (Data Collection)
* **Description:** Extracts raw from source systems, normalizes the data into standard domain events, and publishes them to Kafka.
* **Interactions:**
  * Pulls data from the respective **Data Sources**.
  * Publishes and subscribes to events on the **R&D Event Streaming Platform**.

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


### How to... ?
Is this over? Probably not, you are invited to add more architectural problems and solutions here as they appear, need to be addressed, and decisions are made. Meanwhile, raise the problems and discuss them using GitHub Discussions.





