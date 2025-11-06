# 🔐 Ethical-Hacking-Projects-03-Website-Dictionary-Attacks-Using-Tor-Browser (CTF Dictionary Attack Tool)

[![Python Version](https://img.shields.io/badge/python-3.7%2B-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey.svg)](https://github.com)

A powerful and user-friendly Python tool for performing **dictionary attacks** on CTF (Capture The Flag) login challenges. This tool features an interactive GUI for selecting wordlist files and automates the process of testing multiple username and password combinations.

> ⚠️ **DISCLAIMER**: This tool is designed exclusively for **educational purposes** and **authorized CTF competitions**. Unauthorized access to computer systems is illegal. Always ensure you have explicit permission before testing any system.

---

## 📋 Table of Contents

- [Features](#-features)
- [Installation](#-installation)
- [Usage](#-usage)
- [Configuration](#-configuration)
- [How It Works](#-how-it-works)
- [Example Output](#-example-output)
- [Attack Types Explained](#-attack-types-explained)
- [Troubleshooting](#-troubleshooting)
- [Legal Notice](#-legal-notice)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

- 🎯 **Interactive Configuration**: Input target URL directly via command line
- 📁 **GUI File Selector**: Easy file browser dialog for selecting CSV wordlists
- 📊 **Real-time Progress Tracking**: Visual progress indicator with percentage and attempt counter
- 🔄 **Automatic Retry Mechanism**: Built-in retry logic for handling network failures
- 🌐 **TOR Browser Support**: Optional SOCKS proxy configuration for anonymity
- 💾 **Automatic Results Saving**: Successful credentials saved to `found_credentials.txt` with timestamps
- 🎨 **Colorized Output**: Enhanced readability with color-coded console messages (powered by Colorama)
- ⚡ **Configurable Delay**: Adjustable request delay to avoid rate limiting and WAF detection
- 🔍 **Multiple Success Indicators**: Flexible detection of successful login attempts
- 📈 **Session Management**: Persistent sessions with automatic retry on connection failures
- ✅ **Input Validation**: URL format validation and file existence checks
- 🛡️ **Error Handling**: Comprehensive error handling for network and file operations

---

## 📦 Installation

### Prerequisites

- Python 3.7 or higher
- Windows 11 (or Windows 10, Linux, macOS)
- Internet connection for installing dependencies

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/ctf-dictionary-attack.git
cd ctf-dictionary-attack
```

### Step 2: Install Dependencies

**Automatic installation:**

```bash
pip install -r requirements.txt
```

**Manual installation:**

```bash
pip install requests colorama urllib3
```

**For TOR Browser support (optional):**

```bash
pip install requests[socks]
```

### Step 3: Verify Installation

```bash
python -c "import requests, colorama; print('Dependencies installed successfully!')"
```

---

## 🚀 Usage

### Quick Start

1. **Prepare your wordlists** in CSV format:
   - `Username.csv` - List of usernames (one per line)
   - `Password.csv` - List of passwords (one per line)

2. **Run the script**:

```bash
python Dictionary-Attacks.py
```

3. **Follow the interactive prompts**:
   - Enter target URL (e.g., `http://10.10.10.50:8080/login`)
   - Select `Username.csv` using the file dialog
   - Select `Password.csv` using the file dialog
   - Set delay between requests (default: 0.5 seconds)
   - Confirm and start the attack

### Step-by-Step Example

```bash
# 1. Start the tool
python Dictionary-Attacks.py

# 2. Enter target URL when prompted
[?] Masukkan URL Target CTF: http://192.168.1.100:8080/login

# 3. GUI dialog will open - select Username.csv
# 4. GUI dialog will open - select Password.csv

# 5. Set delay (or press Enter for default)
[?] Delay antar request (detik) [default: 0.5]: 0.5

# 6. Confirm to start
[?] Lanjutkan serangan? (y/n): y

# 7. Watch the attack progress in real-time
```

### Advanced Usage

#### Enable TOR Browser Support

1. Start TOR Browser
2. Edit the script and uncomment lines 34-37:

```python
session.proxies = {
    'http': 'socks5h://127.0.0.1:9150',
    'https': 'socks5h://127.0.0.1:9150'
}
```

**Note:** Port `9150` is for TOR Browser. If using TOR service directly, use port `9050`.

#### Customize Success Indicators

Edit the `success_indicators` list in `attempt_login()` method (lines 90-97):

```python
success_indicators = [
    'welcome',
    'dashboard',
    'logout',
    'success',
    'flag{',           # Standard CTF flag format
    'HTB{',            # HackTheBox flag format
    'CHTB{',           # CyberApocalypse flag format
    'correct',
    'authenticated'
]
```

#### Stop After First Success

To stop the attack after finding the first valid credential, uncomment line 183:

```python
# Uncomment the line below to stop after first success
return
```

#### Adjust Request Timeout

Edit line 81 in the `attempt_login()` method:

```python
timeout=10,  # Change to desired timeout in seconds
```

---

## ⚙️ Configuration

### File Structure

```
ctf-dictionary-attack/
│
├── Dictionary-Attacks.py          # Main script
├── requirements.txt           # Python dependencies
├── README.md                  # This file
├── LICENSE                    # MIT License
│
├── wordlists/                 # (Create this folder)
│   ├── Username.csv          # Username wordlist
│   └── Password.csv          # Password wordlist
│
└── results/                   # (Auto-generated)
    └── found_credentials.txt # Successful login results
```

### CSV File Format

**Username.csv:**
```csv
username
admin
administrator
root
user
guest
test
```

**Password.csv:**
```csv
password
password123
admin
qwerty
letmein
123456
welcome
P@ssw0rd
```

**Important Notes:**
- First line can be a header (will be automatically skipped)
- One credential per line
- No special formatting required
- Empty lines are automatically ignored
- Whitespace is automatically trimmed

### Target URL Format

The tool supports various login endpoint formats:

✅ **Valid URLs:**
- `http://10.10.10.50:8080/login`
- `https://ctf.example.com/admin/login`
- `http://192.168.1.100/auth`
- `https://example.com:443/api/login`

❌ **Invalid URLs:**
- `10.10.10.50:8080/login` (missing protocol)
- `www.example.com/login` (missing protocol)
- `ftp://example.com/login` (unsupported protocol)

---

## 🔧 How It Works

### 1. Attack Flow Diagram

```
┌─────────────────────┐
│  User Input         │
│  - Target URL       │
│  - CSV Files        │
│  - Delay Setting    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Load CSV Files     │
│  - Parse usernames  │
│  - Parse passwords  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Generate All       │
│  Combinations       │
│  U×P attempts       │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  For Each Combo:    │
│  1. Send POST       │
│  2. Check Response  │
│  3. Apply Delay     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Success Detection  │
│  - Check keywords   │
│  - Check status     │
│  - Analyze response │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Save Results       │
│  - Log credentials  │
│  - Save to file     │
│  - Display stats    │
└─────────────────────┘
```

### 2. HTTP Request Structure

```http
POST /login HTTP/1.1
Host: target-ip:port
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
Content-Type: application/x-www-form-urlencoded

username=admin&password=password123
```

### 3. Success Detection Logic

The tool uses multiple methods to detect successful login:

1. **Keyword Matching**: Searches for success keywords in response
2. **Negative Matching**: Ensures failure keywords are absent
3. **Status Code Check**: Validates HTTP 200 without "login" text
4. **Response Analysis**: Examines response length and structure

### 4. Rate Limiting Protection

- Configurable delay between requests
- Automatic retry on connection failures
- Session persistence to maintain cookies
- User-Agent spoofing to avoid detection

---

## 📊 Example Output

### Successful Attack Scenario

```
╔═══════════════════════════════════════╗
║   CTF Dictionary Attack Tool          ║
║   For Educational Purposes Only       ║
╚═══════════════════════════════════════╝

============================================================
KONFIGURASI SERANGAN
============================================================

[?] Masukkan URL Target CTF: http://10.10.10.50:8080/login
[+] Target URL: http://10.10.10.50:8080/login

[?] Silakan pilih file Username.csv...
[+] File Username: D:\ctf-tools\wordlists\Username.csv

[?] Silakan pilih file Password.csv...
[+] File Password: D:\ctf-tools\wordlists\Password.csv

[?] Delay antar request (detik) [default: 0.5]: 0.5
[+] Delay: 0.5 detik

============================================================
RINGKASAN KONFIGURASI
============================================================
Target URL    : http://10.10.10.50:8080/login
Username File : D:\ctf-tools\wordlists\Username.csv
Password File : D:\ctf-tools\wordlists\Password.csv
Delay         : 0.5 detik
============================================================

[?] Lanjutkan serangan? (y/n): y

[+] Memulai serangan...

============================================================
CTF Dictionary Attack Tool
============================================================

[*] Target URL: http://10.10.10.50:8080/login
[*] Loading credentials...

[+] Berhasil memuat 50 entries dari Username.csv
[+] Berhasil memuat 1000 entries dari Password.csv

[*] Total kombinasi: 50000
[*] Memulai serangan...

[*] Progress: 10.00% (5000/50000)
[*] Progress: 20.00% (10000/50000)
[*] Progress: 30.00% (15000/50000)

============================================================
[+] LOGIN BERHASIL!
[+] Username: admin
[+] Password: P@ssw0rd123
============================================================

[+] Hasil disimpan ke D:\ctf-tools\found_credentials.txt

[*] Progress: 40.00% (20000/50000)
[*] Progress: 50.00% (25000/50000)
...

============================================================
Serangan Selesai!
============================================================
[*] Total percobaan: 50000
[*] Waktu: 7200.45 detik (2 jam)
[*] Credentials ditemukan: 2

[+] Valid Credentials:
    - admin:P@ssw0rd123
    - user:welcome123

[*] Program selesai. Tekan ENTER untuk keluar...
```

### Output File Format

**found_credentials.txt:**
```
Username: admin
Password: P@ssw0rd123
Timestamp: 2025-11-06 14:32:15
Target: http://10.10.10.50:8080/login
----------------------------------------
Username: user
Password: welcome123
Timestamp: 2025-11-06 15:45:22
Target: http://10.10.10.50:8080/login
----------------------------------------
```

---

## 🎓 Attack Types Explained

### Understanding Dictionary Attack

This tool performs a **Dictionary Attack** combined with **Credential Stuffing**.

#### What is Dictionary Attack?

A dictionary attack uses a **pre-compiled list** of potential passwords (wordlist) rather than generating every possible combination.

**Key Characteristics:**
- ✅ Uses existing wordlists (CSV files)
- ✅ Fast execution (thousands vs. trillions of attempts)
- ✅ Effective against weak/common passwords
- ✅ Perfect for CTF challenges
- ❌ Won't crack strong random passwords not in wordlist

#### Dictionary Attack vs. Brute Force

| Aspect | Dictionary Attack (This Tool) | Pure Brute Force |
|--------|-------------------------------|------------------|
| **Method** | Uses predefined wordlists | Generates all possible combinations |
| **Speed** | ⚡ Fast (hours) | 🐌 Very slow (years) |
| **Password Coverage** | Common/weak passwords | All possible passwords |
| **Wordlist Required** | ✅ Yes (CSV files) | ❌ No |
| **Time Estimate** | Minutes to hours | Days to centuries |
| **Success Rate (CTF)** | 🎯 High (90%+) | 🎯 Guaranteed (but impractical) |
| **Use Case** | CTF, pentest, security audit | Forensics, password recovery |
| **Example** | Try 10,000 common passwords | Try all 62^8 combinations |

### Real-World Example

**Dictionary Attack (This Tool):**
```
Attempts: password, admin, qwerty, 123456, welcome
Total: 5 attempts in 2.5 seconds
Result: Found password "admin" ✅
```

**Brute Force:**
```
Attempts: a, b, c, d, ..., zzzzzzzz
Total: 62^8 = 218,340,105,584,896 attempts
Time: ~6,900 years at 1000 attempts/second
Result: Eventually finds "admin" ⏳
```

### What This Tool Actually Does

1. **Reads Wordlists**: Loads usernames and passwords from CSV files
2. **Creates Combinations**: Generates all username:password pairs
3. **Tests Combinations**: Sends HTTP POST requests for each pair
4. **Detects Success**: Analyzes responses for login success indicators
5. **Saves Results**: Logs all valid credentials found

**Attack Formula:**
```
Total Attempts = Number of Usernames × Number of Passwords

Example:
50 usernames × 1000 passwords = 50,000 total login attempts
At 0.5 second delay = ~7 hours to complete
```

---

## 🔍 Troubleshooting

### Common Issues and Solutions

#### 1. "Module not found" Error

**Problem:**
```
ModuleNotFoundError: No module named 'requests'
```

**Solution:**
```bash
pip install requests colorama urllib3
```

#### 2. File Dialog Not Opening

**Problem:** GUI dialog doesn't appear on Linux/macOS

**Solution:**
Install tkinter:
```bash
# Ubuntu/Debian
sudo apt-get install python3-tk

# macOS
brew install python-tk

# Fedora
sudo dnf install python3-tkinter
```

#### 3. Connection Timeout

**Problem:**
```
[!] Error koneksi: Connection timeout
```

**Solution:**
- Check if target URL is reachable
- Increase timeout value in line 81
- Verify firewall/network settings
- Try using TOR if target is blocking your IP

#### 4. No Credentials Found

**Problem:** Attack completes but finds nothing

**Solution:**
1. Verify wordlists contain correct credentials
2. Check success indicators match target response
3. Use browser Developer Tools to inspect actual login response
4. Adjust `success_indicators` and `fail_indicators`

#### 5. Rate Limiting / IP Blocked

**Problem:**
```
HTTP 429 Too Many Requests
```

**Solution:**
- Increase delay between requests
- Enable TOR Browser support
- Use rotating proxies
- Contact CTF organizers (if legitimate competition)

#### 6. GUI Dialog Opens Behind Windows

**Problem:** File dialog appears but isn't visible

**Solution:**
- Check taskbar for hidden windows
- Script uses `topmost=True` to prevent this
- Alt+Tab to find the dialog window

---

## ⚖️ Legal Notice

### ⚠️ CRITICAL LEGAL DISCLAIMER

**READ THIS CAREFULLY BEFORE USING THIS TOOL**

This tool is provided for **EDUCATIONAL PURPOSES AND AUTHORIZED SECURITY TESTING ONLY**.

### ✅ Authorized Use Cases:

- **CTF Competitions**: Official Capture The Flag events (HackTheBox, TryHackMe, etc.)
- **Authorized Penetration Testing**: With written permission from system owner
- **Personal Lab Environments**: Systems you own and control
- **Educational Courses**: Cybersecurity training with proper authorization
- **Security Research**: In controlled, legal environments

### ❌ STRICTLY PROHIBITED Uses:

- ⛔ Unauthorized access to computer systems
- ⛔ Testing systems without explicit written permission
- ⛔ Any illegal activities or criminal intent
- ⛔ Violating terms of service agreements
- ⛔ Accessing others' accounts without consent
- ⛔ Corporate espionage or competitive intelligence gathering
- ⛔ Disrupting services or causing damage

### 📜 Legal Compliance

**By using this tool, you explicitly agree to:**

1. Only use it on systems you **OWN** or have **WRITTEN AUTHORIZATION** to test
2. Accept **FULL RESPONSIBILITY** for your actions
3. Comply with **ALL** applicable local, state, federal, and international laws
4. Not hold the author liable for any misuse or damage
5. Cease use immediately if you do not agree to these terms

### ⚠️ Potential Legal Consequences

Unauthorized use may violate:
- Computer Fraud and Abuse Act (CFAA) - USA
- Computer Misuse Act - UK
- Cybercrime laws in your jurisdiction

**Penalties may include:**
- Criminal prosecution
- Heavy fines (up to $250,000+)
- Imprisonment (up to 20 years)
- Civil lawsuits
- Permanent criminal record

### 🛡️ Author Disclaimer

**THE AUTHOR IS NOT RESPONSIBLE FOR:**
- Any misuse of this tool
- Damage caused by improper use
- Legal consequences of unauthorized testing
- Loss of data or system availability
- Any illegal activities performed with this tool

**This tool is provided "AS IS" without warranty of any kind.**

### 📞 Ethical Use

If you're unsure whether you have permission to test a system:
1. **ASK FIRST** - Always get written permission
2. **DOCUMENT** - Keep records of authorization
3. **REPORT** - Disclose findings responsibly
4. **RESPECT** - Honor scope and boundaries

**When in doubt, DON'T test it.**

---

## 🤝 Contributing

Contributions are welcome! Help make this tool better for the cybersecurity community.

### How to Contribute

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. **Commit your changes**
   ```bash
   git commit -m 'Add some AmazingFeature'
   ```
4. **Push to the branch**
   ```bash
   git push origin feature/AmazingFeature
   ```
5. **Open a Pull Request**

### Ideas for Contributions

- 🔥 **Multi-threading support** for faster attacks
- 🌐 **Additional authentication methods** (JWT, OAuth, API keys)
- 🖥️ **GUI interface** using tkinter or PyQt
- 📝 **Custom wordlist generators** with mutation rules
- 🔄 **Proxy rotation** support
- 📊 **Statistics and reporting** features
- 🎯 **Target fingerprinting** to detect login page type
- 💾 **Database support** for storing results
- 🔐 **CAPTCHA bypass** integration (for authorized testing)
- 📱 **API endpoint testing** module

### Code Style Guidelines

- Follow PEP 8 style guide
- Add docstrings to all functions
- Include comments for complex logic
- Update README.md if adding features
- Test thoroughly before submitting PR

---

## 📝 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

### MIT License Summary

```
Copyright (c) 2025 [Your Name]

Permission is hereby granted, free of charge, to use, copy, modify,
merge, publish, distribute, sublicense, and/or sell copies of the
Software, subject to the following conditions:

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.
```

---

## 📧 Contact & Support

- **GitHub**: [@Bahruprojects](https://github.com/Bahruprojects)
- **Email**: Rahmikalfin@gmail.com

### Getting Help

1. **Check documentation** in this README
2. **Review troubleshooting** section above
3. **Search existing issues** on GitHub
4. **Open a new issue** with detailed information

---

## 🙏 Acknowledgments

- Inspired by **CTF challenges** and ethical hacking practices
- Built for the **cybersecurity education community**
- Thanks to all **contributors** and **testers**
- Powered by **Python** and open-source libraries

### Dependencies

- [Requests](https://docs.python-requests.org/) - HTTP library
- [Colorama](https://github.com/tartley/colorama) - Terminal colors
- [urllib3](https://urllib3.readthedocs.io/) - HTTP client
- [tkinter](https://docs.python.org/3/library/tkinter.html) - GUI toolkit

---

## 📚 Additional Resources

### Learning Resources
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [HackTheBox Academy](https://academy.hackthebox.com/)
- [TryHackMe](https://tryhackme.com/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)

### Wordlists
- [SecLists](https://github.com/danielmiessler/SecLists) - Comprehensive wordlists
- [RockYou](https://github.com/brannondorsey/naive-hashcat/releases/tag/data) - Popular password list
- [FuzzDB](https://github.com/fuzzdb-project/fuzzdb) - Attack patterns

### CTF Platforms
- [HackTheBox](https://www.hackthebox.eu/) - Penetration testing labs
- [TryHackMe](https://tryhackme.com/) - Cybersecurity training
- [PicoCTF](https://picoctf.org/) - Beginner-friendly CTF
- [OverTheWire](https://overthewire.org/) - War games

---

## 📈 Changelog

### Version 2.0.0 (Current)
- ✨ Added interactive GUI file selector
- ✨ URL input validation
- ✨ Configurable delay setting
- ✨ Improved error handling
- ✨ Enhanced progress tracking
- ✨ Automatic result timestamping

### Version 1.0.0
- 🎉 Initial release
- ✅ Basic dictionary attack functionality
- ✅ CSV wordlist support
- ✅ Colorized output

---

## ⭐ Star History

If you find this tool helpful, please consider giving it a star! ⭐

It helps the project gain visibility and motivates continued development.

---

<p align="center">
  <strong>Made with ❤️ for the Cybersecurity Community</strong>
</p>

<p align="center">
  <strong>🎯 Happy Ethical Hacking! 🔐</strong>
</p>

<p align="center">
  <sub>Remember: With great power comes great responsibility.</sub>
</p>
