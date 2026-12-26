# ⚛️ QSC Defence System
## Quantum-Inspired Secure Communication — Flask Demonstration

A Flask web application that demonstrates role-based messaging, a software simulation of the BB84 quantum key distribution concept, Fernet-based message encryption, SQLite storage, audit logging, and a simulated threat-monitoring page.

> **Important:** This is an educational prototype. It does not implement real quantum communication and must not be used for real, military, classified, or sensitive information.

## Features

- **Role-based login:** Administrator, Commander, Field Officer, and Security Analyst demo roles.
- **Message workflow:** Send messages to another registered demo user and view received messages in an inbox.
- **BB84-inspired key generation:** Simulates random bit and basis selection in software.
- **Message encryption:** Derives a Fernet key from the simulated key using SHA-256.
- **SQLite database:** Stores users, messages, threat entries, and audit logs.
- **Audit log:** Records selected login and messaging actions.
- **Threat-monitoring demo:** Displays randomly generated example threat events; it is not a real intrusion-detection system.

## Technology Stack

| Area | Technology |
|---|---|
| Backend | Python, Flask |
| Database | SQLite |
| Encryption | Python Cryptography (Fernet) |
| Key-generation demonstration | BB84-inspired software simulation |
| Frontend | HTML, CSS, JavaScript, Jinja templates |

## How the Application Is Organized

```text
HAL2/
├── app.py                 # Flask routes, sessions, database setup
├── bb84.py                # BB84-inspired key-generation simulation
├── encryption.py          # Fernet encryption/decryption helpers
├── threat_detection.py    # Simulated threat-event generator
├── audit.py               # Audit-log database helper
├── add_column.py          # Adds decrypt_attempts to an existing messages table
├── requirements.txt       # Python dependencies
├── templates/             # HTML pages rendered by Flask
│   ├── login.html
│   ├── dashboard.html
│   ├── sender.html
│   ├── receiver.html
│   ├── decrypt.html
│   ├── threats.html
│   └── logs.html
└── static/
    ├── style.css
    └── script.js
```

## Application Flow

```mermaid
flowchart TD
    A[User in browser] --> B[Flask application]
    B --> C[Login and role session]
    C --> D[Send message]
    D --> E[BB84-inspired key simulation]
    E --> F[Derive Fernet key]
    F --> G[Encrypt message]
    G --> H[(SQLite database)]
    H --> I[Recipient inbox]
    I --> J[Decrypt message]
    B --> K[Audit log]
    B --> L[Simulated threat monitor]
    K --> H
    L --> H
```

## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/suhanihunusnale-hub/HAL2.git
cd HAL2
```

### 2. Create and activate a virtual environment

**Windows**
```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Initialize the database

Run the application once so that its database tables are created:

```bash
python app.py
``

Stop the server with `Ctrl+C`, then run the database-column migration:

```bash
python add_column.py
``

### 5. Start the application

```bash
python app.py
``

Open **http://127.0.0.1:5000** in your browser.

The application creates demonstration accounts in the database during initialization. The current source code contains demo credentials; replace them before sharing a live deployment and never reuse real passwords.

## Security Notes and Limitations

This project is for learning and demonstration only.

- BB84 is simulated with ordinary Python randomness; no quantum hardware or quantum channel is involved.
- The generated simulated key is used as input to a conventional Fernet encryption key derivation process.
- Demo passwords are currently stored and checked as plaintext.
- The Flask secret key is hard-coded in the source.
- The current application runs with Flask debug mode enabled.
- The threat-monitoring module generates sample events randomly; it does not inspect real network traffic or detect actual attacks.
- The current database design stores message and key-related data for demonstration, so it should not be treated as secure production storage.

A production system would require, at minimum, password hashing, environment-based secret management, secure session configuration, authorization checks on every message operation, robust key management, database migrations, and independent security review.

## Learning Objectives

- Understand the high-level idea of BB84 basis matching.
- Explore how a simulated key can be used with conventional symmetric encryption.
- Practice Flask routing, sessions, HTML templates, and SQLite operations.
- Understand basic audit logging and the difference between a simulated alert and real threat detection.

## Developer

**Suhani Hunusnale**  
B.Tech, Computer Science and Engineering — Data Science  
[GitHub Profile](https://github.com/suhanihunusnale-hub)
