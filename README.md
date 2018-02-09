# AgentOrchestrator

**Manages complex agent tasks, validating system policy, and coordinating asynchronous disk operations.**

AgentOrchestrator is a robust system designed to manage and coordinate highly complex workflows involving multiple agents, strict system policy validation, and efficient asynchronous I/O operations. It provides the core logic and networking infrastructure required to execute demanding, stateful tasks within a controlled environment.

## Features

*   **Agent Task Management:** Coordinates and manages complex, multi-step agent tasks through an organized workflow.
*   **System Policy Validation:** Implements mechanisms to validate required system policies and resource constraints for executing tasks.
*   **Asynchronous Disk Operations:** Coordinates concurrent and asynchronous disk operations essential for high-performance task execution.
*   **Workspace & Process Management:** Monitors the current operational workspace and manages system processes within a defined sandbox policy.
*   **Advanced Type Handling:** Integrates sophisticated type querying and hierarchy resolution to ensure data consistency during agent operation.
*   **Security & Authorization:** Handles secure token management and authorization checks (`oauth_token_manager`, `copilot_auth_handler`).
*   **High-Performance I/O:** Utilizes low-level I/O mechanisms (like `io_uring` node fetchers) for efficient data handling.

## Setup

### Prerequisites

*   Rust Toolchain (Recommended)
*   Docker (Used for containerization)

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/jsloprey198/AgentOrchestrator.git
    cd AgentOrchestrator
    ```

2.  Configure environment (Dependencies detailed in `Cargo.toml`):
    ```bash
    cargo build
    ```

3.  Run system dependencies (configuration typically handled by `rules_manifest.toml`):
    A specific workflow setup may require defining policies or workspace rules based on configuration files defined in the directory.

## Core Architecture

The system is structured around several integrated core modules responsible for distinct high-level functions:

*   **`src/core/workspace_task_manager.rs`:** Oversees the state and progression of agent tasks within the operational workspace.
*   **`src/core/system_process.rs`:** Manages and controls execution of underlying system processes.
*   **`src/core/sandbox_policy_builder.rs`:** Constructs and enforces the predefined system policies for agent execution.
*   **`src/core/main_logic.rs`:** Contains the central coordination and control logic for overall workflow execution.
*   **`src/core/hir_types.rs`:** Defines the hierarchical types and query structures used across the agent system.
*   **Networking & I/O Layer:** Components including `src/network/io_uring_node_fetcher.rs` and `src/db/disk_io.rs` facilitate high-speed asynchronous data coordination.

## Development

For testing this core system, utilize the extensive test suite:
*   `/tests/server_tests.rs`
*   `/src/agent_task_tests.rs`
*   `/src/core/tile_extent_validation.rs` - For spatial or bounding-box logic validation.
*   `/tests/test_type_hierarchy_basic.rs`