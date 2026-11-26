# TrueEyeball: An AI-Powered Human-Computer Interaction Platform with Smart Library Management

[![CI](https://github.com/mrpandeyshubham/Real-Time-EyeBall-Tracking/actions/workflows/ci.yml/badge.svg)](https://github.com/mrpandeyshubham/Real-Time-EyeBall-Tracking/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Vision-5C3EE8?logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Landmarks-0097A7)
![CustomTkinter](https://img.shields.io/badge/CustomTkinter-GUI-1F6AA5)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white)
![OpenPyXL](https://img.shields.io/badge/OpenPyXL-Reports-217346)
![License](https://img.shields.io/badge/license-Educational-000000)

---

## Overview

**TrueEyeball** is an AI-powered, touchless Human–Computer Interaction (HCI) platform that extends the minor project *Eye Ball Motion Tracking System* (`Real-Time-EyeBall-Tracking`) into a unified, modular desktop system.

Using a standard webcam, TrueEyeball combines **OpenCV** with **MediaPipe** facial and hand landmark pipelines to deliver eye movement tracking, adaptive blink detection, hand-gesture recognition, biometric face authentication with continuous presence verification, cursor stabilization, and a **Smart Library Management** & **Study Notes** application backed by **SQLite** and **OpenPyXL** Excel reporting.

---

## Key Features

- **Eye Tracking & Adaptive Blink Detection (`modules/eye_tracker.py`)**
  - Computes Eye Aspect Ratio (EAR) from MediaPipe Face Landmarker points.
  - Uses user-adaptive baseline EAR thresholds, blink duration bounds, and debouncing to prevent accidental clicks.
  - Supports left/right blink click triggers and sustained both-eyes-closed pause detection.
- **Hand Tracking & Gesture State Machine (`modules/hand_tracker.py`, `modules/gesture_engine.py`, `library_app/gestures.py`)**
  - Tracks 21 hand landmarks per hand using MediaPipe Hand Landmarker.
  - Uses a state-based gesture engine (`NONE`, pointing, holding, continuous, swipe, and thumb poses) with temporal confirmation and cooldowns so held poses do not fire repeated unintended transactions.
- **Cursor Stabilization (`modules/ai_processor.py`)**
  - Reduces webcam landmark jitter using confidence filtering, deadzone suppression, velocity-based dynamic smoothing, and Exponential Moving Average (EMA) filtering:
    $$S_t = \alpha X_t + (1 - \alpha) S_{t-1}$$
- **Biometric Face Authentication & Continuous Verification (`modules/auth/`)**
  - Enrolls facial feature embeddings into Fernet-encrypted local storage (`.user_profiles.enc`).
  - Unlocks interaction only after identity verification and continuously monitors user presence to lock the session if the authorized user disappears or changes.
- **Role-Based Access Control (`library_app/permissions.py`)**
  - Enforces **OWNER** (max 1 active) and **STAFF** (max 10 active) boundaries at both command-registry and database layers.
  - Supports soft deactivation/reactivation of staff accounts while preserving historical transaction integrity.
- **Smart Library Management & Study Notes (`library_app/`)**
  - Multithreaded CustomTkinter GUI with Grid/List views, search, status filtering, and pagination.
  - Touchless book navigation, `ISSUE_BOOK`, `RETURN_BOOK`, context switching (`LIBRARY` ↔ `STUDY_NOTES`), and on-screen report status dialogs.
  - Exports role-scoped Excel workbooks (`TrueEyeball_Library_Report.xlsx` for Owner, `TrueEyeball_Staff_Report.xlsx` for Staff) via OpenPyXL.

---

## Evolution from Minor Project

| Feature | Minor Project (`Real-Time-EyeBall-Tracking`) | TrueEyeball Major Project |
|---|---|---|
| Eye tracking | Basic EAR + cursor control | Improved + user-adaptive baseline |
| Blink detection | Fixed threshold | Adaptive threshold + duration + debounce |
| Hand tracking | Basic index fingertip pointer | Full 21-landmark multi-gesture tracking |
| Gesture recognition | None | Temporal gesture state machine + cooldowns |
| Authentication | None | Encrypted face enrollment + continuous verification |
| Cursor stabilization | Simple division smoothing | Deadzone + velocity mapping + EMA smoothing |
| Application | Virtual mouse only | Smart Library Management + Study Notes + RBAC |
| Database & Reporting | None | SQLite relational DB + OpenPyXL Excel reports |

---

## System Architecture

TrueEyeball follows a layered pipeline connecting perception to authorization, command interpretation, and application state:

```text
1. Input Layer          → Webcam Capture (OpenCV)
2. Perception Layer     → Face & Hand Landmark Extraction (MediaPipe)
3. AI Processing Layer  → EAR Blink Analysis, Gesture State Machine, EMA + Velocity Stabilization
4. Authentication Layer → Face Verification & Continuous Presence Check
5. Interaction Layer    → Context Analyzer + IntentEngine (action_mappings.json) + CommandRegistry (RBAC)
6. Application Layer    → CustomTkinter Smart Library / Study Notes GUI + SQLite + OpenPyXL Reports
```

---

## Gesture & Control Mapping

### Smart Library (`LIBRARY` context in `action_mappings.json`)

| Gesture | Resolved Intent | Application Action |
|---|---|---|
| Point Left / Swipe Left | `SELECT_BOOK_LEFT` | Select previous / left book |
| Point Right / Swipe Right | `SELECT_BOOK_RIGHT` | Select next / right book |
| Point Up | `SELECT_BOOK_UP` | Select book above in grid |
| Point Down | `SELECT_BOOK_DOWN` | Select book below in grid |
| Right Thumb Up | `ISSUE_BOOK` | Issue selected book |
| Right Thumb Down | `RETURN_BOOK` | Return selected book |
| Both Thumbs Up | `SWITCH_CONTEXT` | Switch between Library and Study Notes |
| Both Thumbs Down | `CANCEL` | Cancel current action |

### Study Notes (`STUDY_NOTES` context)

| Gesture | Resolved Intent | Application Action |
|---|---|---|
| Swipe Left / Swipe Right | `PREVIOUS_NOTE` / `NEXT_NOTE` | Navigate notes |
| Index Point | `NEW_NOTE` | Create a new blank note |
| Right Thumb Up | `SAVE_NOTE` | Save current note |
| Right Thumb Down | `DELETE_NOTE` | Delete current note |
| Both Thumbs Up | `SWITCH_CONTEXT` | Return to Library view |

### General Desktop / Eye Controls (`TrueEyeball_App.py` / `core_backend.py`)

| Control / Gesture | Action |
|---|---|
| `INDEX_POINT` (Hand) | Stabilized cursor movement |
| Left Eye Blink / `PINCH` | Left click |
| Right Eye Blink / `TWO_FINGERS` | Right click |
| Both Eyes Closed (> 1s) / `FIST` | Pause interaction |
| `THREE_FINGERS` | Scroll mode |
| `FIVE_FINGERS` | Virtual keyboard trigger |

---

## Technology Stack

- **Language:** Python 3.11+
- **Computer Vision:** OpenCV (`opencv-python`), MediaPipe (`face_landmarker.task`, `hand_landmarker.task`)
- **GUI:** CustomTkinter, Pillow
- **Database:** SQLite (`data/library.db`)
- **Reporting:** OpenPyXL (`data/reports/`)
- **Security:** `cryptography` (Fernet + PBKDF2-HMAC-SHA256)
- **Automation & Math:** PyAutoGUI, NumPy
- **Testing:** `pytest`, `unittest`

---

## Project Structure

```text
Real-Time-EyeBall-Tracking/
├── data/                         # SQLite database (library.db) and exported Excel reports
├── library_app/                  # Smart Library & Study Notes GUI, commands, DB, reports
│   ├── commands/                 # CommandRegistry and Library/Notes command handlers
│   ├── database/                 # SQLite DatabaseManager, schema, migrations, repositories
│   ├── reports/                  # ReportService and OpenPyXL ExcelExporter
│   ├── ui/                       # Book details and CRUD dialogs
│   ├── app.py                    # Main LibraryApp & StudyNotesView CustomTkinter GUI
│   ├── gestures.py               # LibraryGestureEngine (state machine + swipe/thumb detection)
│   ├── models.py                 # LibraryModel & NotesModel
│   ├── permissions.py            # RBAC PermissionManager (OWNER / STAFF)
│   └── test_logic.py             # Core model & storage logic check
├── modules/                      # Modular AI/HCI perception & interaction engines
│   ├── auth/                     # AuthManager, FaceRecognizer, encrypted UserStorage, AuthLogger
│   ├── calibration/              # CalibrationEngine, AdaptiveLearningEngine, AdaptiveConfig
│   ├── context/                  # ContextAnalyzer & IntentEngine
│   ├── evaluation/               # EvaluationManager & benchmark reporting
│   ├── prediction/               # N-gram & dictionary prediction engine
│   ├── ui/                       # CalibrationWizard & Virtual Keyboard UI
│   ├── ai_processor.py           # CursorStabilizer (EMA + velocity mapping + deadzone)
│   ├── eye_tracker.py            # EyeTracker (EAR + adaptive blink detection)
│   ├── gesture_engine.py         # Desktop GestureEngine
│   ├── hand_tracker.py           # HandTracker (21 landmarks)
│   └── mouse_actions.py          # MouseController (PyAutoGUI)
├── tests/                        # Unit and service test suite
├── action_mappings.json          # Context-to-intent gesture mappings
├── core_backend.py               # Multithreaded AI processing loop
├── face_landmarker.task          # MediaPipe Face Landmarker model asset
├── hand_landmarker.task          # MediaPipe Hand Landmarker model asset
├── main.py                       # Primary entry point (launches LibraryApp)
├── TrueEyeball_App.py            # Desktop HCI Dashboard entry point
├── register.py                   # GUI User Registration & biometric enrollment
├── manage_users.py               # CLI user management (list, rename, revoke)
├── seed_books.py                 # Seeds 100+ technical & general books into SQLite
├── requirements.txt              # Python dependencies
├── run.bat                       # Windows launcher for main.py
└── run_tests.bat                 # Windows automated test runner
```

---

## Getting Started

### 1. Prerequisites
- Python 3.11+ (with Tkinter support)
- A working webcam
- `face_landmarker.task` and `hand_landmarker.task` in the project root

### 2. Installation
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Register a User & Seed Books
```bash
# Enroll a biometric profile (OWNER or STAFF)
python register.py

# Optional: populate 100+ books into data/library.db
python seed_books.py
```

### 4. Manage Registered Users (CLI)
```bash
python manage_users.py list
python manage_users.py rename "Old_Name" "New_Name"
python manage_users.py revoke "User_Name"
```

### 5. Run the Application
```bash
# Launch Smart Library & AI Command Center (or double-click run.bat)
python main.py

# Or launch the Desktop HCI Control Dashboard
python TrueEyeball_App.py
```

### 6. Run the Test Suite
```bash
python -m pytest -v
# or on Windows:
run_tests.bat
```

---

## License

Intended for educational and research purposes.
