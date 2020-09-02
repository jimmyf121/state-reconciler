# state-reconciler

A command-line utility designed to streamline application management by managing dynamic application state, facilitating essential Git operations, orchestrating configuration delivery, and performing comprehensive health checks.

state-reconciler serves as a powerful orchestration layer, allowing users to enforce desired application states across environments, manage infrastructure configurations, and automate operational tasks through unified commands.

## Features

*   **State Management:** Core functionality for tracking and managing application state configurations using internal state stores.
*   **Git Operations:** Integrated commands to perform necessary Git operations, allowing for atomic state changes and version tracking.
*   **Configuration Delivery:** Orchestration of configuration updates via handlers, supporting delivery mechanisms like webhooks.
*   **Health Checks:** Utilities for monitoring system health and executing dedicated health assessments.
*   **Application Reconciliation:** Mechanisms to reconcile actual state with desired state, ensuring system coherence.
*   **API/Request Handling:** Provides tools for handling requests and interactions, managing data flow, and interacting with metadata.
*   **Logging and Auditing:** Processing and handling system logs and auditing outputs.

## Installation and Setup

This repository is a command-line utility, and installation typically involves compiling and utilizing the generated binary.

### Prerequisites

Ensure you have the necessary tools installed, particularly:

*   A working Go environment.
*   Git installed on the system where reconciliation will occur.

### Setup Instructions

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/jimmyf121/state-reconciler.git
    cd state-reconciler
    ```

2.  **Build the executable:**
    The setup assumes the presence of `makefile` to handle the build process.
    ```bash
    make build
    ```

3.  **Usage:**
    Refer to the built executable's documentation or embedded help for detailed commands. The utility is designed to be invoked directly from the terminal to initiate state synchronization, deliver configuration, or run health checks.

## Core Components Overview

The functionality of `state-reconciler` is divided into modules responsible for specific domain operations:

*   **State Store & Core:** Manages the definitive representation of the application state and performs application reconciliations (`state_store.go`, `app_reconciler.go`).
*   **Git Handler:** Interfaces with the operating system via Git commands to ensure version control integrity (`git.go`, `git_handler.go`).
*   **Configuration & API:** Handles the loading of configurations, API requests, request testing, and webhook-based delivery methods (`config_loader.go`, `webhook_handler.go`, `api.go`).
*   **Health & Auditing:** Provides methods for checking the operational status of services and processing relevant audit data (`hpa_health.go`, `log_processor.go`).
*   **Utility Functions:** Provides generalized helpers for configuration parsing, error handling, command-line utility interactions, and explaining application contexts (`utils/explain.go`, `utils/config_loader.go`, etc.).