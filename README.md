# Phase-Architect

An orchestration framework designed for managing complex, sequential process logic, ensuring secure token validation, and facilitating robust CI/CD pipeline execution. Phase-Architect provides a structured, executable backbone for multi-stage workflows involving various architectural steps.

## Features

*   **Sequential Orchestration:** Manages workflows through a series of defined processes (`phase_5_5_logic`, `sync_calling_cards`, etc.), ensuring processes execute in the correct order.
*   **Secure Token Validation:** Implements strict security policies and validation mechanisms (`security_policy.json`, `token_tally.sh`) to ensure operational security across the sequence.
*   **CI/CD Integration:** Includes native execution paths for comprehensive Continuous Integration and Deployment workflows (`ci.sh`, `release_script`).
*   **System Setup & Tooling:** Provides bootstrapping and environmental setup scripts, handling dependencies, authentication, and basic system checks (`hermit_bootstrap`, `install_aws_iam_authenticator`).
*   **Artifact Generation:** Functions include generating build artifacts, checking integrity (`make_selftest.sh`, `test_harness.sh`), license inventory (`sbom_generator.sh`), and performance analysis (`benchmark_results.sh`).
*   **API & Data Handling:** Core definitions for process parameters (`api_definition.json`) and data lookup/aggregation (`bulk_lookup.sh`, `aggregation_script.sh`).

## Installation

### Prerequisites

*   A Unix-like operating system environment.
*   Bash environment and necessary runtime dependencies.

### Setup Steps

1.  **Bootstrap Environment:** Execute the initial bootstrap script to prepare the execution environment and dependencies.
    ```bash
    ./src/hermit_bootstrap.sh
    ```

2.  **Configure Policies:** Review and configure the operational security parameters and execution policies.
    ```bash
    # api_definition.json 
    # security_policy.json 
    ```

3.  **Install Credentials:** Authenticate required external systems (e.g., AWS roles).
    ```bash
    ./src/install_aws_iam_authenticator.sh
    ```

## Usage

The framework is executed primarily through specialized orchestration scripts provided in the `src/` directory. The general flow involves setting up security, validating definitions, executing the sequence, and finally performing build and delivery tasks.

### Workflow Overview

1.  **Initialization:** Start the sequencing with the master orchestrator.
    ```bash
    ./src/start_sequence.sh
    ```

2.  **Logic Execution:** Execute critical phase logic and sync synchronization steps.
    *Orchestrating phases of operation:*
    ```bash
    ./src/phase_5_5_logic.sh
    ./src/sync_calling_cards.sh
    ```

3.  **Security & Validation:** Perform prerequisite security checks and token validation before proceeding.
    *Validate dependencies:*
    ```bash
    ./src/validate_library.sh
    ./src/signing_guide.bash
    ```
    *Tally tokens and review policies:*
    ```bash
    ./src/token_tally.sh
    ```

4.  **Build & Quality Assurance:** Perform pre-release verification, testing, and dependency checking.
    ```bash
    ./src/make_selftest.sh
    ./src/test_harness.sh
    ./src/build_cef.sh 
    ```

5.  **Reporting & Output:** Generate required outputs, security policies, build artifacts, and data reports.
    *Generate SBOM and Benchmarks:*
    ```bash
    ./src/sbom_generator.sh
    ./src/benchmark_results.sh
    ```

6.  **Deployment:** Execute the final release and deployment script.
    ```bash
    ./src/release_script
    ```