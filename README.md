# History Parser Tool – Digital Forensics GUI

**A Python-Based Digital Forensics and System Artifact Analysis Application**

## Project Overview

History Parser Tool is a graphical digital forensics application developed using **Python and PyQt5** to assist with the extraction, examination, and analysis of digital artifacts from Windows systems.

The application brings together multiple forensic and system-analysis capabilities within a centralized graphical interface. It supports the examination of browser history, temporary text data, file metadata, directory contents, running processes, network connections, and Windows Event Logs.

It also provides file integrity verification through cryptographic hashing and file encryption and decryption functionality for handling sensitive data.

The project explores practical applications of **digital forensics, system artifact analysis, incident response, and security investigation**, demonstrating how Python can be used to develop tools that support forensic examination and security analysis.

---

## Key Features

### 1. Browser History Analysis

Extracts and examines browser history artifacts to support the investigation of browsing activity.

- Extract visited URLs and page titles.
- Retrieve browsing timestamps.
- Examine visit counts.
- Support browser history analysis for forensic examination.

### 2. Unsaved Text Data Recovery

Provides functionality for examining temporary and unsaved text data associated with Notepad and Notepad++.

- Identify available temporary text artifacts.
- Examine recoverable unsaved text data.
- Support investigation of potentially relevant text artifacts.

### 3. Directory and File Analysis

Provides directory inspection and file information retrieval for forensic examination.

- Scan directories and their contents recursively.
- Display file names, sizes, and attributes.
- Examine available file metadata.
- Support file-level artifact inspection.

### 4. File Hashing and Integrity Verification

Generates cryptographic hashes to support file identification and integrity checking.

Supported algorithms:

- MD5
- SHA-1
- SHA-256

Hash values can be used to identify files and compare file contents across examination stages.

### 5. File Encryption and Decryption

Provides file encryption and decryption functionality using the Python `cryptography` library.

- Encrypt sensitive files using Fernet symmetric encryption.
- Decrypt files using the corresponding valid key.
- Support protected handling of sensitive file contents.

### 6. Process Monitoring

Provides visibility into running system processes.

- Retrieve running process information.
- Examine process-related details.
- Support identification of potentially suspicious processes during system analysis.

### 7. Network Activity Monitoring

Provides visibility into active network connections.

- Examine active network connections.
- Retrieve connection-related information.
- Support investigation of system network activity.

### 8. Windows Event Log Analysis

Provides access to Windows Event Logs for examining system and security-related events.

- Retrieve available Windows event information.
- Examine recorded system activity.
- Support investigation of potentially suspicious events.

---

## Investigation Capabilities

The application combines several categories of digital artifacts and system information to support different investigation scenarios.

| Investigation Area | Supported Analysis |
|---|---|
| Browser Forensics | URLs, page titles, timestamps, and visit counts |
| Application Artifact Recovery | Temporary and unsaved Notepad / Notepad++ data |
| File System Examination | Directory contents, file attributes, and metadata |
| File Integrity | MD5, SHA-1, and SHA-256 hash generation |
| Data Protection | File encryption and decryption |
| Process Analysis | Running system processes |
| Network Analysis | Active network connections |
| Event Log Analysis | Windows Event Logs |

---

## Application Workflow

The tool provides a centralized graphical interface for examining different categories of system artifacts.

A typical examination workflow involves:

1. **Artifact Selection:** Select the relevant forensic or system-analysis functionality from the GUI.
2. **Artifact Collection:** Retrieve the selected information, such as browser history, file metadata, or process details.
3. **Artifact Examination:** Inspect the extracted information to identify potentially relevant activity.
4. **Integrity Verification:** Generate cryptographic hashes to support file identification and integrity comparisons.
5. **Security Analysis:** Examine process activity, network connections, and Windows Event Logs for potentially suspicious behavior.
6. **Data Protection:** Use the available encryption and decryption functionality when handling sensitive files.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python 3.8+ |
| Graphical User Interface | PyQt5 |
| File System Forensics | pytsk3 |
| System and Process Monitoring | psutil |
| Cryptography | cryptography (Fernet) |
| Database | SQLite |
| Hashing Algorithms | MD5, SHA-1, SHA-256 |
| Operating System Focus | Windows |

---

## Installation and Setup

Follow the steps below to set up the application in a local Python environment.

### Prerequisites

Ensure the following are available:

- Python 3.8 or later.
- pip (Python package manager).
- Git.
- Windows environment for Windows-specific artifact examination and Event Log functionality.

### 1. Clone the Repository

```bash
git clone https://github.com/emantariq-dev/History-Parser-Tool.git
```

### 2. Navigate to the Project Directory

```bash
cd History-Parser-Tool
```

### 3. Create a Virtual Environment

Creating a virtual environment helps isolate the project's Python dependencies.

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

Install the required Python packages:

```bash
pip install -r requirements.txt
```

**Note:** Some dependencies, particularly `pytsk3`, may require additional platform-specific installation steps or compatible build tools.

### 5. Run the Application

Run the Python entry-point file that initializes the PyQt5 application.

```bash
python <application_entry_point>.py
```

Replace `<application_entry_point>.py` with the actual main Python filename in the repository.

---
