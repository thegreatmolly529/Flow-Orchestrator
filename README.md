# Flow-Orchestrator

A unified system designed for managing complex agent workflows, real-time metrics tracking, transactional data processing, and comprehensive session context management. Flow-Orchestrator acts as the central hub for managing process states, tracking interactions, and aggregating business intelligence.

## Features

*   **Agent Workflow Management:** Orchestrates the execution of multi-step agent workflows and status monitoring.
*   **Transaction Handling:** Provides core services for importing, tracking, and categorizing transactional data.
*   **Session Context Management:** Facilitates comprehensive tracking of user/agent sessions through transcript and context services.
*   **Real-Time Metrics:** Aggregates and presents real-time system metrics and performance data.
*   **Settings and Authentication:** Integrated services for configuration management and secure authorization configuration.
*   **Interface Modules:** Provides tailored views for application artifacts, sprint progress, and agent status visualization.
*   **Data Processing Tools:** Includes mechanisms for bulk file operations and data extraction, managing request queues and endpoint interrogation.

## System Components

Flow-Orchestrator is built on core modules designed for distinct functions:

### 1. Core Orchestration (`src/core`)
This area handles the high-level logic, setup, and state management of the system.
*   **Agent Management:** Tracks the status and functionality of various agents (`agent_status.ts`).
*   **Session Management:** Provides dedicated services for managing and transcribing comprehensive session context (`session_transcript_service.ts`).
*   **Transaction Management:** Implements the logic for categorizing and importing transactional data (`transaction_import.ts`, `transaction_categorization.ts`).
*   **Configuration Services:** Handles organizational settings and authentication configuration (`org_settings_service.ts`, `auth_config_service.ts`).
*   **Metadata Generation:** Core logic for generating and managing essential system metadata (`metadata_generator.ts`).

### 2. Metrics and Reporting
Components focused on tracking performance and providing data output.
*   **System Metrics:** Aggregation and display of crucial operational metrics (`system_metrics.ts`).
*   **Reporting:** Management of structured reporting and data views (including artifact and sprint views).
*   **Live Timeline:** Detailed feature showing the flow timeline and historical events (`live_timeline.tsx`).

### 3. Data and Interfaces
Services responsible for external communication, queuing, and UI presentation.
*   **Request Processing:** Manages request queues and endpoint interrogation to facilitate external communication (`request_queue.ts`, `endpoint_interrogator.ts`).
*   **Interface Modules:** Components for visualization (e.g., `artifacts_view.tsx`, `sprints_view.tsx`) that allow users to interact with managed data.

## Setup

### Prerequisites
Ensure you have Node.js and npm/yarn installed on your system.

### Installation
Clone the repository:
```bash
git clone https://github.com/thegreatmolly529/Flow-Orchestrator.git
cd Flow-Orchestrator
```

### Running the Application
To run the orchestration system, install dependencies and execute the main entry point (see `src/index.tsx`):
```bash
npm install
# Execute via relevant task runner or appropriate build command
```

## Development
Flow-Orchestrator adheres to principles of robust testing, integrating numerous unit and exploration tests throughout the codebase (e.g., `tests/exploration_engine.test.ts`, `tests/interceptor_pipeline_test.ts`). Feature development should follow defined patterns, utilizing utilities like timestamp formatting and shell reduction for operational efficiency.