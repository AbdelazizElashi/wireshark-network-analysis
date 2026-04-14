# 🔐 Wireshark Network Traffic Analysis Project

## 📌 Overview
This project demonstrates practical network traffic analysis using Wireshark. It focuses on identifying insecure communication and understanding how different protocols behave in real-world scenarios.

---

## 🎯 Objectives
- Analyze HTTP, DNS, and ICMP traffic
- Understand differences between HTTP and HTTPS
- Demonstrate credential exposure over unencrypted communication

---

## 🛠 Tools Used
- Wireshark
- Google Chrome

---

## 🔍 Key Analysis

### 🔸 HTTP Analysis
Captured HTTP traffic showing GET requests and visible data such as hostnames and user-agent.

### 🔸 Credential Exposure
Simulated sending credentials over HTTP and observed username and password in plaintext.

### 🔸 DNS Analysis
Observed domain name resolution and identified visited websites.

### 🔸 ICMP Analysis
Analyzed ping requests and replies used for connectivity testing.

---

## ⚠️ Security Findings
- HTTP traffic is not encrypted and exposes sensitive data
- Credentials can be intercepted by attackers
- DNS reveals visited domains even with HTTPS

---

## 🔒 HTTP vs HTTPS

| Feature | HTTP | HTTPS |
|--------|------|------|
| Encryption | ❌ | ✅ |
| Security | Low | High |
| Data Visibility | Visible | Encrypted |

---

## 📷 Screenshots
(Attach images here)

---

## 📄 Report
Full project report is included in the repository.

---

## 🚀 Conclusion
This project highlights the importance of secure communication protocols and demonstrates real-world risks associated with unencrypted traffic.

---

## 👩‍💻 Author
Sara Majd | Cybersecurity Student
