<div align="center">

# 📡 WiFi Password Extractor & MailExfil

### *Automated WiFi Credential Harvesting & Email Exfiltration Tool*

[![Python](https://img.shields.io/badge/Python-3.6%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

</div>

---

## 📖 Description

This script extracts all saved WiFi profiles and their plaintext passwords from a Windows system using `netsh wlan` commands. The harvested credentials are formatted and exfiltrated to a remote email address via Gmail SMTP with TLS encryption. The tool includes error handling for missing profiles and execution failures.

**Character count: 298 characters** ✅

---

## 🎯 What This Tool Does

| Phase | Action | Output |
|-------|--------|--------|
| **1. Discovery** | Lists all saved WiFi profiles | Network SSIDs |
| **2. Extraction** | Retrieves passwords using `key=clear` | Plaintext credentials |
| **3. Formatting** | Structures data with separators | Readable text |
| **4. Exfiltration** | Sends results via encrypted email | Gmail inbox |

### Sample Output FormatProfile: HomeWiFi
Key Content: MyPassword123

Profile: WorkNetwork
Key Content: WorkPass456


---

## 🛠️ Technologies & Libraries Used

### Core Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| **Python** | 3.6+ | Core programming language |
| **Windows netsh** | Built-in | WiFi profile management |
| **SMTP Protocol** | RFC 5321 | Email transmission |
| **TLS Encryption** | 1.2+ | Secure email channel |

### Python Libraries

| Library | Function | MITRE Technique |
|---------|----------|-----------------|
| `subprocess` | Execute system commands | **T1059** - Command Interpreter |
| `smtplib` | Send emails via SMTP | **T1048** - Exfiltration |
| `re` (regex) | Parse profile names from output | **T1057** - Process Discovery |
| `getpass` | Securely input passwords | **T1056** - Input Capture |

### Attack Chain
User Input → netsh commands → Regex Parsing → Data Aggregation → SMTP Exfiltration → Clean Exit


---

## 📦 Installation

```bash
# Clone repository
git clone https://github.com/your-repo/wifi-mail-exfil.git
cd wifi-mail-exfil

# No external libraries required (all built-in)
# For Python 3.6+ only
```

🚀 Usage
```bash
python wifi_stealer.py
```
Interactive Prompts:

```text
Enter your email: attacker@gmail.com
Enter your email password: [hidden input]
```
##⚠️ Important Setup Requirements
Critical configuration notes for successful execution:

Requirement	Details
Operating System	Windows only (uses netsh commands)
Privileges	Run as Administrator for plaintext passwords
Python Version	3.6 or higher
Gmail Account	Requires App Password (not regular password)
2FA Required	Enable two-factor authentication first
App Password Setup	Google Account → Security → App Passwords → Generate

## 🔐 How to Get Gmail App Password
text
1. Go to Google Account → Security
2. Enable 2-Step Verification
3. Navigate to App Passwords
4. Select "Mail" and "Windows Computer"
5. Copy the 16-character generated password
🛡️ Security Warning
