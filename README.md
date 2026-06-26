# SecureDeploy License Server

> Production-hardened software licensing and secure delivery system.

Machine-locked activation, multi-channel OTP authentication, Razorpay payments, encrypted payload delivery, and automated backup/restore — built for production with security and resilience as first-class concerns.

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│              Launcher / Client Layer                 │
│   POST /activate  ·  POST /verify  ·  POST /session │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│              FastAPI Application Layer               │
│  License CRUD · Product Registration · Payment Flow  │
│  Backup/Restore · Notification Engine · Rate Limiter │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│           In-Memory License Cache                    │
│      Zero-DB-read /verify hot path                  │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│           SQLAlchemy ORM Layer                       │
│  8 models: Customer, License, ProductVersion, etc.   │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│           SQLite / PostgreSQL                        │
└─────────────────────────────────────────────────────┘
```

## Key Features

| Feature | Description |
|---------|-------------|
| **Machine-Locked Activation** | Each payload encrypted with a buyer-specific, machine-derived key |
| **Email + SMS OTP Auth** | Multi-provider email (SMTP, SendGrid, Brevo, SES, Mailgun) and SMS (Twilio, Fast2SMS, MSG91) |
| **Razorpay Payments** | Complete payment flow: plans, orders, verification, auto-license |
| **In-Memory License Cache** | /verify served from cache — zero database queries on hot path |
| **Encrypted Payload Delivery** | AES-256-GCM per-machine encryption with HKDF key derivation |
| **Automated Backup & Restore** | Local directory + Google Drive with startup auto-restore |
| **Lifecycle Notifications** | Rich HTML emails at every stage: OTP, activation, revocation, extension |
| **Security Hardened** | Timing-safe comparisons, rate limiting, CORS, PBKDF2 key storage, audit logging |

## Technology Stack

**Framework:** FastAPI · **ORM:** SQLAlchemy 2.0 · **Database:** SQLite / PostgreSQL  
**Encryption:** AES-256-GCM, PBKDF2, HKDF · **Payments:** Razorpay  
**Email:** multi-email (SMTP, SendGrid, Brevo, SES, Mailgun)  
**SMS:** multi-sms (Twilio, Fast2SMS, MSG91)  
**Backup:** Google Drive API · **Tests:** Pytest + Playwright  
**Deploy:** Docker, Railway, Render, Fly.io

## API Overview

### Client Endpoints
`POST /activate` · `POST /verify` · `POST /session` · `POST /revoke` · `GET /health`

### Store Endpoints
`POST /store/start_session` · `POST /store/send_otp` · `POST /store/verify_otp`  
`GET /store/plans/{product_id}` · `POST /store/init_order` · `POST /store/verify_payment`  
`POST /store/add_machine` · `POST /store/unlink_machine`

### Admin Endpoints
`GET /admin/ui` · `GET /admin/dashboard` · `POST /admin/create_license`  
`GET/PUT/DELETE /admin/licenses/{key}` · `POST /admin/products/register`  
`POST /admin/backup` · `GET /admin/backup/download` · `POST /admin/backup/restore-upload`

---

*Built with FastAPI · [View showcase page](https://manjur-ai.github.io/securedeliver_server_public/)*
