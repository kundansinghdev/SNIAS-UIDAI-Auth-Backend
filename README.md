# SNIAS — UIDAI Auth Backend (Secure National Identity Authentication System)
**Spring Boot · OTP Authentication · Virtual ID System · AES-256 Encryption · JWT · Redis · Audit Logging**

A high-assurance backend prototype **inspired by UIDAI’s Aadhaar Authentication & Verification architecture**.  
SNIAS demonstrates secure identity verification workflows for large-scale national digital identity ecosystems.

> ⚠️ Disclaimer: This is a **concept and security learning project**. It does not store or use real Aadhaar data and is not affiliated with UIDAI.

---

## 🎯 Mission

To replicate **Aadhaar-like authentication principles**:
- **Confidentiality** — encrypted identifiers & controlled disclosure  
- **Integrity** — tamper-proof identity & access logs  
- **Availability** — optimized performance with stateless auth  
- **Non-repudiation** — full auditability of access events  

This backend simulates **trust and resilience requirements** of India’s digital identity infrastructure.

---

## 🔐 Security Architecture Overview

| Security Layer | Implementation | Purpose |
|---------------|----------------|---------|
| Digital Identity | Virtual ID (VID) mapped to identity records | Avoids exposing primary identifiers |
| Authentication | OTP + Redis + Secure hashing | Verifies user control of identifier |
| Authorization | JWT + RBAC | Controlled access to critical APIs |
| Encryption | AES-256 at rest | Prevents data exposure from compromise |
| Audit Trails | Queryable auth logs | Traceability and fraud forensics |
| Risk Scoring | IP + failed attempt metrics | Suspicious behavior detection |
| Rate Limiting | Redis counters | Brute-force and DDoS protection |

🔸 Zero sensitive data is stored or transmitted in plain text.  
🔸 Security designed assuming **persistent adversaries**.

---

## 🧩 System Architecture

[ Client ]
↓
[ REST APIs — Spring Boot ]
↓ ↘
[ JWT Secured Resources ] [ Redis — OTP + Throttling ]
↓
[ MySQL — AES-encrypted Identity Data ]
↓
[ Auth Logs + Risk Engine ]



Designed for:
- **Horizontal scalability**
- **Low-latency (<200 ms)** authentication
- **Stateless token validation**

---

## 🗄 Data Model — Confidential Identity Store

| Table | Purpose |
|-------|---------|
| `identities` | Primary identity registry with encrypted Aadhaar-like ID & VID |
| `users` | System access roles — USER / ADMIN / AUDITOR |
| `auth_logs` | Tamper-resistant audit trail with risk scoring |
| `otp_xxx` | (Redis) Expiring OTP records with abuse detection |

### Sensitive Fields Encrypted:
- Aadhaar-like ID  
- Virtual ID  
- Mobile  
- Email  

AES-256 key secured via environment variable, never hard-coded.

---

## 🔌 Authentication APIs

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/request-otp` | Public + Rate-limited | Generate OTP by VID (simulated SMS) |
| POST | `/api/auth/verify-otp` | Public | Validate OTP + Issue JWT |
| GET | `/api/me` | JWT | Masked identity info for authenticated user |

---

## 🛡 Administrative APIs

| Method | Endpoint | Role | Purpose |
|--------|----------|------|---------|
| POST | `/api/admin/block-identity` | ADMIN | Disable compromised identity |
| GET | `/api/admin/auth-logs` | ADMIN / AUDITOR | Analyze authentication traces |
| POST | `/api/identity/rotate-vid` | USER | Regenerate VID (anti-phishing measure) |

---

## 📈 Performance & Resilience

- Redis caching to minimize DB access
- Stateless JWT enables load-balancing
- Auth flow optimized for **0.20s avg latency**
- Attack surface minimized — only essential endpoints exposed

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Spring Boot (Web, Security, JPA) |
| Identity Auth | JWT, OTP |
| Store | MySQL |
| Cache & Limits | Redis |
| Build | Maven |

---

## 🚧 Roadmap

- Multi-factor authentication (MFA)
- Device fingerprinting
- Geo-contextual fraud scoring
- Encrypted audit-report export
- Certificate-pinned service-to-service auth

---
