# 🔐 Web Application VAPT Guide

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Last Commit](https://img.shields.io/github/last-commit/Satya-dvv/webapp-vapt-guide)
![Issues](https://img.shields.io/github/issues/Satya-dvv/webapp-vapt-guide)
![GitHub Stars](https://img.shields.io/github/stars/Satya-dvv/webapp-vapt-guide?style=social)
[![Documentation](https://img.shields.io/badge/docs-GitHub%20Pages-blue)](https://satya-dvv.github.io/webapp-vapt-guide/)

> **Created by Satya-dvv** — A curated learning resource for web application security testing (ethical use only)

## 📖 About This Project

Welcome to the **Web Application VAPT (Vulnerability Assessment and Penetration Testing) Guide**! This repository is a comprehensive, production-ready resource designed for security enthusiasts, ethical hackers, and professionals looking to master web application security testing.

Whether you're a beginner taking your first steps into cybersecurity, a professional honing your skills, or someone making a career change into infosec, this guide provides structured, hands-on learning paths with real-world examples.

**📚 [View Full Documentation Site →](https://satya-dvv.github.io/webapp-vapt-guide/)**

### 🎯 What Makes This Different?

- **OWASP-Focused**: All modules mapped to OWASP Top 10 and beyond
- **Practical Examples**: Real Burp Suite requests, responses, and payloads
- **Beginner-Friendly**: Clear explanations without jargon overload
- **Report Templates**: Professional vulnerability report examples ready to use
- **Practice Labs**: Guided exercises with DVWA, Juice Shop, and more
- **Ethical Framework**: Strong emphasis on legal and responsible testing

### 👥 Who Is This For?

- **Beginners**: New to web security? Start with our learning path
- **Students**: Preparing for certifications (CEH, OSCP, eWPT)
- **Professionals**: Brushing up on specific vulnerability classes
- **Career Changers**: Transitioning into cybersecurity from other fields
- **Bug Bounty Hunters**: Quick reference for common vulnerability patterns

## 📚 Table of Contents

### Core Documentation

- [Getting Started](getting-started.md) - Setup your lab environment
- [Learning Path](learning-path.md) - Structured 2-week study plan
- [Contributing Guidelines](CONTRIBUTING.md) - How to contribute
- [Code of Conduct](CODE_OF_CONDUCT.md) - Community standards
- [Security Policy](SECURITY.md) - Responsible disclosure
- [Disclaimer](DISCLAIMER.md) - Legal and ethical guidance

### 🎓 Vulnerability Modules

Each module contains detailed explanations, Burp Suite examples, payloads, reproduction steps, and remediation guidance:

1. **[XSS (Cross-Site Scripting)](modules/xss/)** - Reflected, Stored, DOM-based
2. **[SQL Injection](modules/sqli/)** - Classic, Blind, Error-based, Time-based
3. **[CSRF (Cross-Site Request Forgery)](modules/csrf/)** - Token bypass, SameSite issues
4. **[IDOR (Insecure Direct Object Reference)](modules/idor/)** - BOLA, authorization flaws
5. **[Authentication Bypass](modules/auth-bypass/)** - Brute force, session issues
6. **[File Upload Vulnerabilities](modules/file-upload/)** - RCE via uploads
7. **[SSRF (Server-Side Request Forgery)](modules/ssrf/)** - Internal network exploitation
8. **[Command Injection](modules/rce-command-injection/)** - OS command execution
9. **[Insecure Deserialization](modules/insecure-deserialization/)** - Object injection
10. **[Security Misconfiguration](modules/security-misconfig/)** - Common misconfigurations
11. **[Sensitive Data Exposure](modules/sensitive-data-exposure/)** - Crypto failures
12. **[Business Logic Flaws](modules/business-logic-flaws/)** - Application-specific issues

### 📝 Reports & Templates

- [Vulnerability Report Template](reports/vuln-report-template.md) - Professional format
- [Example Report: XSS](reports/vuln-report-example.md) - Fully worked example
- [CVSS Scoring Guide](reports/cvss-guide.md) - Severity assessment

### 🧪 Practice Labs

- [Lab Setup Guide](labs/README.md) - Docker configurations
- [DVWA Exercises](labs/dvwa.md) - Damn Vulnerable Web Application
- [OWASP Juice Shop Tasks](labs/juice-shop.md) - Modern vulnerable app
- [PortSwigger Academy Labs](labs/portswigger.md) - Web Security Academy
- [WebGoat Lessons](labs/webgoat.md) - Interactive security lessons

### 🔧 Tools & References

- [Burp Suite Cheatsheet](cheatsheets/burp-suite.md) - Features and shortcuts
- [Payloads Collection](cheatsheets/payloads.md) - Common attack strings
- [HTTP Headers Reference](cheatsheets/http-headers.md) - Security headers
- [Regex Patterns](cheatsheets/regex.md) - Useful patterns for testing

## 🚀 Quick Start

### Prerequisites

- Basic understanding of HTTP/HTTPS protocols
- Familiarity with web browsers and developer tools
- Burp Suite Community Edition (free) or Professional
- Docker (optional, for practice labs)

### 5-Minute Setup

1. **Clone this repository**:
   ```bash
   git clone https://github.com/Satya-dvv/webapp-vapt-guide.git
   cd webapp-vapt-guide
   ```

2. **Set up a practice lab**:
   ```bash
   # Start OWASP Juice Shop
   docker run -p 3000:3000 bkimminich/juice-shop
   # Or DVWA
   docker run -p 80:80 vulnerables/web-dvwa
   ```

3. **Configure Burp Suite**:
   - Download from [PortSwigger](https://portswigger.net/burp/communitydownload)
   - Set browser proxy to 127.0.0.1:8080
   - Import Burp's CA certificate

4. **Start Learning**:
   - Follow the [Learning Path](learning-path.md) for structured progression
   - Or dive into any [module](modules/) that interests you

## 🎯 Learning Path

New to web security testing? Follow our **[2-Week Learning Path](learning-path.md)** designed to take you from zero to confident:

- **Week 1**: Foundations (HTTP, XSS, SQLi, CSRF)
- **Week 2**: Advanced topics (SSRF, Deserialization, Business Logic)

Each day includes theory, hands-on labs, and self-assessment questions.

## ⚖️ Ethical & Legal Notice

**⚠️ IMPORTANT DISCLAIMER**

This repository is for **educational purposes only**. All techniques, tools, and methodologies described here must be used:

- ✅ **Only on systems you own or have explicit written permission to test**
- ✅ **In authorized penetration testing engagements**
- ✅ **On designated practice labs and CTF environments**
- ❌ **Never on production systems without proper authorization**
- ❌ **Never for malicious purposes or personal gain**

**Unauthorized access to computer systems is illegal.** Violating this can result in criminal prosecution under laws like:

- Computer Fraud and Abuse Act (CFAA) - United States
- Computer Misuse Act - United Kingdom
- Similar legislation in other countries

By using this repository, you agree to use the knowledge responsibly and ethically.

➡️ Read our full [DISCLAIMER](DISCLAIMER.md) and [Security Policy](SECURITY.md)

## 🤝 Contributing

We welcome contributions from the security community! Whether you want to:

- Add new vulnerability modules
- Improve existing documentation
- Submit better payloads or techniques
- Fix typos or errors
- Share your own lab scenarios

Please read our [Contributing Guidelines](CONTRIBUTING.md) and follow our [Code of Conduct](CODE_OF_CONDUCT.md).

### Quick Contribution Steps:

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/new-module`)
3. Make your changes with clear commit messages
4. Submit a pull request with a detailed description

## 📫 Contact & Support

- **Issues**: Found a bug or have a suggestion? [Open an issue](https://github.com/Satya-dvv/webapp-vapt-guide/issues)
- **Discussions**: Join our [GitHub Discussions](https://github.com/Satya-dvv/webapp-vapt-guide/discussions)
- **Security**: For security concerns, see [SECURITY.md](SECURITY.md)

## 🌟 Show Your Support

If you find this repository helpful:

- ⭐ Star this repository
- 🔄 Share it with others learning security
- 🐛 Report bugs or suggest improvements
- 📝 Contribute new content

## 📜 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

Free to use for educational and commercial purposes with attribution.

## 🙏 Acknowledgments

- **OWASP** - For comprehensive web security resources
- **PortSwigger** - For Burp Suite and Web Security Academy
- **Community Contributors** - For sharing knowledge and improvements
- **Practice Lab Maintainers** - DVWA, Juice Shop, WebGoat teams

## 📊 Repository Stats

![GitHub contributors](https://img.shields.io/github/contributors/Satya-dvv/webapp-vapt-guide)
![GitHub forks](https://img.shields.io/github/forks/Satya-dvv/webapp-vapt-guide)
![GitHub watchers](https://img.shields.io/github/watchers/Satya-dvv/webapp-vapt-guide)

---

**Remember**: With great power comes great responsibility. Use these skills to make the internet safer, not to cause harm.

Happy ethical hacking! 🔐

---

Last updated: October 2025
