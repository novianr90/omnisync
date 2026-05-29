# Omnisync - Agent Workspace & Monorepo Architecture Guide

Welcome, Agent. This document registers the global architecture, integration points, data guarantees, and local development constraints for the entire **Omnisync Warehouse Management System** suite. Use this as your primary system context when operating on the root repository or its submodules.

---

## 🗺️ Monorepo Architecture & Integration

Omnisync operates as a monorepo container linking backend service stacks (`omnisync_wms`) and front-end cross-platform UI clients (`omnisync_wms_mobile`).

```mermaid
graph TD
    subgraph Clients
        Web[HTMX Web Dashboard]
        Mobile[Compose Multiplatform App]
    end

    subgraph omnisync_wms [Go Backend Services]
        Dashboard[WMS Core Dashboard - Port 9901]
        Auth[Auth Service - Port 8000]
    end

    subgraph Data Layer
        WMSDB[(wms.db - SQLite)]
        AuthDB[(auth.db - SQLite)]
    end

    %% Routing
    Web -->|HTTP /wms| Dashboard
    Mobile -->|JSON REST /api/v1| Dashboard
    Dashboard -->|POST /auth/login / claims| Auth
    
    %% Storage
    Dashboard -->|Read/Write| WMSDB
    Auth -->|Read/Write| AuthDB
```

---

## 🛠️ Submodule Structure

### 1. `omnisync_wms` (Go Backend & Web Core)
* **Auth Service (`/auth_services/`)**: Enforces bcrypt security, issues cryptographically signed JWT tokens, and manages the operational users/roles.
* **WMS Dashboard (`/wms_dashboard/`)**: Serves Server-Side Rendered (SSR) HTML pages using HTMX and Tailwind CSS v4, provides a secure REST API for the mobile app, and enforces master data constraints.
* **Migrations**: Both services utilize custom, raw-SQL transaction-bound migrations found under their respective `/migrations/` directories to prevent database locks. **GORM AutoMigrate is deprecated for core schemas.**

### 2. `omnisync_wms_mobile` (Compose Multiplatform UI)
* **Shared Module (`/shared/`)**: Contains shared UI screens (`LoginScreen`, `DashboardScreen`, `ScanScreen`), styling tokens, and the Ktor-based networking client (`ApiClient.kt`).
* **Platform Runners**: Target directories compilation settings for Android (`androidApp/`), iOS (`iosApp/`), and Desktop (`desktopApp/`).

---

## 🌐 Network Interoperability & Port Mapping

When communicating between the mobile app client and the backend services, observe the following network parameters:

| Source Client | Target Service | Connection URL | Rationale |
| :--- | :--- | :--- | :--- |
| **HTMX Web Browser** | WMS Dashboard | `http://localhost:9901` | Direct host machine loopback. |
| **Android Emulator** | WMS Dashboard | `http://10.0.2.2:9901/api/v1/` | Android virtual sandbox routes to host via IP `10.0.2.2`. |
| **Desktop App** | WMS Dashboard | `http://localhost:9901/api/v1/` | Local host connection. |
| **WMS Dashboard** | Auth Service | `http://localhost:8000` | Microservice-to-microservice communication. |

---

## 🛡️ Database Guardrails & Relational Constraints

To maintain referential integrity across transactional movements, both submodules enforce rigorous validations:

1. **Anti-Orphan Blocks**:
   * Products cannot be soft-deleted if physical stock (`qty_on_hand > 0`) is still inside storage lots, or if historic movement documents reference the product.
   * Warehouses cannot be deleted if locators (shelves) are active inside them.
   * Locators cannot be deleted if physical stock is currently assigned to them.
   * Units of Measure (UoMs) cannot be deleted if they are used as a base unit or active conversion factor.
2. **QC Hold Quarantine**:
   * Stock marked under QC Hold (`qty_on_hold > 0` in `Storage`) is strictly subtracted from all available physical balances. 
   * Quarantined stock cannot be utilized in outbound movements, transfers, or product kitting assemblies.

---

## 💡 AI Agent Operational Guidelines

When executing development tasks in this workspace, you MUST abide by the following:

### 1. Git Workflow
* **No Blanket Git Adds**: Always stage specific directories or files. Do not use `git add .` or `git add -A`.
* **Branch Isolation**: Develop on branch names linked strictly to the issue ID or task. 
* **Submit Pull Requests**: Commit and push branches, opening a PR for user review. Never auto-merge PRs.

### 2. Environment & CLI Execution
* **Sandbox Bypasses**: Standard sandbox mode blocks outbound connections. Use `BypassSandbox: true` exclusively for network-bound tasks (`git`, `go get`, Gradle syncs, or `npm` installs).
* **SQLite Lockouts**: Ensure backend instances are shut down cleanly if running migration scripts or raw DB updates manually to avoid lock conflicts on `wms.db` and `auth.db`.
* **Windows Support**: Use Shell commands compatible with Windows (PowerShell or standard cmd). Prefer `./gradlew.bat` or `powershell -Command` syntaxes when building.
