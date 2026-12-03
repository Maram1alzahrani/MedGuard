<div align="center">

# MedGuard AI

### AI-Powered Mammography Screening & Clinical Decision Support Platform

**Saudi Digital Academy (SDA) × WeCloudData — AI Engineering Bootcamp Graduation Project**

![Bootcamp](https://img.shields.io/badge/SDA-AI%20Engineering%20Bootcamp-1a7f5a?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-Academic-blue?style=for-the-badge)

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=flat-square&logo=fastapi)
![PyTorch](https://img.shields.io/badge/PyTorch-AI-EE4C2C?style=flat-square&logo=pytorch)
![Supabase](https://img.shields.io/badge/Supabase-Database-3ECF8E?style=flat-square&logo=supabase)
![Docker](https://img.shields.io/badge/Docker-Inference-2496ED?style=flat-square&logo=docker)

</div>

> ⚠️ **Research and education only.** MedGuard AI is not a certified medical device. Its AI output supports a physician's judgment and never replaces it.

---

## Overview

MedGuard AI helps clinicians screen digital mammograms for breast cancer. A doctor uploads a scan, and a deep learning model returns:

- **A prediction** — Benign or Malignant, with a confidence score
- **A heatmap** (Grad-CAM++) — which image regions drove the prediction
- **A segmentation mask** — the pixel-level outline of the suspected lesion

The doctor then sends the case to a radiologist, who reviews it and writes a structured clinical report that can be exported as a PDF. The workflow uses role-based controls and records selected events in an audit log. The physician makes the final decision.

### Key Highlights

| Area | What it means |
|---|---|
| **Multitask deep learning** | One model bundle: EfficientNetV2-S classifier + U-Net segmenter |
| **Explainable AI** | Grad-CAM++ heatmap and lesion mask for every analyzed scan |
| **Three services** | React frontend · FastAPI backend · Dockerized inference service |
| **Role-based access** | Role-aware UI and server-side checks on protected FastAPI routes |
| **Clinical reporting** | 7-section report with BI-RADS, breast density, and physician sign-off |
| **Real-time workflow** | Live notifications between doctors and radiologists |
| **Patient aliases** | The case form asks for a patient alias |
| **Status labels** | Status indicators include text labels |

---

## Table of Contents

1. [Quick Start](#1-quick-start)
2. [Problem Statement](#2-problem-statement)
3. [System Architecture](#3-system-architecture)
4. [User Roles & Workflow](#4-user-roles--workflow)
5. [Features](#5-features)
6. [AI Model](#6-ai-model)
7. [Dataset](#7-dataset)
8. [Installation & Setup](#8-installation--setup)
9. [Environment Variables](#9-environment-variables)
10. [Running the System](#10-running-the-system)
11. [API Reference](#11-api-reference)
12. [Project Structure](#12-project-structure)
13. [Technology Stack](#13-technology-stack)
14. [Security & Privacy](#14-security--privacy)
15. [Limitations & Future Work](#15-limitations--future-work)
16. [Troubleshooting](#16-troubleshooting)
17. [License & Legal](#17-license--legal)
18. [Acknowledgements](#18-acknowledgements)
19. [References](#19-references)
20. [Citation](#20-citation)

---

## 1. Quick Start

For a first run on Windows, once Supabase and the `.env` files are set up ([§8](#8-installation--setup), [§9](#9-environment-variables)):

```bash
# 1. Clone the repository
git clone https://github.com/Maram1alzahrani/MedGuard-AI.git
cd MedGuard-AI

# 2. Download the model weights (not stored in Git)
mkdir -p inference/weights
curl -L "https://huggingface.co/Raseel5/MedGuard-AI-Weights/resolve/main/MedGuard_multitask_bundle_v1.pth?download=true" \
     -o inference/weights/MedGuard_multitask_bundle_v1.pth

# 3. Start all three services (Windows PowerShell)
.\start-all.ps1

# 4. Open the app
#    http://localhost:5173
```

On macOS or Linux, start the services manually as described in [§10](#10-running-the-system).

---

## 2. Problem Statement

Breast cancer is one of the leading causes of cancer death worldwide, and early detection through mammography greatly improves outcomes. Reading mammograms by hand, however, is slow, varies between readers, and depends on how many radiologists are available.

Many existing AI tools make this harder to trust: they act as black boxes, give only a yes/no answer without showing *where* the lesion is, and sit outside the clinical workflow.

MedGuard AI addresses these gaps by:

- **Triaging scans automatically** with a multitask deep learning model
- **Showing its reasoning** through lesion segmentation and a Grad-CAM++ heatmap
- **Fitting into the clinical workflow**, from upload to radiologist sign-off
- **Keeping humans in charge** — the AI informs, the physician decides
- **Recording selected workflow events** in an audit log

---

## 3. System Architecture

MedGuard AI is split into three services that talk to each other over HTTP:

| Service | Technology | Port | Responsibility |
|---|---|---|---|
| **Frontend** | React + Vite | `5173` | Clinical user interface for all roles |
| **Application Backend** | FastAPI + Supabase | `8000` | Business logic, authentication, orchestration |
| **Inference Service** | FastAPI + PyTorch (Docker) | `8001` | Runs the AI model; stateless, no database access |

**Supabase** (hosted PostgreSQL) provides the database, user authentication (JWT), storage for mammograms and AI outputs, and real-time notifications. Browser access to Supabase depends on the deployed grants and Row-Level Security (RLS) policies.

### Request Flow

```
Browser
  │
  ▼
Frontend — React SPA (port 5173)
  │  • Supabase JS SDK → direct database reads/writes under deployed policies
  │  • Axios           → calls to the Application Backend
  ▼
Application Backend — FastAPI (port 8000)
  │  • supabase-py (service role) → orchestration across tables
  │  • httpx                      → calls to the Inference Service
  ▼
Inference Service — FastAPI + PyTorch (port 8001)
  │
  ▼
MedGuard_multitask_bundle_v1.pth
  (classifier + segmenter weights, thresholds, metadata)
```

### Layer Diagram

```
┌──────────────────────────────────────────────────────┐
│                    FRONTEND (React)                   │
│  ┌────────┐  ┌────────┐  ┌────────┐  ┌───────────┐  │
│  │  Auth  │  │ Cases  │  │Reports │  │ Assignment│  │
│  │Context │  │ Hooks  │  │ Service│  │  Service  │  │
│  └───┬────┘  └───┬────┘  └───┬────┘  └─────┬─────┘  │
│      └───────────┴───────────┴──────────────┘        │
│                  Supabase JS SDK                      │
│         getScopedQuery() → schema('dev')              │
└────────────────────────┬──────────────────────────────┘
                         │ HTTPS
                         ▼
┌────────────────────────────────────────────────────┐
│              SUPABASE (PostgreSQL)                 │
│  Schema: dev (development) / public (production)  │
│  Auth · Storage · Realtime · Row-Level Security   │
└────────────────────────────────────────────────────┘
                         ▲
                         │ supabase-py (service role)
┌────────────────────────┴──────────────────────────┐
│           APPLICATION BACKEND (FastAPI)            │
│  /api/auth · /api/cases · /api/scans · /api/ai   │
│  JWT validation · require_role() dependency       │
└────────────────────────┬──────────────────────────┘
                         │ httpx POST /predict
┌────────────────────────▼──────────────────────────┐
│     INFERENCE SERVICE (FastAPI · Docker)           │
│  GET /health · POST /predict                      │
│  Stateless — no DB, no Storage access             │
└────────────────────────┬──────────────────────────┘
                         │ torch.load()
┌────────────────────────▼──────────────────────────┐
│      MedGuard_multitask_bundle_v1.pth             │
│  EfficientNetV2-S classifier                      │
│  U-Net + EfficientNet-B3 segmenter                │
│  Grad-CAM++ · thresholds · metadata               │
└───────────────────────────────────────────────────┘
```

### Database Tables

| Table | Stores |
|---|---|
| `users` | User profiles: role, specialty, active status |
| `roles` | The three roles: `admin`, `doctor`, `radiologist` |
| `cases` | Screening cases, patient aliases, and workflow status |
| `scans` | Uploaded mammograms with view type and laterality |
| `ai_results` | Model output: prediction, confidence, heatmap URL, mask URL |
| `case_assignments` | Doctor → radiologist assignments, their status, and replies |
| `reports` | Clinical reports: findings, density, BI-RADS, finalization |
| `audit_logs` | Entries for selected workflow events |

---

## 4. User Roles & Workflow

### Roles

| Role | Can do |
|---|---|
| **Admin** | Create and deactivate user accounts, see all cases, view the audit trail |
| **Doctor** | Create cases, upload scans, run AI analysis, send cases to a radiologist |
| **Radiologist** | Review assigned cases, write and finalize reports, export PDFs |

### End-to-End Workflow

```
 1. ADMIN creates doctor and radiologist accounts

 2. DOCTOR creates a case (case code, patient alias, priority)

 3. DOCTOR uploads mammograms (RCC, RMLO, LCC, LMLO views)
    └─ Each scan is converted to PNG and saved to Supabase Storage

 4. DOCTOR runs AI analysis on a scan
    └─ Backend sends the image to the Inference Service
    └─ The model returns a prediction, confidence, heatmap, and lesion mask
    └─ Results are saved; case status → ai_complete

 5. DOCTOR reviews the AI results (for information only)

 6. DOCTOR sends the case to a RADIOLOGIST
    └─ Case status → assigned

 7. RADIOLOGIST gets a real-time notification and opens the worklist
    ├─ Accept            → case status → in_review
    ├─ Reject (+ reason) → case status → rejected; doctor can re-assign
    └─ Request more info → doctor is notified and can reply

 8. RADIOLOGIST writes the report
    └─ Findings · density · impression · BI-RADS · recommendation
    └─ Finalizes the report; case status → reported

 9. DOCTOR or RADIOLOGIST exports the report as a PDF

10. ADMIN can review the audit trail at any time
```

### Case Status Lifecycle

```
pending → processing → ai_complete → assigned → in_review → reviewed → reported → archived
                                         │
                                         └──→ rejected  (doctor can re-assign)
```

Running AI analysis moves a case forward to `ai_complete` but never moves a case backwards if it has already progressed further.

---

## 5. Features

### Authentication & Access Control

| Feature | Details |
|---|---|
| Login | Email and password through Supabase Auth; a JWT is returned to the frontend |
| Roles | `admin`, `doctor`, `radiologist` |
| Protected routes | Frontend `ProtectedRoute` and backend `require_role` dependency |
| User creation | Admin only; creates the auth user and the database profile in one RPC |
| Deactivation | Admin only; soft deactivation (`is_active = false`) |
| Session persistence | Session kept in the browser and restored on page load |

### Case Management

| Feature | Details |
|---|---|
| Create case | Doctors and admins; `case_code` is generated automatically |
| Patient alias | Used instead of the patient's real name |
| Priority | 0 Routine · 1 Low · 2 High · 3 Urgent |
| Visibility | Admins see all cases; doctors and radiologists see only their assigned cases |

### Scan Upload

| Feature | Details |
|---|---|
| Accepted formats | PNG, JPEG, AVIF, WebP, DICOM (by MIME type), generic binary |
| Size limit | 20 MB per file |
| Storage | Converted to PNG at `mammograms/{schema}/{case_id}/{uuid}.png` |
| Metadata | View type (RCC, RMLO, LCC, LMLO, …) and laterality |
| Audit | The upload flow attempts to record a `SCAN_UPLOADED` event |

### AI Analysis

| Feature | Details |
|---|---|
| Trigger | Doctor or admin calls `POST /api/ai/analyze/{scan_id}` |
| Output | Benign/Malignant prediction, confidence, heatmap PNG, lesion mask PNG |
| ROI source | Reported with each result: `manual_roi`, `segmentation_predicted_mask`, or `center_crop_fallback` |
| Storage | One row per scan in `ai_results`; re-running replaces the previous result |

### Radiologist Assignment

| Feature | Details |
|---|---|
| Send to radiologist | Doctor picks a radiologist; an assignment is created |
| Worklist | Dedicated `/worklist` page showing pending assignments |
| Responses | Accept · Reject with reason · Request more information |
| Doctor reply | Replying to an info request resets the assignment to `pending` |
| Re-assignment | Allowed after a rejection or an info request |
| Notifications | Supabase Realtime on `case_assignments`, shown as toast messages |

### Clinical Reports

Each report has seven sections, in this order:

| # | Section | Filled by |
|---|---|---|
| 1 | AI-generated summary | Drafted from the AI result; fully editable |
| 2 | Findings | Radiologist's free-text observations |
| 3 | Breast density | ACR category: A (fatty) · B (scattered) · C (heterogeneously dense) · D (extremely dense) |
| 4 | Impression | Radiologist's overall assessment |
| 5 | BI-RADS category | Assigned by the physician (0–6), **not** derived from the AI |
| 6 | Recommendation | e.g. routine screening, biopsy, ultrasound correlation |
| 7 | Doctor notes | Internal notes; included in the PDF |

- **Finalization** locks the report against casual edits.
- **PDF export** (jsPDF) includes a header, all seven sections, the physician's name, timestamps, and a clinical disclaimer. File name: `MedGuard-Report-{case_code}.pdf`.
- The report flow attempts to log changes and PDF exports.

### Dashboard (role-aware)

- **Everyone:** summary cards (active studies, awaiting review, AI results ready, urgent findings), recent cases with quick status edit, recent reports, high-priority findings
- **Doctors:** recent radiologist responses to their assignments
- **Radiologists:** pending assignments, with AI-flagged cases shown first
- **Admins:** recent audit log entries and a user management panel

---

## 6. AI Model

### Architecture

| Component | Details |
|---|---|
| Classifier | EfficientNetV2-S (`tf_efficientnetv2_s.in21k_ft_in1k`) with a custom head |
| Segmenter | U-Net with an EfficientNet-B3 encoder |
| Explainability | Grad-CAM++ on the last convolutional layer |
| Input size | 384 × 384 |
| Training | Cost-sensitive, to handle class imbalance |

### How a Scan Is Analyzed

The model finds the lesion first, then classifies a crop around it:

```
Step 1 — Find the lesion
  Full image → segmenter → coarse mask → bounding box of the largest region

Step 2 — Add context
  Expand the box (context_crop_ratio) and map it back to the original image

Step 3 — Classify
  Cropped image → classifier + Grad-CAM++ → prediction, confidence, heatmap

Step 4 — Refine the mask
  Same crop → segmenter → fine lesion mask

Step 5 — Return
  prediction · confidence · heatmap · mask · roi_source · processing_ms
```

**Where the crop comes from (`roi_source`):**

| Priority | Value | When it is used |
|---|---|---|
| 1 | `manual_roi` | The doctor supplied coordinates |
| 2 | `segmentation_predicted_mask` | The segmenter found a lesion |
| 3 | `center_crop_fallback` | The mask was empty — **not clinically validated** |

Because each request runs the segmenter twice (coarse + fine), it takes roughly twice the compute of a single pass. Latency is returned as `processing_ms`; the system has not been load-tested.

### Results

**Classification (680 test samples)**

The notebook evaluated classification on CBIS-DDSM lesion crops located using ground-truth ROI masks. The results measure classification with a known lesion location. Performance on full mammograms using automatically localized lesions was outside this evaluation.

| Metric | Test value at threshold 0.20 |
|---|---:|
| Balanced accuracy | 0.5852 |
| Malignant recall (sensitivity) | 0.9754 |
| Specificity | 0.1949 |
| False negatives | 7 of 285 malignant samples |
| False positives | 318 of 395 benign samples |

ROC-AUC was **0.7139** across thresholds. The 0.20 operating point was selected on the validation split and then applied to the test split.

**Segmentation**

| Metric | Value |
|---|---|
| Dice score | 0.8786 |
| IoU | 0.7997 |

**Explainability (Grad-CAM++ overlap with the ground-truth lesion mask on malignant test crops)**

| Metric | Value |
|---|---|
| Mean CAM-IoU | 0.5234 |
| Scans with CAM-IoU > 0.25 | 97.5% |

### Model Weights

Hosted on Hugging Face: **[Raseel5/MedGuard-AI-Weights](https://huggingface.co/Raseel5/MedGuard-AI-Weights)**

| File | Contents |
|---|---|
| `MedGuard_multitask_bundle_v1.pth` | Combined bundle — **this is the one the inference service uses** |
| `MedGuard_classifier_v1.pth` | Classifier weights only |
| `MedGuard_segmenter_v1.pth` | Segmenter weights only |
| `MedGuard_summary_v1.json` | Training summary and metrics |

The full training pipeline is in `notebooks/MedGuard_MultiTask_v1.ipynb`.

---

## 7. Dataset

| Property | Details |
|---|---|
| Dataset | CBIS-DDSM (Curated Breast Imaging Subset of DDSM) |
| Provider | The Cancer Imaging Archive (TCIA) |
| Link | https://www.cancerimagingarchive.net/collection/cbis-ddsm/ |
| Test set | 680 samples |

Dataset images are **not included** in this repository (see [§17](#17-license--legal)).

> Lee, R. S., et al. (2017). A curated mammography data set for use in computer-aided detection and diagnosis research. *Scientific Data*, 4, 170177. https://doi.org/10.1038/sdata.2017.177

---

## 8. Installation & Setup

### Prerequisites

| Requirement | Version |
|---|---|
| Python | 3.11 or newer |
| Node.js | 18 or newer |
| Supabase account | Free tier is enough |
| Docker | Optional, for the inference service |

### Step 1 — Clone and download the weights

```bash
git clone https://github.com/Maram1alzahrani/MedGuard-AI.git
cd MedGuard-AI

mkdir -p inference/weights
curl -L "https://huggingface.co/Raseel5/MedGuard-AI-Weights/resolve/main/MedGuard_multitask_bundle_v1.pth?download=true" \
     -o inference/weights/MedGuard_multitask_bundle_v1.pth
```

### Step 2 — Install dependencies

Each Python service has its own virtual environment. Run each block from the repository root.

```bash
# Backend
cd backend
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS / Linux
pip install -r requirements.txt
cd ..

# Inference service
cd inference
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS / Linux
pip install -r requirements.txt
cd ..

# Frontend
cd frontend
npm install
cd ..
```

### Step 3 — Set up Supabase

1. Create a new Supabase project.
2. Set up the required `dev` schema, enums, RLS policies, and `create_user_by_admin` RPC in Supabase. The repository does not include the SQL definitions.
3. Enable Realtime for assignments:
   ```sql
   ALTER PUBLICATION supabase_realtime ADD TABLE dev.case_assignments;
   ```
4. Create a storage bucket named `mammograms`.
5. Create the first admin user from the Supabase Dashboard.

### Step 4 — Verify the model (optional)

```bash
cd inference
MODEL_BUNDLE_PATH=weights/MedGuard_multitask_bundle_v1.pth python scripts/smoke_test.py
# Expected output: ALL SMOKE TESTS PASSED
```

To test without the real weights, generate a dummy bundle with `python scripts/make_dummy_bundle.py`.

---

## 9. Environment Variables

Create these files before starting the services. **Never commit them** — `.env` is already in `.gitignore`.

### `backend/.env`

```env
SUPABASE_URL=https://<project-id>.supabase.co
SUPABASE_ANON_KEY=<anon-key>
SUPABASE_SERVICE_ROLE_KEY=<service-role-key>
SUPABASE_JWT_SECRET=<jwt-secret>
APP_ENV=development
DB_SCHEMA=dev
INFERENCE_SERVICE_URL=http://localhost:8001
```

### Inference service

```env
MODEL_BUNDLE_PATH=weights/MedGuard_multitask_bundle_v1.pth
INFERENCE_DEVICE=cpu
```

### `frontend/.env`

```env
VITE_SUPABASE_URL=https://<project-id>.supabase.co
VITE_SUPABASE_ANON_KEY=<anon-key>
VITE_DB_SCHEMA=dev
VITE_API_URL=http://localhost:8000
```

> **Switching to production:** set `DB_SCHEMA=public` and `VITE_DB_SCHEMA=public`. No code changes are needed.

---

## 10. Running the System

### Option A — One command (Windows PowerShell)

```powershell
.\start-all.ps1
```

Each service can also be started on its own with `start-inference.ps1`, `start-backend.ps1`, or `start-frontend.ps1`.

### Option B — Manually, in three terminals (any OS)

Start the services in this order:

```bash
# Terminal 1 — Inference service (port 8001)
cd inference && source venv/bin/activate
MODEL_BUNDLE_PATH=weights/MedGuard_multitask_bundle_v1.pth uvicorn app.main:app --port 8001

# Terminal 2 — Backend (port 8000)
cd backend && source venv/bin/activate
uvicorn app.main:app --port 8000

# Terminal 3 — Frontend (port 5173)
cd frontend && npm run dev
```

On Windows, activate with `venv\Scripts\activate` instead of `source venv/bin/activate`.

### Option C — Inference service in Docker

```bash
cd inference
docker build -t medguard-inference .
docker run --rm -p 8001:8001 \
  -v "$(pwd)/weights:/app/weights:ro" \
  -e MODEL_BUNDLE_PATH=/app/weights/MedGuard_multitask_bundle_v1.pth \
  medguard-inference
```

Then open **http://localhost:5173** and log in with the admin account.

---

## 11. API Reference

### Application Backend — `http://localhost:8000`

| Method | Path | Who can call it | Description |
|---|---|---|---|
| `POST` | `/api/auth/login` | Anyone | Log in with email and password; returns a JWT |
| `GET` | `/api/auth/me` | Logged-in user | Current user's profile |
| `POST` | `/api/auth/create-user` | Admin | Create a user account |
| `GET` | `/api/cases` | Logged-in user | List cases visible to this role |
| `POST` | `/api/cases` | Logged-in user | Create a case |
| `POST` | `/api/scans` | Logged-in user | Upload a scan |
| `GET` | `/api/scans/case/{case_id}` | Logged-in user | List the scans in a case |
| `POST` | `/api/ai/analyze/{scan_id}` | Doctor, Admin | Run AI analysis on a scan |

Authenticated requests send the JWT as `Authorization: Bearer <token>`.

### Inference Service — `http://localhost:8001`

**`GET /health`** — returns `status`, `device`, `threshold`, `image_size`, and `pipeline_version`. Returns 503 if the model bundle could not be loaded.

**`POST /predict`** — `multipart/form-data`

| Field | Required | Description |
|---|---|---|
| `image` | Yes | The mammogram image |
| `roi_x`, `roi_y`, `roi_w`, `roi_h` | No | A manual region of interest |

Response fields: `prediction`, `confidence`, `heatmap_png_base64`, `segmentation_mask_png_base64`, `roi_source`, `processing_ms`.

---

## 12. Project Structure

```
MedGuard-AI/
│
├── backend/                        # Application backend (FastAPI)
│   ├── app/
│   │   ├── config.py               # Settings loaded from environment variables
│   │   ├── database.py             # Supabase clients (anon + admin)
│   │   ├── main.py                 # FastAPI app and CORS setup
│   │   ├── routers/
│   │   │   ├── auth.py             # Login, logout, user management
│   │   │   ├── cases.py            # Case endpoints
│   │   │   ├── scans.py            # Scan upload and PNG conversion
│   │   │   ├── ai.py               # AI analysis orchestration
│   │   │   └── dependencies.py     # JWT validation and require_role()
│   │   └── schemas/                # Pydantic request/response models
│   └── requirements.txt
│
├── inference/                      # AI inference service (stateless)
│   ├── app/
│   │   ├── main.py                 # Endpoints: /health, /predict
│   │   ├── inference.py            # InferenceEngine (lesion-first pipeline)
│   │   └── model.py                # Model classes and preprocessing (from the notebook)
│   ├── scripts/
│   │   ├── make_dummy_bundle.py    # Creates dummy weights for testing
│   │   └── smoke_test.py           # API contract test (no server needed)
│   ├── weights/                    # Not in Git — download from Hugging Face
│   ├── Dockerfile                  # CPU-only, python:3.11-slim
│   └── requirements.txt
│
├── frontend/                       # React single-page app
│   ├── src/
│   │   ├── features/
│   │   │   ├── auth/               # Login, AuthContext
│   │   │   ├── cases/              # Case list, case details, scans
│   │   │   ├── upload/             # Scan upload
│   │   │   ├── ai-results/         # AI results viewer and canvas workstation
│   │   │   ├── assignment/         # Radiologist assignment and real-time notifications
│   │   │   ├── reports/            # Clinical reports and PDF export
│   │   │   ├── dashboard/          # Role-aware dashboard and audit log
│   │   │   └── admin/              # User management
│   │   ├── components/             # Shared UI (CircularGauge, StatusQuickEdit, Spinner…)
│   │   ├── layouts/                # AppLayout, Navbar, Sidebar, ProtectedRoute
│   │   ├── lib/                    # Supabase client, audit logging, design tokens
│   │   └── styles/                 # CSS tokens and theme
│   └── tailwind.config.ts
│
├── notebooks/
│   └── MedGuard_MultiTask_v1.ipynb # Full training pipeline
│
├── start-all.ps1                   # Starts all three services (Windows)
├── start-backend.ps1
├── start-frontend.ps1
├── start-inference.ps1
└── README.md
```

### Frontend Code Organization

| Layer | Location | Rule |
|---|---|---|
| Routing | `src/App.tsx` | Composition only; no logic |
| Layout | `src/layouts/` | Page structure and navigation |
| Pages | `features/*/pages/` | Combine hooks and components |
| Hooks | `features/*/hooks/` | Domain state; call services |
| Services | `features/*/services/` | Supabase/API calls only; no state |
| Shared UI | `src/components/` | Stateless or minimal local state |
| Utilities | `src/utils/` | Pure functions; no React imports |
| Design | `src/styles/`, `src/lib/` | CSS tokens and Tailwind config |

### Key Files

| File | What it does |
|---|---|
| `backend/app/routers/ai.py` | Runs the 7-step AI analysis flow |
| `backend/app/routers/dependencies.py` | JWT validation and the `require_role()` factory |
| `inference/app/inference.py` | The lesion-first inference pipeline |
| `inference/app/model.py` | Model classes and preprocessing |
| `frontend/src/lib/supabaseClient.ts` | Supabase client scoped to the `dev`/`public` schema |
| `frontend/src/features/reports/utils/exportReportPdf.ts` | PDF report generation |

---

## 13. Technology Stack

### Frontend

| Library | Version | Purpose |
|---|---|---|
| React | 19.2.6 | UI framework |
| TypeScript | ~6.0.2 | Static typing |
| Vite | 8.0.12 | Build tool and dev server |
| React Router DOM | 7.16.0 | Client-side routing |
| @supabase/supabase-js | 2.107.0 | Database, auth, storage, realtime |
| Axios | 1.17.0 | HTTP client |
| fabric.js | — | Interactive dual-view image canvas |
| Framer Motion | 12.40.0 | Page animations |
| jsPDF | 4.2.1 | PDF report generation |
| Tailwind CSS | 4.3.0 | Styling |

### Application Backend

| Library | Version | Purpose |
|---|---|---|
| FastAPI | 0.136.3 | Web framework |
| supabase-py | 2.30.0 | Supabase client |
| python-jose | 3.3.0 | JWT decoding |
| httpx | 0.28.1 | Async calls to the inference service |
| Pillow | 10.3.0 | Image conversion |

### Inference Service

| Library | Version | Purpose |
|---|---|---|
| PyTorch | 2.4.1 | Model inference |
| timm | latest | EfficientNetV2-S backbone |
| segmentation-models-pytorch | 0.5.0 | U-Net segmenter |
| Albumentations | 1.4.18 | CLAHE and normalization |
| OpenCV (headless) | 4.10.0.84 | Image processing and heatmap coloring |

### Infrastructure

| Component | Details |
|---|---|
| Supabase | PostgreSQL · Auth · Storage · Realtime · RLS |
| Schemas | `dev` for development, `public` for production |
| Docker | Containerized inference service |

---

## 14. Security & Privacy

| Control | Implementation |
|---|---|
| Authentication and roles | Protected FastAPI routes validate Supabase bearer tokens, check whether the account is active, and apply role checks where configured. The frontend uses role-aware navigation and route guards. |
| Database access | The browser connects directly to Supabase for some reads and writes. Access depends on the grants and RLS policies configured in the deployment. The FastAPI service-role client bypasses RLS. |
| Patient identifiers | The case form collects a `patient_alias`. |
| Audit logging | Selected operations attempt to write events to `audit_logs`, including case creation, scan uploads, and report changes. Frontend audit insert errors are logged to the console. |
| Secrets configuration | The backend loads Supabase credentials from environment variables. `.env` is ignored by Git. |
| CORS | FastAPI uses the origins set in `CORS_ORIGINS`. The default allows localhost and `127.0.0.1`. |

---

## 15. Limitations & Future Work

### Known Limitations

| Limitation | Details |
|---|---|
| One scan at a time | Each `/predict` call analyzes a single image |
| Basic DICOM support | DICOM files are decoded with Pillow; their metadata is not read |
| Fallback crop | `center_crop_fallback` has not been clinically validated |
| No analysis history | Re-running analysis replaces the previous result |
| CPU-only Docker image | No GPU Dockerfile yet |
| Ground-truth lesion location | The reported classifier metrics use crops from ground-truth masks. End-to-end performance with automatic lesion localization remains unevaluated in the notebook. |
| Low specificity | At threshold 0.20, 318 of 395 benign test crops were classified as malignant (specificity 0.1949). |
| Database authorization | The repository does not include the deployed Supabase grants or RLS policy definitions. Database-level enforcement requires verification against the deployment. |
| Audit guarantees | Frontend audit insert failures can leave gaps. The repository does not establish append-only enforcement for `audit_logs`. |
| Case deletion | The frontend sets deletion metadata and filters flagged rows in its case list. The admin-only FastAPI delete endpoint deletes the case row. |

### Future Work

- Manual region selection on the canvas before analysis
- Multi-view fusion (combine RCC, RMLO, LCC, and LMLO)
- Keep a history of AI analyses instead of overwriting
- GPU-enabled Dockerfile
- Task queue (e.g. Celery) to scale inference
- LLM-drafted report text
- Read DICOM metadata

---

## 16. Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `GET /health` returns 503 | Model bundle not found | Check `MODEL_BUNDLE_PATH` and that the weights were downloaded |
| `new row violates RLS policy` | Missing INSERT policy | Add the RLS policy and check the user's role |
| Radiologist list is empty | `role_id` mismatch | Check the role UUIDs in the `roles` table |
| CORS errors | Frontend port changed | Restart the backend |
| `Cannot coerce result to single JSON` | Missing UPDATE policy on `case_assignments` | Add an UPDATE policy for authenticated users |
| `Could not find column in schema cache` | Stale PostgREST cache | Run `NOTIFY pgrst, 'reload schema';` in the Supabase SQL Editor |

---

## 17. License & Legal

### Code

This repository is released for **academic and research purposes only**. All rights reserved by the authors © 2025–2026. For commercial or clinical use, please contact the authors.

### Dataset

The model was trained on **CBIS-DDSM**, provided by The Cancer Imaging Archive (TCIA) under the [Creative Commons Attribution 3.0 (CC BY 3.0)](https://creativecommons.org/licenses/by/3.0/) license. Following TCIA's data usage policies, the images are **not distributed** with this repository. You can request access at https://www.cancerimagingarchive.net/collection/cbis-ddsm/.

Required attribution:

> Lee, R. S., et al. (2017). A curated mammography data set for use in computer-aided detection and diagnosis research. *Scientific Data*, 4, 170177. https://doi.org/10.1038/sdata.2017.177

### Clinical Disclaimer

> ⚠️ **This system is for research and educational purposes only.**
> MedGuard AI is **not** a certified medical device and is **not** approved for clinical diagnosis.
> AI outputs are assistive information only. All clinical decisions must be made by a licensed physician.
> The authors assume no liability for clinical use of this system.

---

## 18. Acknowledgements

We sincerely thank the **Saudi Digital Academy (SDA)** for organizing and supporting the AI Engineering Bootcamp, which made this project possible.

We are especially grateful to our instructors and mentors at **WeCloudData** for their guidance, technical mentorship, and feedback throughout the project:

- Majid Jaberipour
- Yusuf Mesbah
- Stan Taov
- Shaohua Zhang

We also thank the open-source projects and organizations whose work we built on:

- [PyTorch](https://pytorch.org/) — deep learning framework
- [timm](https://github.com/huggingface/pytorch-image-models) — EfficientNetV2 backbone
- [segmentation-models-pytorch](https://github.com/qubvel/segmentation_models.pytorch) — U-Net implementation
- [Albumentations](https://albumentations.ai/) — image preprocessing
- [FastAPI](https://fastapi.tiangolo.com/) — backend framework
- [Supabase](https://supabase.com/) — database, auth, storage, and realtime
- [React](https://react.dev/) — frontend framework
- [fabric.js](http://fabricjs.com/) — interactive image canvas
- [jsPDF](https://github.com/parallax/jsPDF) — PDF generation
- [The Cancer Imaging Archive (TCIA)](https://www.cancerimagingarchive.net/) — CBIS-DDSM dataset

---

## 19. References

1. Selvaraju, R. R., et al. (2017). *Grad-CAM: Visual Explanations from Deep Networks via Gradient-based Localization.* ICCV 2017.
2. Chattopadhay, A., et al. (2018). *Grad-CAM++: Generalized Gradient-based Visual Explanations for Deep Convolutional Networks.* WACV 2018.
3. Tan, M., & Le, Q. V. (2021). *EfficientNetV2: Smaller Models and Faster Training.* ICML 2021.
4. Ronneberger, O., et al. (2015). *U-Net: Convolutional Networks for Biomedical Image Segmentation.* MICCAI 2015.
5. American College of Radiology. *ACR BI-RADS® Atlas, 5th Edition.* ACR, 2013.
6. Lee, R. S., et al. (2017). *A curated mammography data set for use in computer-aided detection and diagnosis research.* Scientific Data, 4, 170177.

---

## 20. Citation

> Maram Alzahrani, Raseel Mohammed, Arwa Alshanbari, and Saja Abdullah (2026). *MedGuard AI: A Multitask Deep Learning Platform for Mammographic Breast Cancer Screening*. [GitHub repository](https://github.com/Maram1alzahrani/MedGuard).

<details>
<summary>BibTeX</summary>

```bibtex
@software{medguard_ai_2026,
  author = {Maram Alzahrani and Raseel Mohammed and Arwa Alshanbari and Saja Abdullah},
  title  = {{MedGuard AI}: A Multitask Deep Learning Platform for Mammographic Breast Cancer Screening},
  year   = {2026},
  url    = {https://github.com/Maram1alzahrani/MedGuard},
}
```

</details>

---

<div align="center">

Made by Team MedGuard AI

</div>
