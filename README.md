# 🔐 Ethical-Hacking-Projects-03-Website-Dictionary-Attacks-Using-Tor-Browser (CTF Dictionary Attack Tool)

[![Python Version](https://img.shields.io/badge/python-3.7%2B-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey.svg)](https://github.com)

A powerful and user-friendly Python tool for performing **dictionary attacks** on CTF (Capture The Flag) login challenges. This tool automates the process of testing multiple username and password combinations from CSV wordlists.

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
- [Legal Notice](#-legal-notice)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

- 🎯 **Interactive Configuration**: Input target URL and select CSV files via GUI dialog
- 📊 **Real-time Progress Tracking**: Visual progress indicator with percentage and attempt counter
- 🔄 **Automatic Retry Mechanism**: Built-in retry logic for handling network failures
- 🌐 **TOR Browser Support**: Optional SOCKS proxy configuration for anonymity
- 💾 **Automatic Results Saving**: Successful credentials saved to `found_credentials.txt`
- 🎨 **Colorized Output**: Enhanced readability with color-coded console messages
- ⚡ **Configurable Delay**: Adjustable request delay to avoid rate limiting
- 🔍 **Multiple Success Indicators**: Flexible detection of successful login attempts
- 📁 **CSV Wordlist Support**: Easy-to-use CSV format for username and password lists

---

## 📦 Installation

### Prerequisites

- Python 3.7 or higher
- Windows 11 (or Windows 10, Linux, macOS with minor adjustments)

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/ctf-dictionary-attack.git
cd ctf-dictionary-attack
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

**Or install manually:**

```bash
pip install requests colorama urllib3
```

**For TOR Browser support:**

```bash
pip install requests[socks]
```

---

## 🚀 Usage

### Basic Usage

1. **Prepare your wordlists**:
   - Create `Username.csv` with a list of usernames (one per line)
   - Create `Password.csv` with a list of passwords (one per line)
   - Save them in a folder (e.g., `D:\data\`)

2. **Run the script**:

```bash
python ctf_bruteforce.py
```

3. **Follow the prompts**:
   - Enter the target URL (e.g., `http://10.10.10.50:8080/login`)
   - Select `Username.csv` file using the file dialog
   - Select `Password.csv` file using the file dialog
   - Set delay between requests (default: 0.5 seconds)
   - Confirm and start the attack

### Advanced Usage

#### Enable TOR Browser Support

Uncomment lines 33-36 in the script:

```python
session.proxies = {
    'http': 'socks5h://127.0.0.1:9150',
    'https': 'socks5h://127.0.0.1:9150'
}
```

#### Customize Success Indicators

Edit the `success_indicators` list in the `attempt_login()` method (lines 88-95):

```python
success_indicators = [
    'welcome',
    'dashboard',
    'logout',
    'success',
    'flag{',      # Add CTF flag format
    'HTB{',       # HackTheBox flag format
    'correct'
]
```

#### Stop After First Success

Uncomment line 177 in the `start_attack()` method:

```python
# return  # Stop after first successful login
```

---

## ⚙️ Configuration

### File Structure

```
ctf-dictionary-attack/
│
├── ctf_bruteforce.py       # Main script
├── requirements.txt        # Python dependencies
├── README.md              # Documentation
├── LICENSE                # MIT License
│
└── data/
    ├── Username.csv       # Username wordlist
    ├── Password.csv       # Password wordlist
    └── found_credentials.txt  # Results (auto-generated)
```

### CSV File Format

**Username.csv:**
```csv
username
admin
user
root
administrator
guest
```

**Password.csv:**
```csv
password
password123
admin
qwerty
letmein
123456
```

### Target URL Configuration

The tool supports various login endpoints:

- `http://target-ip:port/login`
- `https://example.com/admin/login`
- `http://192.168.1.100/auth`

---

## 🔧 How It Works

### 1. **Dictionary Attack Process**

```
┌─────────────────┐
│  Load Wordlists │
│  (CSV Files)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Generate All    │
│ Combinations    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  For each combo │
│  Try Login      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Check Response  │
│ for Success     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Save Valid      │
│ Credentials     │
└─────────────────┘
```

### 2. **Authentication Flow**

```python
POST /login HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=admin&password=password123
```

### 3. **Success Detection**

The tool checks for:
- ✅ Presence of success keywords (`welcome`, `dashboard`, etc.)
- ✅ Absence of failure keywords (`incorrect`, `invalid`, etc.)
- ✅ HTTP status code 200 without "login" in response
- ✅ Redirect behavior changes

---

## 📊 Example Output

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
[+] File Username: D:\data\Username.csv

[?] Silakan pilih file Password.csv...
[+] File Password: D:\data\Password.csv

[?] Delay antar request (detik) [default: 0.5]: 0.5
[+] Delay: 0.5 detik

============================================================
RINGKASAN KONFIGURASI
============================================================
Target URL    : http://10.10.10.50:8080/login
Username File : D:\data\Username.csv
Password File : D:\data\Password.csv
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

[*] Progress: 20.00% (10000/50000)
[*] Progress: 40.00% (20000/50000)

============================================================
[+] LOGIN BERHASIL!
[+] Username: admin
[+] Password: P@ssw0rd123
============================================================

[+] Hasil disimpan ke found_credentials.txt

============================================================
Serangan Selesai!
============================================================
[*] Total percobaan: 25847
[*] Waktu: 3872.35 detik
[*] Credentials ditemukan: 1

[+] Valid Credentials:
    - admin:P@ssw0rd123
```

---

## 🎓 Attack Types Explained

### Dictionary Attack vs Brute Force

| Aspect | Dictionary Attack (This Tool) | Pure Brute Force |
|--------|-------------------------------|------------------|
| **Method** | Uses predefined wordlists | Generates all possible combinations |
| **Speed** | ⚡ Fast (thousands of attempts) | 🐌 Very slow (trillions of attempts) |
| **Effectiveness** | ✅ Great for weak/common passwords | ✅ Can crack any password (given time) |
| **Time Required** | Minutes to hours | Days to years |
| **Use Case** | CTF challenges, common credentials | Strong random passwords |

### What This Tool Does

This is a **Dictionary Attack + Credential Stuffing** hybrid:

1. **Dictionary Attack**: Uses wordlists from CSV files
2. **Credential Stuffing**: Tests all username:password combinations
3. **NOT Pure Brute Force**: Doesn't generate random character combinations

**Example:**
```
Usernames: [admin, user, root]
Passwords: [password123, admin, qwerty]

Attempts:
1. admin:password123
2. admin:admin
3. admin:qwerty
4. user:password123
5. user:admin
6. user:qwerty
7. root:password123
8. root:admin
9. root:qwerty
```

---

## ⚖️ Legal Notice

### ⚠️ IMPORTANT LEGAL DISCLAIMER

This tool is provided for **EDUCATIONAL PURPOSES ONLY**. 

### ✅ Authorized Use Cases:
- CTF (Capture The Flag) competitions
- Authorized penetration testing with written permission
- Personal lab environments you own
- Educational cybersecurity courses

### ❌ PROHIBITED Uses:
- Unauthorized access to computer systems
- Testing systems without explicit permission
- Any illegal activities
- Violating terms of service

**By using this tool, you agree to:**
- Only use it on systems you own or have written authorization to test
- Accept full responsibility for your actions
- Comply with all applicable local, state, and federal laws

**The author is NOT responsible for any misuse or damage caused by this tool.**

---

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Ideas for Contributions:
- Multi-threading support for faster attacks
- Support for additional authentication methods (JWT, OAuth)
- GUI interface
- Custom wordlist generators
- Integration with popular wordlists (rockyou.txt, SecLists)

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📧 Contact

- **GitHub**: [@yourusername](https://github.com/yourusername)
- **Email**: your.email@example.com

---

## 🙏 Acknowledgments

- Inspired by CTF challenges and ethical hacking practices
- Built for the cybersecurity community
- Thanks to all contributors and testers

---

## 📚 Additional Resources

- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [HackTheBox](https://www.hackthebox.eu/)
- [TryHackMe](https://tryhackme.com/)
- [SecLists Wordlists](https://github.com/danielmiessler/SecLists)

---

<p align="center">
  Made with ❤️ for the Cybersecurity Community
</p>

<p align="center">
  <strong>Happy Hacking! 🎯🔐</strong>
</p>
