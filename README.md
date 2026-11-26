# Relovio 

<img src="https://github.com/NebulaStack-prog/Relovio/raw/main/Relovio.png" width="200" height="230">

| Project Information | Details |
|---|---|
| Project ID | NS-020 |
| Direction | Infotech |
| Development Phase | Phase II |
| Version | Not tagged |
| Platform | Web / React / FastAPI |
| Status | Product |

> **Moving without chaos.** A full-stack web application designed to digitize and organize your moving process. Track boxes, manage tasks, generate QR codes for physical labels, and never lose your essentials again.

[![React](https://img.shields.io/badge/React-19-blue?style=flat-square&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-5.0-646CFF?style=flat-square&logo=vite)](https://vitejs.dev/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=flat-square&logo=fastapi)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

## 📖 Overview

* Moving is one of the most stressful events in life. Items get packed into dozens of identical boxes, and soon it becomes impossible to remember where the documents, chargers, or daily essentials are. 

* **NESTIMS** solves this problem by providing a clean, minimalist interface to digitize the moving process. Users can create moving plans, assign items to specific boxes, and generate unique QR codes to print and stick on physical boxes. The system tracks the status of every box from packing to final unpacking.

## ✨ Key Features

### 1. Authentication & Security
*   **User Registration & Login:** Secure entry point with validation.
*   **JWT Authorization:** State-of-the-art token-based authentication. All API requests are protected.
*   **Password Hashing:** Passwords are never stored in plain text (secured via `bcrypt`).
*   **Multi-tenancy:** Each user has their own private workspace. Users can only see and manage their own moving plans (Sets).

<p align="center"><img src="https://github.com/NebulaStack-prog/Relovio/raw/main/R1.jpg" width="300" height="600"></p>

<p align="center"><img src="https://github.com/NebulaStack-prog/Relovio/raw/main/R2.jpg" width="300" height="600"></p>


### 2. Task Management (Tasks)
*   **Stage-based Planning:** Tasks are divided into three logical stages: *Before Moving*, *Moving Day*, and *After Moving*.
*   **Deadlines & Progress:** Set due dates and track overall completion percentage.
*   **Visual Feedback:** Newly created tasks highlight briefly to confirm successful creation.

<p align="center"><img src="https://github.com/NebulaStack-prog/Relovio/raw/main/R7.jpg" width="300" height="600"></p>

<p align="center"><img src="https://github.com/NebulaStack-prog/Relovio/raw/main/R8.jpg" width="300" height="648"></p>

<p align="center"><img src="https://github.com/NebulaStack-prog/Relovio/raw/main/R4.jpg" width="300" height="325"></p>


### 3. Inventory & Boxes (Things)
*   **Box Creation:** Create boxes, assign them to specific rooms, and track their current status.
*   **Item Management:** Add items to boxes with specific tags: *Fragile*, *Essential (First Day)*, and *Owner* (e.g., "Mom's items").
*   **Smart Statuses:** The box status automatically updates to "Packed" when all items inside are marked as packed.
*   **Status Flow:** Manual status progression (Ready to Ship -> In Transit -> Delivered -> Unpacked).

<p align="center"><img src="https://github.com/NebulaStack-prog/Relovio/raw/main/R5.jpg" width="300" height="705"></p>

<p align="center"><img src="https://github.com/NebulaStack-prog/Relovio/raw/main/R6.jpg" width="300" height="542"></p>


### 4. QR Code Generation
*   **Unique Tokens:** Every box gets a unique `qr_token` upon creation.
*   **SVG Generation:** The backend generates crisp, scalable SVG QR codes on the fly.
*   **Print-Ready:** Users can open a modal to view, save, or print the QR code to stick on the physical box.

<p align="center"><img src="https://github.com/NebulaStack-prog/Relovio/raw/main/R13.jpg" width="300" height="404"></p>

### 5. Checklist & Guides
*   **Room-based Checklist:** Automatically syncs packed items from boxes and allows adding custom manual checklist entries.
*   **Moving Guides:** Built-in tips for packing fragile items and a list of essentials to keep on hand.
*   **Notes:** A personal space to write down important contacts or moving day reminders.

<p align="center"><img src="https://github.com/NebulaStack-prog/Relovio/raw/main/R9.jpg" width="300" height="600"></p>

<p align="center"><img src="https://github.com/NebulaStack-prog/Relovio/raw/main/R10.jpg" width="300" height="616"></p>

<p align="center"><img src="https://github.com/NebulaStack-prog/Relovio/raw/main/R11.jpg" width="300" height="616"></p>

<p align="center"><img src="https://github.com/NebulaStack-prog/Relovio/raw/main/R12.jpg" width="300" height="616"></p>


## 🛠 Tech Stack & Architecture

### Frontend
*   **React 19 & TypeScript:** For a fast, type-safe, and component-driven UI.
*   **Vite:** Ultra-fast build tool and dev server.
*   **Pure CSS:** Custom, responsive, mobile-first design without heavy UI libraries.
*   **Lucide React:** Lightweight icon set.

### Backend
*   **Python 3.12 & FastAPI:** High-performance API with automatic Swagger documentation (`/docs`).
*   **Pydantic:** Strict data validation and serialization.
*   **Segno:** Local QR code generation (no external APIs needed).
*   **JSON File Storage:** Lightweight data storage (`moving_data.json`) perfect for MVP, with an architecture ready to migrate to PostgreSQL.

### Infrastructure & CI/CD
*   **GitLab CI:** Automated testing pipeline (Pytest for backend, Vitest for frontend) runs on every push.
*   **Nginx:** Reverse proxy and static file server for the frontend.
*   **Systemd:** Process manager ensuring the backend runs 24/7 and restarts on failure.

## 🌐 Live Demo

You can explore the live version of **Relovio** deployed on a Virtual Machine:

**[Try this link](http://95.213.154.52/)**

**How to test the app:**

1. Open the link above.
2. Click the **"Регистрация" (Register)** tab.
3. Create a new account (username and password) to get your own private workspace.
4. Start creating your first moving plan, add boxes, and generate QR codes.

*(Note: The project is hosted on a test VM. If the link is temporarily unavailable, please refer to the "Getting Started" section below to run it locally).*

**[Getting started link](https://github.com/NebulaStack-prog/Relovio-GS)**

<p align="center"><img src="https://github.com/NebulaStack-prog/Relovio/raw/main/R3.jpg" width="300" height="600"></p>

© NESTIMS & SoCrazYy
