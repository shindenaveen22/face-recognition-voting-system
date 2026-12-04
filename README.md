# VoterP

VoterP is a Flask-based smart e-voting demonstration that combines webcam facial verification, head-movement liveness checks, and a local blockchain-style vote ledger.

> This project is intended for learning and demonstration. It is not hardened for a real public election and should not be used where cryptographic, privacy, audit, or regulatory requirements apply.

## Features

- Facial identity verification using OpenCV YuNet and SFace ONNX models
- Head-tilt liveness check
- Duplicate voter ID and duplicate face detection
- Candidate management
- Immutable-style SHA-256 blockchain ledger
- Persistent blockchain and candidate JSON data
- Live election results dashboard
- Downloadable PDF election report
- Responsive dark-themed interface

## Technology

- Python and Flask
- OpenCV
- NumPy
- ReportLab
- HTML, CSS, and JavaScript
- Chart.js
- SweetAlert2

## Project Structure

```text
VOTERP/
|-- app.py                    # Flask application and routes
|-- blockchain.py             # Block and blockchain implementation
|-- blockchain_data.json      # Stored blockchain data
|-- face_auth.py              # Face detection and liveness logic
|-- requirements.txt          # Python dependencies
|-- models/
|   |-- face_detection_yunet.onnx
|   |-- face_recognition_sface.onnx
|   `-- haarcascade_frontalface_default.xml
|-- static/
|   |-- css/style.css
|   `-- js/
`-- templates/
    |-- layout.html
    |-- index.html
    |-- login.html
    |-- vote.html
    |-- success.html
    |-- admin_login.html
    `-- dashboard.html
```

## Prerequisites

- Windows 10 or 11
- Python 3.10 or newer
- A webcam
- Google Chrome or Microsoft Edge
- Internet access for the frontend CDN assets

## Installation

Open PowerShell in the project directory:

```powershell
cd "C:\Users\sindh\project (2)\Desktop\most important JS\MY PROJECTS\VOTERP"
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell blocks the virtual environment activation script, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

## Run the Application

```powershell
python app.py
```

Open `http://127.0.0.1:5000` in the browser and allow webcam access when prompted.

## How to Use

### Add Candidates

1. Open `http://127.0.0.1:5000/admin_login`.
2. Enter the admin PIN: `1234`.
3. Open **Add Candidate** on the dashboard.
4. Enter the candidate name and optional party name.

### Cast a Vote

1. Open the application home page.
2. Select **Enter Voting Portal**.
3. Enter a unique voter ID.
4. Allow webcam access and follow the face-position instructions.
5. Tilt your head when prompted for the liveness check.
6. Select a candidate and cast the vote.

### View or Reset the Election

- View live results at `http://127.0.0.1:5000/dashboard` after admin authentication.
- Download the PDF report from the dashboard.
- Reset the blockchain and candidate data using the **Reset Election** button.

Resetting an election permanently removes `candidates.json` and resets `blockchain_data.json`.

## Admin Configuration

The default admin PIN is defined in `app.py`:

```python
ADMIN_PIN = "1234"
```

Change this value before running the application. It is a demo credential and is not suitable for production authentication.

## Data and Security Notes

- Votes are stored locally in `blockchain_data.json`.
- Candidate data is stored in `candidates.json`.
- Face templates are kept in memory while the server is running.
- Restarting the server reloads votes from the blockchain file but does not restore in-memory face templates.
- The Flask secret key is generated at every process start.
- Debug mode is enabled in `app.py` and should be disabled for deployment.
- No database, HTTPS configuration, server-side user authentication, or cryptographic production key management is included.

## Troubleshooting

### Webcam does not open

- Allow camera permissions in the browser.
- Close applications that may already be using the webcam.
- Run the site through `127.0.0.1`; browser camera access can be restricted on remote HTTP pages.

### Face models do not load

Confirm that these files exist under `models/`:

- `face_detection_yunet.onnx`
- `face_recognition_sface.onnx`
- `haarcascade_frontalface_default.xml`

### Port 5000 is already in use

Stop the existing process or change the port near the end of `app.py`:

```python
app.run(debug=True, port=5001)
```

### Dependencies fail to install

Upgrade Python and pip, then try a clean virtual environment:

```powershell
py -3 -m pip install --upgrade pip
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## License

No license is currently specified. Add a `LICENSE` file before other users or organizations rely on or redistribute this project.
