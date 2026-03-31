# History Parser Tool – Digital Forensics GUI

---

## 🔹 Description

This project implements a **digital forensics tool with a GUI** using **Python** and **PyQt5**.  

The system extracts, analyzes, and visualizes system artifacts such as browser history, unsaved Notepad/Notepad++ data, directory contents, file metadata, running processes, and network activity. It is designed for **digital forensic investigations, incident response, and educational purposes**.

---

## 🔹 Features

- **Browser History Analysis**  
  Extract URLs, titles, timestamps, and visit counts from popular browsers.  

- **Notepad / Notepad++ Data Recovery**  
  Recover unsaved or temporary text data from Windows systems.  

- **Directory Listing & File Analysis**  
  Scan folders recursively and display file attributes, sizes, and metadata.  

- **File Hashing & Integrity Verification**  
  Generate MD5, SHA1, and SHA256 hashes for files.  

- **File Encryption & Decryption**  
  Secure sensitive files using encryption.  

- **Process & Network Monitoring**  
  View running processes and active network connections in real time.  

- **Event Log Access**  
  Analyze Windows Event Logs for suspicious activity.

---

## 🔹 Tech Stack

- **Programming Language:** Python 3.8+  
- **GUI Framework:** PyQt5  
- **Forensics Library:** pytsk3  
- **System Monitoring:** psutil  
- **Cryptography:** cryptography (Fernet)  
- **Database Support:** SQLite (for browser history parsing)  

---

## 🔹 Installation
1. Clone the repository
git clone https://github.com/emantariq-dev/History-Parser-Tool.git
cd History-Parser-Tool
2. Install dependencies
pip install -r requirements.txt
3. Run the application
python your_file_name.py
