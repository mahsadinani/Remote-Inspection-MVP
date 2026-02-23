# Remote-Inspection-MVP
# 🛠️ Remote Inspection MVP

A web-based platform for conducting remote technical inspections and cost estimations via secure video calls. This system empowers property managers and experts (Admins) to inspect properties remotely, collaborate with tenants in real-time, perform precise measurements, and generate instant quotes.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Status](https://img.shields.io/badge/status-active-success.svg)
![Python](https://img.shields.io/badge/python-3.9+-blue.svg)
![React](https://img.shields.io/badge/react-18+-61DAFB.svg)

---

## 🌟 Key Features

### 1. Secure Video Conferencing
*   **Integrated Jitsi Meet:** Stable and high-quality video calls directly in the browser.
*   **Unique Session Links:** One-time use, secure links generated for each session ensuring privacy.
*   **No App Required:** Tenants join instantly via a web link without installing any software.

### 2. Role-Based Access Control
*   **Admin View:** Full-featured dashboard with measurement tools, pricing catalog, note-taking, and session controls.
*   **Tenant View:** Simplified, mobile-friendly interface focused on video and photo uploads to minimize friction.

### 3. Interactive Inspection Tools
Admins can annotate the live video feed in real-time:
*   **Drawing Tools:** Pen, Arrow, and Text for highlighting issues.
*   **Calibration & Measurement:** Define a reference scale (e.g., door height) to measure objects in the video frame with millimeter precision.

### 4. Pricing & Quoting System
*   **Code Catalog:** Searchable database of service and material codes.
*   **Instant Estimation:** Select items, input quantities/dimensions, and automatically calculate total costs.
*   **Quote Management:** Add or remove line items dynamically during the inspection.

### 5. Documentation & Evidence
*   **Live Notes:** Shared notes visible to both parties.
*   **Issue Tracking:** Real-time logging of technical issues.
*   **Evidence Capture:** One-click screenshot capture including all overlays (measurements, drawings).
*   **High-Res Photo Upload:** Tenants can upload high-quality photos from their device for detailed inspection.

### 6. Request Queue Management
*   **Intake Widget:** Embeddable widget for tenants to submit inspection requests.
*   **Admin Dashboard:** View, Accept, Schedule, or Reject incoming requests efficiently.

---

## 🚀 User Flow

1.  **Request Submission:**
    The tenant submits a request via the widget with their phone number and a brief description of the issue.

2.  **Admin Review:**
    The admin reviews the queue, accepts the request, and the system generates two unique secure links.

3.  **Session Start:**
    *   **Tenant** joins via their link (enters waiting room until admin joins).
    *   **Admin** launches the session dashboard.

4.  **Inspection & Estimation:**
    *   Admin guides the tenant, annotates the video, and takes measurements.
    *   Admin searches the price catalog and builds the quote in real-time.
    *   Evidence is captured and saved.

5.  **Completion:**
    The session ends, and all data (notes, measurements, quotes, images) is persistently stored in the database.

---

## 🛠 Tech Stack

*   **Backend:** Python (FastAPI), SQLAlchemy, PostgreSQL
*   **Frontend:** React, Vite, TypeScript
*   **Real-time Communication:** WebSockets (for syncing annotations and state)
*   **Video Engine:** Jitsi Meet (Iframe integration)
*   **Graphics/Canvas:** Konva.js
*   **Infrastructure:** Docker, Nginx

---

## 📦 Getting Started

### Prerequisites
*   Docker & Docker Compose

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/yourusername/remote-inspection-mvp.git
    cd remote-inspection-mvp
    ```

2.  **Configure Environment:**
    Copy the example environment file and adjust settings if necessary.
    ```bash
    cp .env.example .env
    ```

3.  **Run with Docker:**
    Build and start the services.
    ```bash
    docker compose up --build
    ```

4.  **Access the Application:**
    *   **Admin Dashboard:** `http://localhost:8080/admin`
    *   **Tenant Request Demo:** `http://localhost:8080/widget-demo`
    *   **API Documentation:** `http://localhost:8081/docs`

---

## 📂 Project Structure

```
remote-inspection-mvp/
├── backend/            # FastAPI application
│   ├── app/            # Application logic (models, schemas, api)
│   └── scripts/        # Utility scripts (data import, etc.)
├── frontend/           # React application
│   ├── src/
│   │   ├── routes/     # Page components (AdminSession, TenantSession)
│   │   └── lib/        # API clients and utilities
├── docker-compose.yml  # Container orchestration
└── ...
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## contact me if you wanted the source code : mahsadinani80@gmail.com
