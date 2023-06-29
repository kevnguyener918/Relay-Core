# Relay-Core

A robust framework for managing distributed agent communications, persistent data storage, and command execution flow.

Relay-Core provides the foundational architecture for distributed systems that require reliable communication between agents, persistent state management, and controlled command pipelines. It facilitates complex interactions by providing structured methods for database operations, API handling, network routing, and agent lifecycle management.

## Features

*   **Distributed Agent Communication:** Enables reliable communication across distributed nodes using sophisticated network routing and endpoint management.
*   **Persistent Data Storage:** Implements modular components for storing and retrieving system state, including structured data, persistent maps, and caching mechanisms.
*   **Command Execution Flow:** Provides a unified system for handling, processing, and executing commands from various sources (e.g., custom commands and agent functions).
*   **API & Interface Handling:** Dedicated modules for parsing incoming requests and handling external service communications (such as TGBot API interaction).
*   **Core Structure & Utilities:** Offers core data structures, library definitions, and helper utilities for time zone management, locking, and file operations.
*   **Pod Management:** Includes systems for managing the lifecycle and state of deployed agent pods.
*   **Test Coverage:** Comprehensive unit and integration testing ensures the stability and correctness of the framework components.

## Setup Instructions

This repository is built as a Go framework.

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/kevnguyener918/Relay-Core.git
    cd Relay-Core
    ```

2.  **Install Dependencies:**
    Depending on the project specifications (which typically follow the module path), ensure you have the necessary Go toolchain installed.
    ```bash
    go mod init relay-core
    ```

3.  **Run Tests (Optional but Recommended):**
    Verify that the framework's core functionalities operate as intended.
    ```bash
    go test ./...
    go test tests/auth_test.go
    # Run specific test suites based on framework components
    ```

4.  **Build the Application:**
    Compile the source code to create the executable application.
    ```bash
    go build .
    ```

## Framework Overview

Relay-Core is designed around tightly coupled components to manage the complexity of distributed operations.

### Components

**Database & Storage Layer**
This layer handles all persistent data management and in-memory state:
*   `src/db/container_store.go` and `src/db/persistent_map.go`: Mechanisms for persistent storage using container systems and map structures.
*   `src/db/cache.go`: Implements memory-based caching for performance optimization.
*   `src/db/dml_insert.go` and `src/db/dml_common.go`: Facilitate common database manipulation and insert routines.

**Communication & API Layer**
This governs how external requests are handled and routes agent data:
*   `src/api/parser_api.go` and `src/api/tgbotapi.go`: Modules dedicated to parsing input and interacting with external messaging APIs.
*   `src/network/endpoint.go` and `src/network/router_file.go`: Handle network traffic, routing requests between distributed agents.

**Core Logic & Commands**
This section contains the central business logic and external command execution:
*   `src/commands/commands.go` and detailed command files (`search_command.go`, `logout_command.go`): Define the formal interface for commands received by the system.
*   `src/core/a_struct.go` and `src/librarian.go`: Define the fundamental data structures and core logical interfaces.

**Utility Layer**
Reusable functions for system health and interaction:
*   `src/utils/lock.go`: Manages synchronization and locking for concurrent operations.
*   `src/utils/timezone_util.go`: Provides necessary utilities for working with distributed time.
*   `src/utils/file_io.go`: Handles input/output operations involving file persistence.

### Manifest & Configuration

*   `rules_manifest.toml`: Defines the configuration rules and behavioral parameters for the distributed agents.

## Getting Started

To integrate Relay-Core into an operational environment, deploy agents and configure routing via `rules_manifest.toml`. Review the comprehensive documentation and API calls provided within the source structure.