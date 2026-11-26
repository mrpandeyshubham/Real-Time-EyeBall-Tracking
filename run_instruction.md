# Run Instructions — TrueEyeball

Follow these steps to set up, enroll, run, and test the **TrueEyeball** platform.

## Prerequisites
- Python 3.11 or newer
- Webcam connected and accessible
- `face_landmarker.task` and `hand_landmarker.task` present in the project root

## Setup
1. **Create and activate a virtual environment:**
   - Windows (PowerShell/CMD):
     ```bash
     python -m venv .venv
     .venv\Scripts\activate
     ```
   - Mac/Linux:
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## First-Time Initialization
1. **Enroll a user (biometric face registration + calibration):**
   ```bash
   python register.py
   ```
   *(Note: Up to 1 active `OWNER` and 10 active `STAFF` accounts are permitted. Manage existing users with `python manage_users.py list`.)*

2. **Seed sample library books (optional, idempotent):**
   ```bash
   python seed_books.py
   ```

## Running the Application
- **Smart Library Management & AI Command Center:**
  ```bash
  python main.py
  ```
  *(Or run `run.bat` on Windows.)*

- **Desktop HCI Dashboard (Cursor & Calibration Wizard):**
  ```bash
  python TrueEyeball_App.py
  ```

## Running Tests
```bash
python -m pytest -v
```
Or run `run_tests.bat` on Windows.
