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
4. **[IDOR (Insecure Direct Object Reference)](modules/idor/)** - Access control flaws
5. **[Authentication Flaws](modules/auth/)** - Session management, password issues
6. **[XXE (XML External Entity)](modules/xxe/)** - XML injection vulnerabilities
7. **[SSRF (Server-Side Request Forgery)](modules/ssrf/)** - Internal network access
8. **[File Upload Vulnerabilities](modules/file-upload/)** - Malicious file handling
9. **[Command Injection](modules/command-injection/)** - OS command execution
10. **[Business Logic Flaws](modules/business-logic/)** - Application workflow issues

### 📝 Reports & Templates

- [Vulnerability Report Template](https://satya-dvv.github.io/webapp-vapt-guide/reports/vuln-report-template) - Professional format
- [Example Report: XSS](https://satya-dvv.github.io/webapp-vapt-guide/reports/vuln-report-example) - Fully worked example
- [CVSS Scoring Guide](https://satya-dvv.github.io/webapp-vapt-guide/reports/cvss-guide) - Severity assessment

### 🧪 Practice Labs

- [Lab Setup Guide](labs/setup.md) - Environment configuration
- [DVWA Exercises](labs/dvwa/) - Damn Vulnerable Web Application
- [Juice Shop Challenges](labs/juice-shop/) - OWASP Juice Shop
- [Custom Scenarios](labs/custom/) - Targeted practice exercises

## 🚀 Quick Start

### Prerequisites

- Basic understanding of web technologies (HTTP, HTML, JavaScript)
- Familiarity with Linux command line
- [Burp Suite Community Edition](https://portswigger.net/burp/communitydownload)
- A vulnerable lab environment (DVWA, Juice Shop, or WebGoat)

### Getting Started in 3 Steps

1. **Clone this repository**
   ```bash
   git clone https://github.com/Satya-dvv/webapp-vapt-guide.git
   cd webapp-vapt-guide
   ```

2. **Set up your lab environment**
   - Follow [Getting Started Guide](getting-started.md)
   - Install necessary tools (Burp Suite, Firefox, etc.)
   - Deploy a vulnerable application

3. **Start learning**
   - Choose a vulnerability module
   - Follow the detailed walkthrough
   - Practice in your lab environment
   - Document your findings

## 📖 Recommended Learning Path

Follow this structured 2-week plan (adjust pace as needed):

### Week 1: Foundations

- **Day 1-2**: Environment setup + XSS basics
- **Day 3-4**: SQL Injection fundamentals
- **Day 5-6**: CSRF and session management
- **Day 7**: Practice lab exercises + review

### Week 2: Advanced Topics

- **Day 8-9**: IDOR and authentication flaws
- **Day 10-11**: XXE and SSRF
- **Day 12-13**: File upload and command injection
- **Day 14**: Report writing + portfolio project

📋 [View Full Learning Path →](learning-path.md)

## 🔧 Tools & Resources

### Essential Tools

- **Burp Suite** - Primary web proxy and testing tool
- **OWASP ZAP** - Alternative security testing tool
- **Firefox Developer Edition** - Recommended browser
- **Postman** - API testing
- **curl/wget** - Command-line HTTP clients

### Recommended Extensions

- FoxyProxy - Proxy management
- Wappalyzer - Technology identification
- Cookie-Editor - Session manipulation
- Hack-Tools - Built-in security utilities

## 🛡️ Legal & Ethical Guidelines

⚠️ **IMPORTANT: Legal Notice**

**Only test on systems you own or have explicit written permission to test.**

Unauthorized access to computer systems is illegal. Violating this can result in criminal prosecution under laws like:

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
