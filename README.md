# Backend (Flask + TensorFlow)

## Setup (PowerShell on Windows)

If activation fails with “running scripts is disabled”, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\Activate.ps1
```

Then install deps:

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Run

```powershell
python app.py
```

