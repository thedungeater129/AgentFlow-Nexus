# AgentFlow-Nexus

A robust system designed for orchestrating intelligent agents, managing complex network state, defining programmatic workflows, and enforcing structured data schemas across the execution environment. AgentFlow-Nexus serves as the central hub for defining, monitoring, and executing sophisticated tasks involving agent coordination and internal system state.

## Features

*   **Intelligent Agent Orchestration:** Manages the lifecycle and interaction of multiple intelligent agents via dedicated core services (e.g., Codex Agent, Chat Store).
*   **Workflow and Schema Management:** Implements a structured system for defining workflows, managing system signaling, and defining rigid data schemas (`schema_registry`, `signal_schema`).
*   **Network and Resource State Management:** Provides APIs for managing network connectivity and tracking various resource profiles (`network_api`, `resource_profile_service`).
*   **Data Structuring and Processing:** Includes tools for parsing content, defining drop constraints (ASTs), code rendering, bulk file operations, and property validation.
*   **User Interface:** Offers a dedicated frontend suite allowing users to visualize live timelines, manage channels, view agent dashboards, and process real-time system information.
*   **Comprehensive Testing:** Systematically tested with dedicated test files ensuring the reliability and accuracy of stateful propagation, data normalization, and feature implementations.

## Setup

### Prerequisites

*   Docker

### Installation

Clone the repository and follow the standard setup process outlined in the accompanying Dockerfile and setup file:

```bash
git clone https://github.com/thedungeater129/AgentFlow-Nexus.git
cd AgentFlow-Nexus
# Build and run using the provided Dockerfile to establish the required environment
docker build .
docker run <AgentFlow-Nexus_image_name>
```

Refer to `pyproject.toml` for detailed dependency requirements, ensuring all build dependencies are installed correctly.

## Architecture Overview

The system is structured around a core concept where centralized agents interact with external systems, facilitated by rigorous state management.

*   **Core:** Houses the critical logic for agent functionality, screen processing, key management, and the message store.
*   **Schema & Signals:** Defines the rules, contracts, and dependencies necessary for agent workflows and data integrity.
*   **UI Components:** Provides interactive interfaces for monitoring the flow of execution, visualizing timelines, and managing channel configurations.
*   **Utilities:** Contains operational tools for file handling, data transformation, resource calculation, and code manipulation.