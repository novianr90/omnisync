# Omnisync

> A comprehensive, high-performance **Warehouse Management System (WMS)** suite. Omnisync provides a robust, lightweight, self-hosted web backend/dashboard alongside a native multi-platform mobile application to deliver real-time inventory control, immutable physical ledgers, and seamless stock operations.

---

## 🗺️ Suite Architecture

Omnisync is structured as a unified monorepo container linking two highly-specialized projects via Git Submodules:

```
omnisync/ (Root)
├── omnisync_wms/              # Backend Services & Web Dashboard (Go + HTMX)
│   ├── auth_services/         # JWT Authentication Service  (Port 8000)
│   └── wms_dashboard/         # WMS Core & Web UI Dashboard (Port 9901)
└── omnisync_wms_mobile/       # Native Multiplatform Mobile Client (Kotlin/Compose)
    ├── androidApp/            # Android App target
    ├── iosApp/                # iOS App target (Xcode)
    ├── desktopApp/            # Desktop App target
    └── shared/                # Core UI & networking (Ktor) shared logic
```

### System Communication Flow

```mermaid
graph TD
    %% Clients
    Mobile[Compose Multiplatform Client] -->|HTTP REST /api/v1| Dashboard[WMS Dashboard Service]
    WebClient[Browser / HTMX Client] -->|HTTP /wms| Dashboard
    
    %% Services
    Dashboard -->|Authenticate Claims| AuthService[Auth Service - Port 8000]
    
    %% Data Stores
    Dashboard -->|Read/Write Operations| WMSDB[(wms.db - SQLite)]
    AuthService -->|Read/Write Operations| AuthDB[(auth.db - SQLite)]

    classDef services fill:#0f172a,stroke:#3b82f6,stroke-width:2px,color:#fff;
    classDef databases fill:#1e293b,stroke:#10b981,stroke-width:2px,color:#fff;
    classDef clients fill:#1e1b4b,stroke:#6366f1,stroke-width:2px,color:#fff;
    
    class Dashboard,AuthService services;
    class WMSDB,AuthDB databases;
    class Mobile,WebClient clients;
```

---

## 📦 Project Summaries

### 1. [Omnisync WMS Backend & Web UI](file:///D:/Code/projects/omnisync/omnisync_wms/README.md)
A lightning-fast backend and web interface built using Go, Fiber, SQLite, HTMX, and Tailwind CSS.
* **Key Features**: Dynamic UoM conversions, QC Hold / Stock Quarantine, immutable inventory ledger mapped to Chart of Accounts (COGS), numbering sequence locks, and full role-based access control (RBAC).
* **Tech Stack**: Go 1.21+, Fiber v2, GORM + SQLite, HTMX, Tailwind CSS v4.

### 2. [Omnisync WMS Mobile](file:///D:/Code/projects/omnisync/omnisync_wms_mobile/README.md)
A native cross-platform mobile client designed for harsh warehouse conditions with heavy legibility, large touch targets, and fast barcode/RFID scanning interfaces.
* **Key Features**: Shared Kotlin Multiplatform logic, offline-first visual design, and real-time backend synchronization.
* **Tech Stack**: Kotlin Multiplatform, Compose Multiplatform, Ktor Client, Kotlinx Serialization.

---

## 🚀 Setup & Installation

### 1. Clone the Monorepo with Submodules
Since this repository relies on Git submodules, clone recursively or initialize submodules manually after cloning:

```bash
# Clone recursively
git clone --recursive https://github.com/novianr90/omnisync.git
cd omnisync

# If already cloned without submodules:
git submodule update --init --recursive
```

### 2. Service-Specific Initialization

To run the full suite locally, configure and start the microservices followed by the mobile client:

#### Step A: Run the Backend & Dashboard Services
1. Configure environment variables for both services:
   ```bash
   cp omnisync_wms/auth_services/.env.example omnisync_wms/auth_services/.env
   cp omnisync_wms/wms_dashboard/.env.example omnisync_wms/wms_dashboard/.env
   ```
   > **Note:** Ensure both `.env` files utilize the same `JWT_SECRET_KEY`.

2. Start the **Authentication Service** (Port 8000):
   ```bash
   cd omnisync_wms/auth_services
   go run cmd/main.go
   ```

3. Start the **WMS Dashboard & API Service** (Port 9901):
   ```bash
   cd ../wms_dashboard
   go run cmd/main.go
   ```

#### Step B: Launch the Mobile Client
Ensure your backend service is running, then launch the platform-specific mobile application:

* **Android**: Use Android Studio or Gradle CLI:
  ```bash
  cd omnisync_wms_mobile
  ./gradlew :androidApp:installDebug
  ```
* **Desktop**: Run the JVM desktop wrapper:
  ```bash
  ./gradlew :desktopApp:run
  ```
* **iOS**: Open `omnisync_wms_mobile/iosApp/iosApp.xcworkspace` in Xcode to run on a simulator or device.

---

## 🔒 License & Commercial Restrictions

This project is released under the **Omnisync Proprietary License**. 

> [!IMPORTANT]
> **Commercial sale, distribution, leasing, or SaaS packaging of this codebase (or any portion of its submodules) is strictly prohibited without the express written permission of the Copyright Owner (Novian Iskandar).**

Refer to the root [LICENSE](file:///D:/Code/projects/omnisync/LICENSE) file for complete licensing terms and compliance requirements.
