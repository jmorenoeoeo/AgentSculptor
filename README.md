# AgentSculptor

AgentSculptor is a comprehensive framework designed for the management, detection, and deployment of smart agents. It provides a holistic system for managing the entire agent lifecycle, incorporating embedded data storage, advanced networking capabilities, and fine-grained configuration management.

## ✨ Features

*   **Smart Agent Management:** Centralized framework for lifecycle configuration, planning, and deployment of intelligent agents.
*   **Data Persistence:** Integrated data storage solutions (e.g., SQLite integration) for persistence of agent states, configurations, and evaluation results.
*   **Embedding and Search:** Services for semantic search and embedding management to optimize agent functionality and asset detection.
*   **Network Communication:** Tools for managing agent communication and deployment via specialized agents and clients.
*   **Policy and Detection:** Engine facilities for analyzing policies, detecting drift, and evaluating agent performance against predefined metrics.
*   **Security and Governance:** Configuration handling, certificate management, and detailed lifecycle logging (journal ceremony).
*   **Configuration Driven Deployment:** Ability to manage complex workflows and environment setup via configuration files (`.yaml`).

## 🚀 Getting Started

To set up and utilize AgentSculptor, follow these steps:

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/jmorenoeoeo/AgentSculptor.git
    cd AgentSculptor
    ```

2.  **Configuration Setup:**
    Configure the system using the provided configuration manifests to define deployment, evaluation, and operational rules:
    *   Edit `floci_config.yaml` for core operational parameters.
    *   Edit `evaluation_data.yaml` for defining evaluation metrics.
    *   Edit `github_pages_deploy.yaml` for defining deployment pipelines.

3.  **Build and Run Core Services:**
    Compile the necessary core service components and backend systems. Implementation focuses on agent core interactions, API handling, and database setup.

## ⚙️ Core Components Overview

The AgentSculptor framework is structured around several modules dedicated to different facets of agent operation:

### Core Agent Functions (`src/core/`)
This module handles the fundamental operations and planning of agents:
*   **Agent Actor (`actor.go`):** The core mechanism for agent interaction and state management.
*   **Deployment Manager (`agent_deploy.go`):** Logic responsible for deploying and managing agent lifecycle.
*   **Embedding Services (`embedding_search_service.go`, `asset_detector.go`):** Tools for searching information and identifying physical/digital assets.
*   **Policy Engine (`policy_engine_analyzer.go`):** Analyzers for assessing drift and adherence to predefined policies.
*   **Data and Hub Systems:** Management components like `hub_package.go` and `journal_ceremony_scanner.go`.

### Data and Persistence (`src/db/`, `src/utils/`)
This portion manages all data storage, reporting, and utility operations:
*   **SQLite Store (`sqlite_store.go`):** Mechanisms for persistent data storage.
*   **Report Generation (`report_test.go`, `report_test.go`):** Functions for generating performance and state reports.
*   **Utility Functions:** Wrappers for synchronization (`codespace_waiter.go`), notifications (`ntfy_notification.go`), file formatting (`format.go`), and establishing naming conventions (`namingconventions_package.go`).

### Networking and API (`src/network/`, `src/api/`)
Handles agent communication and external interface access:
*   **Network Agent Client (`networkagentclient.go`):** Manages communication channels to external agents and systems.
*   **API Handlers:** Endpoints and logic for external interaction (`handlers.go`).

## 📐 Structure Detail

| Directory/File | Primary Purpose |
| :--- | :--- |
| **src/core/** | Core logic, agent processing, policy analysis, and prediction algorithms. |
| **src/db/** | Data persistence interfaces, storage models, and report generation. |
| **src/utils/** | Utility functions, format helpers, concurrency control, and naming conventions. |
| **src/asset/** | Services for detecting and handling assets within the agent environment. |
| **src/api/** | Exposure layer handling incoming requests and managing API routing. |
| **tests/** | Extensive testing suite validating agent functionality, data integrity, and configuration deployment. |
| ***.yaml** | Configuration definitions for setup, deployment pipelines, and evaluation requirements. |