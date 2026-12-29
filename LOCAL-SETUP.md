# FaceLogix — Local Windows Setup Guide

Reproducible native Windows setup guide for running **FaceLogix** locally (without Docker or WSL2) using CPU-based ONNX facial recognition inference and PostgreSQL 16 + `pgvector`.

> **Local-only notice:** All services are bound exclusively to `127.0.0.1` (loopback). Do **not** expose this development setup to the public internet.

---

## 1. Prerequisites & System Requirements

- **OS:** Windows 10/11 (64-bit)
- **RAM:** 8 GB minimum
- **Disk:** ~2 GB free for PostgreSQL binaries, Python venvs, npm packages, and ONNX models
- **Tools installed:**
  - `git`
  - **Python 3.11.x** (matches the repository's target version and hash-locked dependencies)
    ```powershell
    winget install --id Python.Python.3.11 --exact --scope user --accept-package-agreements --accept-source-agreements
    ```
  - **Node.js 20+** (verified with Node v22.19.0 / npm 11.10.0)
  - Microsoft Visual C++ 2015–2022 Redistributable (x64) (`vcruntime140.dll`, `msvcp140.dll`, `vcruntime140_1.dll`)

> **Alternative (Docker):** If you install Docker Desktop + WSL2 later, the upstream repository supports `./scripts/dev-setup.sh` (from Git Bash/WSL) using `docker/docker-compose.dev.yml`.

---

## 2. Service URLs

| Service | Local URL | Binding |
| --- | --- | --- |
| Frontend Web App (PWA, HTTPS) | `https://localhost:5173` | `127.0.0.1:5173` |
| Backend FastAPI | `http://127.0.0.1:8000` | `127.0.0.1:8000` |
| Backend API Docs (Swagger UI) | `http://127.0.0.1:8000/api/docs` | `127.0.0.1:8000` |
| Backend ReDoc | `http://127.0.0.1:8000/api/redoc` | `127.0.0.1:8000` |
| Backend Readiness | `http://127.0.0.1:8000/health/ready` | `127.0.0.1:8000` |
| Face Service Readiness | `http://127.0.0.1:8001/health/ready` | `127.0.0.1:8001` |
| PostgreSQL 16 + `pgvector` | `127.0.0.1:5432` | `127.0.0.1:5432` |

> **Browser TLS note:** Vite uses `@vitejs/plugin-basic-ssl` to serve HTTPS on `localhost` (required by browsers for webcam `getUserMedia` access). Accept the one-time self-signed certificate warning in your browser. Frontend requests call same-origin `/api/v1`, proxied by Vite to `http://127.0.0.1:8000`.

---

## 3. Windows Compatibility Fixes Applied

1. **Filename casing collision (tracked repo fix):** `frontend/src/components/records/` contained both `ownAttendance.ts` and `OwnAttendance.tsx`. On case-insensitive Windows NTFS, TypeScript/ESLint/Vite resolved extensionless `@/components/records/OwnAttendance` to `ownAttendance.ts`, failing `lint`, `typecheck`, and `build`.
   - Fix: Renamed `ownAttendance.ts` → `ownAttendanceData.ts` and updated its import in `OwnAttendance.tsx`.
2. **Linux-only Python dependency (`uvloop`):** Both `backend/requirements.txt` and `face_service/requirements.txt` include `uvloop==0.22.1`, which does not support Windows. Install filtered copies (`.local/reqs/*-win.txt`) stripping only `uvloop==0.22.1` while keeping `--require-hashes` intact.
3. **Windows timezone database (`tzdata`):** Python's `zoneinfo.ZoneInfo` on Windows requires the `tzdata` package (not shipped with Windows Python). Without it, even `ZoneInfo("UTC")` raises `ZoneInfoNotFoundError`. Installed `tzdata` into `backend\.venv`.
4. **Dev dependency (`colorama`):** On Windows, `build` / `pytest` require `colorama`, which is absent from the Linux-compiled `requirements-dev.txt`. Installed `colorama==0.4.6` before installing dev packages with `--require-hashes --no-deps`.
5. **Alembic environment variable:** `backend/alembic/env.py` reads `DATABASE_URL` from the process environment (not automatically from `backend/.env`), so export `DATABASE_URL` before running `alembic`.

---

## 4. Reproducible Clean Installation Steps

Run from `D:\Projects\FACE-TRACK`:

### 4.1 Clone repository
```powershell
git clone https://github.com/LunarithmAI/FaceLogix.git .
```

### 4.2 Download & verify PostgreSQL 16 + `pgvector` (no admin required)
1. Download the official EnterpriseDB Windows x64 binaries ZIP (`postgresql-16.16-4-windows-x64-binaries.zip`) and verify its SHA-256 against `https://get.enterprisedb.com/postgresql/postgresql-16.16-4-windows-x64-binaries.zip.sha256`.
2. Extract to `.local\pgsql\`.
   > Tip: `tar.exe -xf <zip> -C .local` is much faster than PowerShell `Expand-Archive`.
3. Download `vector.v0.8.6-pg16.zip` from `https://github.com/andreiramani/pgvector_pgsql_windows/releases/tag/0.8.6_16` (community-compiled Windows binary; verify SHA-256 against the GitHub release digest).
   - Note: For production, prefer the official Linux Docker image `pgvector/pgvector:pg16` or build `pgvector` from official source.
4. Copy:
   - `lib\vector.dll` → `.local\pgsql\lib\`
   - `share\extension\*` → `.local\pgsql\share\extension\`
   - `include\server\extension\vector\*` → `.local\pgsql\include\server\extension\vector\`

### 4.3 Generate secrets & `.env` files
Generate cryptographically random values (`>= 32` characters for `JWT_SECRET_KEY` and `DEVICE_TOKEN_SECRET`, plus strong passwords for `postgres` and `facelogix`). Store DB passwords in `.local\secrets\` with user-only ACLs (`icacls`), and create:
- `backend\.env` with `DATABASE_URL`, `FACE_SERVICE_URL=http://127.0.0.1:8001`, `FACE_SERVICE_TIMEOUT=15.0`, `JWT_SECRET_KEY`, `DEVICE_TOKEN_SECRET`, `CORS_ORIGINS=["https://localhost:5173"]`, `DEBUG=false`, `ENVIRONMENT=development`.
- `face_service\.env` with `MODELS_DIR=./models`, `ONNX_PROVIDERS=["CPUExecutionProvider"]`, `ORT_INTRA_OP_THREADS=2`, `ORT_INTER_OP_THREADS=1`, `MAX_CONCURRENT_INFERENCES=1`.

> Do **not** commit `.env` files or `.local/` (keep `.local/` and `LOCAL-SETUP.md` ignored via `.git/info/exclude` or `.gitignore`).

### 4.4 Initialize PostgreSQL & run migrations
```powershell
.\.local\pgsql\bin\initdb.exe -D .local\pgdata -U postgres --encoding=UTF8 --locale=C --auth=scram-sha-256 --pwfile=.local\secrets\pg_superuser_password.txt
Add-Content .local\pgdata\postgresql.conf "`nlisten_addresses = '127.0.0.1'`nport = 5432`npassword_encryption = scram-sha-256`n"
.\.local\pgsql\bin\pg_ctl.exe -D .local\pgdata -l .local\logs\postgres.log -w start
```
Create role `facelogix`, database `facelogix` owned by `facelogix`, enable `CREATE EXTENSION IF NOT EXISTS vector; CREATE EXTENSION IF NOT EXISTS btree_gist;`, then run migrations:
```powershell
cd backend
$line = Get-Content .env | Where-Object { $_ -match '^DATABASE_URL=' } | Select-Object -First 1
$env:DATABASE_URL = $line.Substring('DATABASE_URL='.Length).Trim()
.\.venv\Scripts\alembic.exe upgrade head
.\.venv\Scripts\alembic.exe check
```

### 4.5 Python virtual environments & ONNX models
Use Python 3.11 (`C:\Users\<user>\AppData\Local\Programs\Python\Python311\python.exe`):
1. Create `backend\.venv` and `face_service\.venv`.
2. Strip the `uvloop==0.22.1` block into `.local\reqs\*-win.txt`.
3. Install runtime deps with `pip install --require-hashes -r <filtered-file>`.
4. Install `tzdata` into `backend\.venv` (required on Windows for `zoneinfo`).
5. (Optional, for tests/lint/typecheck) Install `colorama==0.4.6`, then `python -m pip install --require-hashes --no-deps -r <filtered-dev-file>`.
6. Download and verify the four manifest-pinned ONNX models:
   ```powershell
   cd face_service
   .\.venv\Scripts\python.exe download_models.py --models-dir models
   .\.venv\Scripts\python.exe download_models.py --models-dir models --verify-only
   ```

### 4.6 Frontend dependencies
```powershell
cd frontend
npm ci
```

### 4.7 Bootstrap initial organization & administrator account
```powershell
.\backend\.venv\Scripts\python.exe .\.local\scripts\bootstrap_admin.py
```
This idempotently creates:
- Organization slug: `default` (name: `FaceLogix Local`, timezone: `Asia/Kolkata`)
- Default unit: `General` (`department`)
- Default shift: `Standard Shift` (`09:00`–`17:00`, Mon–Fri, 15 min grace)
- Super admin account: `admin@facelogix.local` with a randomly generated password saved to:
  **`D:\Projects\FACE-TRACK\.local\secrets\initial_admin_credentials.txt`**

> Read the password from that file, sign in, and change it immediately under **Profile → Change password**.

---

## 5. Starting and Stopping the Application

### Start all services (loopback only)
```powershell
powershell -ExecutionPolicy Bypass -File .\.local\scripts\start-all.ps1
```

### Stop all services
```powershell
powershell -ExecutionPolicy Bypass -File .\.local\scripts\stop-all.ps1
```

### Database connection details
- **Host:** `127.0.0.1`
- **Port:** `5432`
- **Database:** `facelogix`
- **Application Role:** `facelogix` (password stored in `.local\secrets\pg_app_password.txt` and `backend\.env`)
- **Superuser Role:** `postgres` (password stored in `.local\secrets\pg_superuser_password.txt`)
- **Extensions:** `vector` `0.8.6`, `btree_gist` `1.7`

---

## 6. How to Register an Employee & Test Webcam Attendance

1. Open `https://localhost:5173` and accept the self-signed local certificate warning.
2. Sign in with:
   - **Organization:** `default`
   - **Email:** `admin@facelogix.local`
   - **Password:** value from `.local\secrets\initial_admin_credentials.txt`
3. Change the initial password under **Profile**.
4. **Create a unit & shift (optional):** Default `General` unit and `Standard Shift` (09:00–17:00 Mon–Fri) already exist.
5. **Create an employee:** Go to **Users → Add User** (assign name, external ID, unit, shift, and optional email/password if the employee should also log in to view their own attendance). Note: `UserCreate` uses Pydantic `EmailStr`, which rejects `.local` domains — use a standard domain (e.g., `@company.com` or `@example.com`) when creating new users.
6. **Enroll face (consenting participant):** On the employee row, click **Enroll Face**, allow browser webcam access, capture **3–5 well-lit frontal photos** (only one face in frame), and click **Enroll face**. Raw images are converted to 512-D embeddings and are **not** stored.
7. **Create a kiosk device:** Go to **Devices → Add Device**, name it (e.g., `Front Desk Kiosk`), and copy the one-time **Device ID** and **Device Secret**.
8. **Open the kiosk:** Sign out of the admin session (or open a private/incognito window at `https://localhost:5173/login`), choose the **Device / Kiosk** login tab, and enter the Device ID and Device Secret.
9. **Test check-in / check-out:**
   - Allow webcam access and press **Check in** (then test pressing **Check in** again to verify duplicate prevention).
   - Test **Check out**.
   - Test with an **unenrolled person** (must return unrecognized, never create an employee attendance record).
   - Test **anti-spoofing** by holding a printed photo or phone screen of an enrolled face up to the webcam (must be rejected when `require_liveness=true`, threshold `0.80`).
10. **Verify history & CSV export:** Log back in as admin → **Attendance** (also try **Correct** on an unidentified attempt for manual fallback) and **Reports → Export CSV**.

---

## 7. License Summary (Commercial Use Check)

| Component | Source / Upstream | License | Commercial Use |
| --- | --- | --- | --- |
| FaceLogix application code | `LunarithmAI/FaceLogix` | MIT License | Permitted |
| `MiniFASNetV1SE.onnx` & `MiniFASNetV2.onnx` | `minivision-ai/Silent-Face-Anti-Spoofing` (via `yakhyo/face-anti-spoofing`) | Apache License 2.0 | Permitted (with attribution/NOTICE) |
| `det_10g.onnx` (SCRFD-10G) | InsightFace `buffalo_l` (via `yakhyo/face-reidentification`) | **Non-commercial research only** | **Restricted — requires commercial license from InsightFace** |
| `w600k_r50.onnx` (ArcFace ResNet-50, WebFace600K) | InsightFace `buffalo_l` (via `yakhyo/face-reidentification`) | **Non-commercial research only** | **Restricted — requires commercial license from InsightFace** |
