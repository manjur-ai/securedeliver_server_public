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

## How It Works — End-to-End Flow

```
CUSTOMER FINDS YOUR PRODUCT
          │
          ▼
  1. Runs launcher.exe → opens store page (SPA)
          │
          ▼
  2. Verifies identity via Email/SMS OTP
          │
          ▼
  3. Selects a plan → redirected to Razorpay checkout
          │
          ▼
  4. Pays → license server verifies payment signature
          │
          ▼
  5. License key emailed instantly to the buyer
          │
          ▼
  6. Buyer enters license key in the launcher
          │
          ▼
  7. Launcher collects machine fingerprint (CPU, disk, MAC, etc.)
          │
          ▼
  8. POST /activate → server derives buyer_key using:
         master_key + machine_id + license_key + binary_hash
          │
          ▼
  9. Server encrypts product payload with buyer_key
     → returns encrypted payload + license metadata
          │
          ▼
 10. Launcher decrypts and installs the software
     → creates desktop shortcut
          │
          ▼
 ┌───────────────────────────────────────────────────┐
 │  ON EVERY STARTUP:                                │
 │  POST /verify (served from in-memory cache)       │
 │  - Checks revocation status                       │
 │  - Checks expiry                                  │
 │  - Re-verifies machine fingerprint                │
 │  - Returns valid/invalid in <10ms                 │
 └───────────────────────────────────────────────────┘
          │
          ▼
  REVOCATION (admin or refund):
  POST /revoke → cache invalidated → next /verify
  returns invalid → app refuses to start
```

**Key security properties:**

- **Payload is machine-locked** — downloading the encrypted payload to another machine produces a different buyer_key → decryption fails
- **Binary tampering protection** — if the launcher .exe is patched, its SHA-256 hash changes, which changes the buyer_key → license.meta won't decrypt
- **Offline grace period** — signed server token allows continued use for N days without internet
- **Real-time revocation** — admin revokes → cache invalidated → next app startup fails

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
