<p align="center">
  <img src="docs/RightRain_Logo.png" alt="RightRain Logo" width="320" />
</p>

<h1 align="center">RightRain — IoT Agricultural Sensing Platform</h1>

<p align="center">
  <em>Connect from Anywhere, Anyway</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white" alt="AWS EC2" />
  <img src="https://img.shields.io/badge/MQTT-EMQX%20TLS-660066?logo=eclipsemosquitto&logoColor=white" alt="MQTT" />
  <img src="https://img.shields.io/badge/FastAPI-Python%203.10-009688?logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/MongoDB-NoSQL-47A248?logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Android-Java%20%2F%20Kotlin-3DDC84?logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/Hardware-ESP8266-E7352C?logo=espressif&logoColor=white" alt="ESP8266" />
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License" />
</p>

**RightRain** is an end-to-end **IoT Agricultural Sensing System** developed in **2023** for **FETIN** (Inatel's Technological Fair). Built to make precision agriculture accessible to small and medium-sized farms, the platform collects environmental and soil telemetry from field **ESP8266** sensor nodes, ingests data through a **TLS-encrypted MQTT** broker into a **containerized cloud back-end on AWS EC2**, and delivers real-time maps and historical analytics to a native **Android** application.

---

## Table of Contents

- [System & DevOps Architecture](#system--devops-architecture)
- [Container & Cloud Engineering Highlights](#container--cloud-engineering-highlights)
- [Monitored Telemetry](#monitored-telemetry)
- [Tech Stack](#tech-stack)
- [API Endpoints](#api-endpoints)
- [Repository Structure](#repository-structure)
- [Running the Containers](#running-the-containers)
- [Mobile Application Preview](#mobile-application-preview)
- [Future Improvements](#future-improvements)
- [License](#license)

---

## System & DevOps Architecture

The platform follows a **decoupled, event-driven containerized architecture** separating telemetry ingestion from client-facing API reads:

```mermaid
flowchart LR
    subgraph Edge["Field / IoT Edge Layer"]
        ESP["ESP8266 (NodeMCU)<br/>DHT11 · Soil Moisture · GPS · NTP"]
    end

    subgraph Broker["Managed Messaging Layer"]
        EMQX["EMQX Cloud Broker<br/>MQTT over TLS (Port 8883)<br/>Topic: rightrain/data"]
    end

    subgraph EC2["AWS EC2 Host (Docker Engine)"]
        MQTT["Container 1: MQTT Worker<br/>back-end/mqtt_processing<br/>Python 3.10 · paho-mqtt · CA Cert"]
        API["Container 2: REST API<br/>back-end/app<br/>Python 3.10 · FastAPI · Uvicorn :8000"]
    end

    subgraph Data["Data Layer"]
        MONGO[("MongoDB<br/>db: rightrain<br/>collections: devices, users")]
    end

    subgraph Client["Mobile Client"]
        ANDROID["Android App (Java / Kotlin)<br/>Mapbox Maps · MPAndroidChart · Volley"]
    end

    ESP -- "JSON Telemetry<br/>MQTTS :8883 (BearSSL)" --> EMQX
    EMQX -- "TLS / WebSockets<br/>Subscribed Stream" --> MQTT
    MQTT -- "Insert Time-Series Docs<br/>(PyMongo)" --> MONGO
    API <-- "Async Queries & Aggregations<br/>(Motor)" --> MONGO
    ANDROID <-- "REST / JSON + JWT Bearer<br/>HTTP :8000" --> API
```

### Data Flow
1. **Field Telemetry Collection**: ESP8266 nodes synchronize UTC timestamps via NTP (`pool.ntp.org`), read environmental sensors, and publish JSON payloads every 5 seconds to `rightrain/data` over TLS (`8883`) using BearSSL fingerprint verification.
2. **Asynchronous Ingestion (`mqtt_processing` container)**: A dedicated Docker container runs a continuous `paho-mqtt` subscriber authenticated against **EMQX Cloud** with CA certificate verification, persisting each reading into MongoDB (`rightrain.devices`).
3. **Stateless Query API (`app` container)**: A separate **FastAPI** + **Uvicorn** container serves OAuth2/JWT-authenticated endpoints backed by **Motor** (async MongoDB driver), aggregating the latest state per device and querying time-windowed sensor history.
4. **Mobile Visualization**: The native **Android** app plots sensor stations on **Mapbox** maps, renders historical time-series graphs with **MPAndroidChart**, and runs background notification checks via **WorkManager**.

---

## Container & Cloud Engineering Highlights

- **Service Isolation via Dual Docker Containers**: Decoupling the long-lived MQTT ingestion worker (`back-end/mqtt_processing/Dockerfile`) from the HTTP API (`back-end/app/Dockerfile`) prevents telemetry bursts or broker reconnects from impacting mobile API availability and allows each workload to be built, restarted, and scaled independently on **AWS EC2**.
- **Transport-Layer Security for IoT Traffic**: End-to-end TLS (`8883`) is enforced on both sides of the MQTT broker—SHA-1 fingerprint pinning on ESP8266 firmware and CA certificate verification (`certs/`) inside the Python MQTT container.
- **Non-Blocking API & Server-Side Aggregation**: Uses `uvicorn` + `motor` for asynchronous I/O and delegates latest-reading extraction to a MongoDB aggregation pipeline (`$match` → `$group` with `$last` → `$replaceRoot`), minimizing payload overhead to mobile clients.
- **Stateless Authentication**: Uses OAuth2 Password Flow issuing `HS256` JWT Bearer tokens with `bcrypt` password verification.

---

## Monitored Telemetry

The ingestion schema and API support the following agricultural and meteorological metrics per geo-tagged device:

- **Temperature** (`°C`) & **Air Humidity** (`%`)
- **Soil Humidity** (`%`) & **Soil pH** (`0–14`)
- **Rainfall** (`mm`) & **Rain Detection** (`bool`)
- **Wind Speed** & **Wind Direction** (`N / S / E / W`)
- **Atmospheric Pressure** & **Luminosity**
- **GPS Coordinates** (`latitude`, `longitude`) & ISO-8601 UTC **Timestamp**

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Cloud & Containers** | AWS EC2, Docker (`python:3.10.6` containers), EMQX Cloud Serverless MQTT |
| **Telemetry Ingestion** | Python 3.10, `paho-mqtt` (TLS / WebSockets), `pymongo` |
| **REST API** | Python 3.10, FastAPI, Uvicorn, Motor (Async MongoDB), Pydantic, PyJWT, Passlib (BCrypt) |
| **Database** | MongoDB |
| **IoT Firmware** | ESP8266 (NodeMCU), Arduino C++, `PubSubClient`, `WiFiClientSecureBearSSL`, `DHT`, `NTPClient` |
| **Mobile Front-end** | Android (Java / Kotlin), Volley, Mapbox Maps SDK, MPAndroidChart, AndroidX WorkManager |

---

## API Endpoints

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/` | Public | Service health / root check |
| `POST` | `/register` | Public | Register a new user account |
| `POST` | `/token` | Public | Authenticate user and issue JWT Bearer token |
| `GET` | `/home/{u_id}` | Bearer | Return the latest telemetry snapshot for every device owned by the user |
| `GET` | `/home/{u_id}/{d_id}` | Bearer | Retrieve sensor readings for a specific device |
| `GET` | `/home/{u_id}/{d_id}/{sensor}` | Bearer | Query historical sensor values filtered by `start_date` and `end_date` |

---

## Repository Structure

```text
right-rain/
├── back-end/
│   ├── app/                      # Container 2: FastAPI REST API + JWT Auth
│   │   ├── Dockerfile
│   │   ├── app.py
│   │   ├── auth.py
│   │   └── requirements.txt
│   └── mqtt_processing/          # Container 1: TLS MQTT Subscriber Worker
│       ├── Dockerfile
│       ├── certs/
│       ├── mqtt_process.py
│       ├── local_mqtt_process.py
│       └── requirements.txt
├── firmware/                     # ESP8266 Arduino sketches & sample JSON payloads
├── front-end/
│   └── right-rainAS/             # Native Android Studio project (Java / Kotlin)
└── docs/                         # Architecture diagrams, presentation, and app screenshots
```

---

## Running the Containers

### 1. Build & Run the FastAPI Container

Configure your MongoDB connection string in `back-end/app/app.py` and JWT secret in `back-end/app/auth.py`, then run:

```bash
cd back-end/app
docker build -t rightrain-api .
docker run -d --name rightrain-api -p 8000:8000 rightrain-api
```

### 2. Build & Run the MQTT Ingestion Container

Configure the broker host, credentials, CA certificate path, and MongoDB connection string in `back-end/mqtt_processing/mqtt_process.py`, then run:

```bash
cd back-end/mqtt_processing
docker build -t rightrain-mqtt .
docker run -d --name rightrain-mqtt rightrain-mqtt
```

---

## Mobile Application Preview

| Login | Devices & Map | Historical Charts | Navigation |
| :---: | :---: | :---: | :---: |
| <img src="docs/login.jpeg" width="180" alt="Login Screen" /> | <img src="docs/devices.jpeg" width="180" alt="Devices Map Screen" /> | <img src="docs/charts.jpeg" width="180" alt="Sensor Charts Screen" /> | <img src="docs/sidebar.jpeg" width="180" alt="Navigation Drawer" /> |

---

## Future Improvements

### DevOps & Cloud Infrastructure
- **Container Orchestration & IaC**: Add a `docker-compose.yml` for one-command local multi-container setup and codify AWS infrastructure (EC2/ECS, Security Groups, Secrets Manager) with **Terraform**.
- **Reverse Proxy & HTTPS Termination**: Place **Nginx** or an **AWS Application Load Balancer + ACM** in front of FastAPI to enforce HTTPS rather than exposing port `8000` directly over HTTP.
- **Configuration & Container Hardening**: Inject MongoDB, EMQX, and JWT secrets purely via environment variables / AWS Secrets Manager, switch to slim multi-stage images (`python:3.10-slim`), run as a non-root user, and add Docker `HEALTHCHECK` probes.
- **CI/CD & Observability**: Add GitHub Actions pipelines for automated tests, image vulnerability scanning (Trivy), and registry pushes (AWS ECR), paired with structured logging and Prometheus/Grafana metrics.

### IoT & Product Roadmap
- **LoRaWAN Support**: Add LoRa gateway integration for long-range, low-power rural connectivity beyond Wi-Fi coverage.
- **Predictive Analytics**: Apply Deep Learning models to historical telemetry for irrigation demand and weather anomaly forecasting.
- **Satellite Monitoring**: Integrate computer-vision analysis over satellite imagery for large-scale crop health tracking.

---

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
