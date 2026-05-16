# 🩸 Hayaa — Blood Donation Platform
## Complete Project Documentation
**Version:** 3.0 | **Last Updated:** Phase 3 Complete | **Status:** Entering Phase 4

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Team & Roles](#2-team--roles)
3. [Tech Stack](#3-tech-stack)
4. [SDLC Progress Tracker](#4-sdlc-progress-tracker)
5. [Phase 1 — Planning](#5-phase-1--planning)
6. [Phase 2 — Requirements Analysis](#6-phase-2--requirements-analysis)
7. [Phase 3 — System Design](#7-phase-3--system-design)

---

## 1. Project Overview

**Product Name:** Hayaa (حياة)
**Type:** Monolithic Web Application
**Domain:** Blood Donation & Healthcare Coordination
**Language:** English UI / Arabic content supported in posts

### Problem Statement
Finding blood donors in emergency situations is slow, fragmented, and unreliable. Hospitals struggle to locate compatible donors quickly. Individuals in need of blood have no direct channel to connect with willing donors nearby.

### Solution
Hayaa is a web platform that connects blood donors, blood recipients (Guest Users), and hospitals in a unified ecosystem. It enables real-time alerts, smart location-based donor discovery, social blood request posts, real-time chat, and blood delivery ordering with integrated payments.

### Key Capabilities
- Smart nearest-donor discovery using Dijkstra Algorithm + Google Maps
- Real-time blood alerts via SignalR to eligible matching donors
- Social feed with role-based post types and real-time chat
- Blood delivery ordering with Paymob / FawryPay payment processing
- Hospital wallet system with payout support
- Admin dashboard for platform governance and analytics
- Telegram Bot integration for blood alert notifications
- Hangfire-scheduled donation reminder and eligibility jobs

---

## 2. Team & Roles

| Role | Responsibility |
|---|---|
| Senior Software Engineer & Product Manager | Plan, design, specify, advise — all phases |
| Junior Full-Stack Developer (.NET + Angular) | Write all code, implement all modules |

---

## 3. Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Angular 21, TypeScript |
| Frontend AI Generation | Google Antigravity (Gemini 2.5 Pro) — dev tool only |
| Backend | .NET Core 10, C#, REST API |
| Authentication | JWT, ASP.NET Identity, OAuth (Google, iCloud — Donors & Guest Users only) |
| Database | SQL Server + MongoDB |
| ORM | Entity Framework Core (Code First) |
| Real-Time | SignalR, WebSockets |
| Caching | Redis |
| Background Jobs | Hangfire |
| Payments | Paymob, FawryPay |
| Maps | Google Maps API |
| Notifications | Telegram Bot API |
| Email | MailKit, SMTP |
| Logging | Serilog |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Hosting | MonsterASP.NET |
| Coding Assistants | Claude Code, GLM 4.7 |

---

## 4. SDLC Progress Tracker

| Phase | Name | Status |
|---|---|---|
| Phase 1 | Planning | ✅ Complete |
| Phase 2 | Requirements Analysis | ✅ Complete |
| Phase 3 | System Design | ✅ Complete |
| Phase 4 | Implementation | 🔜 Next |
| Phase 5 | Testing | ⏳ Pending |
| Phase 6 | Deployment | ⏳ Pending |

---

## 5. Phase 1 — Planning

### 5.1 Project Scope
Build a monolithic web application (Hayaa) that:
- Connects blood donors with hospitals and blood recipients
- Supports donation coordination, blood delivery ordering, and real-time communication
- Provides campaign management, social feed, and admin governance tools
- Is deployed as a containerized application on MonsterASP.NET

### 5.2 Source Material
- Original thesis: "Drop of Life" — Faculty of Computer & Information Sciences, Ain Shams University
- Rebuilt and significantly extended as "Hayaa" with modern architecture and full-stack implementation

### 5.3 Constraints
- Solo developer (Junior Full-Stack)
- Monolithic architecture (no microservices)
- Egyptian market focus (Paymob, FawryPay, Arabic content support)
- Hosted on MonsterASP.NET

### 5.4 SDLC Rules (Non-Negotiable)
1. Never proceed to next phase without explicit developer approval
2. One phase at a time — present fully, then wait
3. No assumptions — clarify before proceeding
4. Review-first — every deliverable is reviewed before it is final
5. Spec-kit format used in Phase 4, 5, 6 only
6. Sequence diagrams created per feature during Phase 4 only
7. No code written outside Phase 4

---

## 6. Phase 2 — Requirements Analysis

### 6.1 System Actors

| Actor | Description | Auth Method |
|---|---|---|
| Guest User | Blood recipient. Browses unauthenticated. Must register/login before any write action | Email/Password, Google OAuth, iCloud OAuth |
| Donor | Registered blood donor. Creates availability posts. Responds to blood request posts | Email/Password, Google OAuth, iCloud OAuth |
| Hospital | Registered & Admin-approved medical institution | Email/Password only |
| System Admin | Platform operator. Single seeded account | Email/Password only |
| System | Internal background actor (Hangfire jobs, webhooks) | Internal |

> **Note:** Guest User is a single actor — unauthenticated when browsing, registered when performing write actions. There is no separate "Visitor" actor.

---

### 6.2 Functional Requirements

#### 6.2.1 Authentication & Identity

| ID | Requirement |
|---|---|
| FR-001 | Two registration flows: (A) Donor — name, email, password, phone, DOB, blood type, location, gender. (B) Guest User — name, email, password, phone, location |
| FR-002 | OAuth (Google/iCloud) available to Donors and Guest Users only |
| FR-003 | Hospital registers with: name, email, password, phone, GPS address, license number |
| FR-004 | Hospital can login immediately after registration. Account status is `PendingApproval`. Hospital features are restricted until Admin approves |
| FR-005 | Admin is notified (email + in-app) on every new hospital registration |
| FR-006 | System issues JWT Access Token (15 min) + Refresh Token (30 days) on login |
| FR-007 | Password reset via email available for all user types |
| FR-008 | Admin can activate or deactivate Donor, Guest User, and Hospital accounts. Account deletion is not available — deactivation only |
| FR-009 | OAuth is for Donors and Guest Users only. Hospitals and Admin always use email/password |
| FR-010 | Admin account is seeded at deployment. No Admin self-registration from UI |

#### 6.2.2 Donor Features

| ID | Requirement |
|---|---|
| FR-011 | Donor can view and edit their profile (name, phone, avatar, blood type, location, bio) |
| FR-012 | Donor can view their full donation history |
| FR-013 | Donor can toggle "Available to Donate" manually |
| FR-014 | Donor can enable a donation reminder. When enabled, donor is hidden from hospital search results if last donation < 90 days ago |
| FR-015 | Donor profile shows eligibility badge: `Eligible` or `Not Yet Eligible (X days remaining)` |
| FR-016 | Donor can search hospitals via (A) hospital name search bar and (B) Google Maps GPS search filtered by blood type — two independent search flows |
| FR-017 | Donor can submit a donation request to a specific hospital |
| FR-018 | Donor can view the status of their submitted donation requests (`Pending`, `Confirmed`, `Rejected`) |
| FR-019 | Donor creates `AvailableToDonate` posts showing blood type and availability. Donor does NOT create BloodRequest posts |
| FR-020 | Donor submits a hospital rating (1–5 stars + comment) after their DonationRequest is marked `Confirmed`. One rating per confirmed request |
| FR-021 | Donor can view blood type information and pre/post donation health guidelines |

#### 6.2.3 Guest User Features

| ID | Requirement |
|---|---|
| FR-085 | Guest User can register with: name, email, password, phone, location (city/governorate/GPS) |
| FR-086 | Guest User can view and edit their profile (name, phone, avatar, location) |
| FR-087 | Guest User can view their order history and current order statuses |
| FR-088 | Guest User is read-only on Hospital posts (no Respond button on any Hospital post) |
| FR-089 | Guest User must authenticate before: (1) placing a blood delivery order, (2) creating a BloodRequest post, (3) any write action on the platform |
| FR-091 | Guest User rates a Hospital (1–5 stars + comment) after their BloodDeliveryOrder is marked `Delivered`. One rating per completed order |

#### 6.2.4 Hospital Features

| ID | Requirement |
|---|---|
| FR-022 | Hospital can view and edit their profile (name, address, logo, phone, blood inventory, price per unit) |
| FR-023 | Hospital can update blood inventory in real-time from their dashboard |
| FR-024 | Hospital can search donors by blood type, eligibility, and GPS location via Google Maps |
| FR-025 | Hospital can send a real-time blood alert to all eligible matching-blood-type donors |
| FR-026 | Hospital can view, approve, or reject incoming donation requests from donors |
| FR-027 | Hospital can create and publish all 4 post types: `BloodRequest`, `Campaign`, `Awareness`, `General` |
| FR-028 | Hospital can view incoming blood delivery orders |
| FR-029 | Hospital can update order status: `Processing` → `Dispatched` → `Delivered` |
| FR-030 | Hospital can view their wallet balance and transaction history |
| FR-031 | Hospital can request a payout from their wallet via Paymob |
| FR-092 | Hospital profile displays an aggregated average rating score |
| FR-093 | Hospital receives aggregated rating computed from Donor ratings (post-donation) and Guest User ratings (post-order) |

#### 6.2.5 Social Feed & Posts

| ID | Requirement |
|---|---|
| FR-032 | Post creation rules by type: `AvailableToDonate` → Donor only. `BloodRequest` → Guest User + Hospital only. `Campaign`, `Awareness`, `General` → Hospital only |
| FR-033 | Post types: `AvailableToDonate`, `BloodRequest`, `Campaign`, `Awareness`, `General` |
| FR-034 | Post fields: title, body (Arabic content supported), blood type (optional), type, timestamp |
| FR-035 | All authenticated users see a unified chronological feed, filterable by post type and blood type |
| FR-036 | Unauthenticated Guest Users can view public posts read-only |
| FR-037 | Respond button rules: (1) `AvailableToDonate` post → Respond visible to Guest Users → chat: Guest User ↔ Donor. (2) `BloodRequest` post by Guest User → Respond visible to Donors → chat: Donor ↔ Guest User. (3) `BloodRequest` post by Hospital → Respond visible to Donors → chat: Donor ↔ Hospital. (4) `Campaign`, `Awareness`, `General` → read-only for all |
| FR-038 | Post author can delete their own post. Admin can delete any post |
| FR-039 | A `BloodRequest` post is marked `Fulfilled` when the author resolves it, or auto-closed after 30 days of inactivity |

#### 6.2.6 Real-Time Chat

| ID | Requirement |
|---|---|
| FR-040 | Clicking "Respond" on an eligible post creates a private chat room between the two parties |
| FR-041 | Each post can have multiple independent chat rooms (one per respondent, max 10) |
| FR-042 | Messages are delivered in real-time via SignalR WebSockets |
| FR-043 | Full chat history is persisted in MongoDB and loaded on reconnect |
| FR-044 | Post author sees a list of all respondents and can switch between conversations |
| FR-045 | Unread message count badge shown on chat icon |
| FR-046 | Chat rooms are auto-archived 7 days after the post is marked Fulfilled or Closed |
| FR-047 | A single post supports a maximum of 10 active chat rooms at a time (anti-abuse) |
| FR-090 | When a Donor responds to a Hospital's BloodRequest post and the Hospital confirms, the Hospital sends a structured confirmation chat message containing: Hospital name, Donor name, donation address, confirmed donation date, and a Google Maps location link |

#### 6.2.7 Blood Delivery & Payments

| ID | Requirement |
|---|---|
| FR-048 | Guest User browses hospitals with available blood matching a needed blood type |
| FR-049 | Guest User places a Blood Delivery Order: blood type, units (max 3), delivery address, selected hospital |
| FR-050 | Guest User confirms an order summary before proceeding to payment |
| FR-051 | Payment is processed via Paymob or FawryPay (user's choice at checkout) |
| FR-052 | On successful payment webhook confirmation, order status becomes `Paid` and hospital is notified in real-time |
| FR-053 | Full payment amount (no platform commission) is credited to the hospital's in-app wallet |
| FR-054 | Order record stores an immutable snapshot of the Guest User's profile data at time of order |
| FR-055 | Guest User receives status notifications as the hospital updates the order |
| FR-056 | Hospital can initiate a wallet payout via Paymob |
| FR-057 | Admin can view all transactions platform-wide |

#### 6.2.8 Location & Maps

| ID | Requirement |
|---|---|
| FR-058 | Donor and Hospital provide GPS coordinates during registration — strongly recommended, required for map features |
| FR-059 | Users can update their GPS location from profile settings at any time |
| FR-060 | The backend calculates nearest donors/hospitals using the Dijkstra Algorithm. Each registered user with active GPS is a node. Distance between them is the edge weight. Source node is the Hospital (distance = 0). All donor nodes start at infinite distance. Algorithm resolves minimal distances and filters by matching blood type |
| FR-061 | Dijkstra result is a ranked list of nearest eligible donors sorted by minimal distance from the hospital |
| FR-062 | Google Maps API displays ranked results on an interactive map for both Donors and Hospitals |
| FR-063 | Donor opens Google Maps view to locate and navigate to nearest hospitals by GPS |
| FR-064 | Hospital opens Google Maps view to see nearest eligible donors plotted on the map |
| FR-065 | Default recommendation radius is 50 km, configurable by Admin globally and by each user individually (10 / 25 / 50 / 100 km) |
| FR-066 | Donor's exact GPS coordinates used for distance calculation only — map displays city-level location to Hospitals for privacy |

#### 6.2.9 Notifications & Alerts

| ID | Requirement |
|---|---|
| FR-067 | Donor receives a real-time SignalR alert when a hospital sends a blood alert matching their blood type |
| FR-068 | Donor receives email on donation request approval or rejection |
| FR-069 | Donor/Guest User receives email on blood delivery order status changes |
| FR-070 | Donor can link a Telegram account and receive blood alerts via Telegram Bot |
| FR-071 | Hangfire job runs daily at 8:00 AM to notify donors who became eligible to donate again that day |
| FR-072 | Hospital receives email on registration approval or rejection by Admin |
| FR-073 | Hospital receives real-time SignalR alert when a blood delivery order is placed |
| FR-074 | Admin receives email when a new hospital registration is submitted |
| FR-075 | Users can manage notification preferences and opt out of non-critical notifications |

#### 6.2.10 Admin Dashboard

| ID | Requirement |
|---|---|
| FR-076 | Admin views and acts on pending hospital registrations (approve / reject with written reason) |
| FR-077 | Admin views, filters, deactivates, or reactivates all Donor, Guest User, and Hospital accounts |
| FR-078 | Admin views and deletes any post from the social feed |
| FR-079 | Admin views all blood delivery orders and payment transactions platform-wide |
| FR-080 | Admin views platform-wide analytics: donors by blood type chart, total donations, total orders, active hospitals |
| FR-081 | Admin views and responds to hospital ratings and user feedback |
| FR-082 | Admin configures the global default recommendation radius |
| FR-083 | Admin views a structured Serilog error log summary |

---

### 6.3 Business Rules

| ID | Rule |
|---|---|
| BR-001 | A Donor is eligible to donate if last confirmed donation was > 90 days ago, or no donation record exists |
| BR-002 | Hospital account is `PendingApproval` until Admin explicitly approves. Login is permitted but features are locked |
| BR-003 | OAuth (Google/iCloud) is for Donors and Guest Users only. Hospitals and Admin always use email/password |
| BR-004 | A donor with reminder enabled is hidden from hospital search results if last confirmed donation < 90 days ago |
| BR-005 | Real-time blood alerts target only donors who are: eligible + available to donate + matching blood type |
| BR-006 | Hospital wallet balance cannot go below zero |
| BR-007 | Blood delivery order is confirmed only after Paymob/FawryPay webhook confirms payment success |
| BR-008 | Wallet credit is applied only after payment webhook success — never before |
| BR-009 | Order records are immutable after creation. Guest User profile snapshot stored at order time |
| BR-010 | Hospital sets price per unit on their profile. No platform commission deducted |
| BR-011 | Maximum 3 blood units per delivery order |
| BR-012 | A Donor can have only one active donation request per hospital at a time |
| BR-013 | Post authority: `AvailableToDonate` → Donor only. `BloodRequest` → Guest User + Hospital. `Campaign`, `Awareness`, `General` → Hospital only |
| BR-014 | Admin approval/rejection of hospitals is logged with timestamp and Admin ID |
| BR-015 | Admin account is singular, seeded at deployment, cannot be created from UI |
| BR-016 | No user account type supports permanent deletion — deactivation by Admin only |
| BR-017 | A `BloodRequest` post is auto-closed after 30 days of inactivity |
| BR-018 | A single post supports a maximum of 10 concurrent active chat rooms |
| BR-019 | Unauthenticated Guest Users are redirected to Register/Login before any write action. The intended action is resumed after successful authentication |
| BR-020 | Guest Users are strictly read-only on all Hospital posts. No Respond button is shown |
| BR-021 | `PendingApproval` hospitals can login but cannot access: posts, donor search, blood alerts, orders, or wallet until approved |

---

### 6.4 Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-001 | Performance | API response < 200ms for 95% of requests under normal load |
| NFR-002 | Caching | Redis caches donor search results, hospital listings, blood type data (TTL: 5 min) |
| NFR-003 | Security | All communication over HTTPS |
| NFR-004 | Security | JWT: 15 min access token / 30 day refresh token |
| NFR-005 | Security | All inputs sanitized against XSS and SQL injection |
| NFR-006 | Security | Payment webhooks verified via provider signature validation before any wallet operation |
| NFR-007 | Logging | Serilog structured logging for all requests, errors, background jobs, and payment events |
| NFR-008 | Localization | Arabic text in post content renders correctly (UTF-8, RTL direction in post body only) |
| NFR-009 | Localization | UI language is English. No full UI translation in v1 |
| NFR-010 | Deployment | Application containerized with Docker |
| NFR-011 | CI/CD | GitHub Actions pipeline: build → test → deploy |
| NFR-012 | Availability | Target uptime 99.5% on MonsterASP.NET |

---

### 6.5 Post Type Authority Matrix

| Post Type | Author | Respond Button Visible To | Chat Parties |
|---|---|---|---|
| `AvailableToDonate` | Donor only | Guest Users | Guest User ↔ Donor |
| `BloodRequest` | Guest User | Donors only | Donor ↔ Guest User |
| `BloodRequest` | Hospital | Donors only | Donor ↔ Hospital |
| `Campaign` | Hospital | Nobody — read-only | — |
| `Awareness` | Hospital | Nobody — read-only | — |
| `General` | Hospital | Nobody — read-only | — |

---

### 6.6 Data Storage Strategy

| Data Type | Storage |
|---|---|
| Users, Hospitals, Donations, Orders, Wallets, Transactions, Ratings | SQL Server |
| Posts, Chat Rooms, Chat Messages, Notifications | MongoDB |
| Search results, Hospital listings, Blood type data | Redis |
| Background job state | Hangfire (SQL Server) |

---

## 7. Phase 3 — System Design

### 7.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     CLIENT LAYER                        │
│              Angular 21 (TypeScript)                    │
│   HTTP/REST        SignalR WS        Google Maps JS     │
└────────────┬───────────┬────────────────────────────────┘
             │           │
┌────────────▼───────────▼────────────────────────────────┐
│                   API LAYER (.NET 10)                   │
│  Controllers │ SignalR Hubs │ Middleware │ Serilog       │
└────────────┬────────────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────────────┐
│                    CORE LAYER                           │
│     CQRS (MediatR) │ AutoMapper │ Validators            │
│     Commands / Queries / Handlers                       │
└────────────┬────────────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────────────┐
│                  SERVICE LAYER                          │
│  AuthService │ NotificationService │ PaymentService     │
│  LocationService │ ChatService │ HangfireJobs           │
└────────────┬────────────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────────────┐
│               INFRASTRUCTURE LAYER                      │
│  Repositories │ EF Core │ MongoDB Driver │ Redis        │
│  Hangfire │ MailKit │ Telegram Bot │ Paymob │ FawryPay  │
└────────────┬────────────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────────────┐
│                    DATA LAYER                           │
│   SQL Server          MongoDB           Redis           │
│   (Relational)    (Documents/Chat)     (Cache)         │
└─────────────────────────────────────────────────────────┘
```

---

### 7.2 Clean Architecture — 5 Layers

#### Layer 1 — Data Layer
```
/Data
  /AppMetadata
    Router.cs
  /Commons
    GeneralLocalizableEntity.cs
  /DTOs
  /Entities
    /Identity
  /Enums
  /Helpers
  /Results
```

#### Layer 2 — Infrastructure Layer
```
/Infrastructure
  /Abstracts
    /InterfacesRepositories
  /ApplicationContext
  /Configuration
  /InfrastructureBases
    /GenericRepository
  /Migrations
  /Repositories
  /Seeders
```

#### Layer 3 — Service Layer
```
/Services
  /Abstracts
    /Interfaces (Services)
  /Implementations
    /Services
  /AuthServices
    /Implementations
    /Interfaces
```

#### Layer 4 — Core Layer
```
/Core
  /AuthFilters
  /Bases
  /Behaviors          ← ValidationBehavior implementing IPipelineBehavior
  /Features           ← CQRS (MediatR Commands/Queries)
  /Mapping            ← AutoMapper profiles
  /Middleware
    /ErrorHandlerMiddleware
  /Resources          ← Localization
  /Wrappers
```

#### Layer 5 — API Layer
```
/API
  /BaseController
  /Controllers
  /[Solution root]
```

---

### 7.3 EF Core Inheritance Strategy

**Decision: Table Per Type (TPT)**

```
AspNetUsers  (Identity base — shared fields for ALL users)
    ↑ FK
    ├── Donors          (donor-specific fields)
    ├── GuestUsers      (guest user-specific fields)
    ├── Hospitals       (hospital-specific fields)
    └── Admins          (minimal — inherits all from AspNetUsers)
```

---

### 7.4 SQL Server Schema

#### AspNetUsers *(extends IdentityUser)*

| Column | Type | Notes |
|---|---|---|
| Id | uniqueidentifier | PK — from IdentityUser |
| UserName | nvarchar(256) | from IdentityUser |
| Email | nvarchar(256) | from IdentityUser |
| PhoneNumber | nvarchar(50) | from IdentityUser |
| PasswordHash | nvarchar(max) | from IdentityUser |
| IsActive | bit | custom |
| Latitude | float | nullable |
| Longitude | float | nullable |
| City | nvarchar(100) | |
| Governorate | nvarchar(100) | |
| Address | nvarchar(500) | |
| CreatedAt | datetime2 | |
| LastLoginAt | datetime2 | nullable |
| NotificationsEnabled | bit | default true |
| TelegramChatId | nvarchar(100) | nullable |
| Code | nvarchar(max) | encrypted — email confirmation |

#### UserRefreshTokens

| Column | Type | Notes |
|---|---|---|
| Id | int | PK, identity |
| UserId | uniqueidentifier | FK → AspNetUsers.Id |
| Token | nvarchar(max) | |
| RefreshToken | nvarchar(max) | |
| JwtId | nvarchar(max) | |
| IsUsed | bit | |
| IsRevoked | bit | |
| AddedTime | datetime2 | |
| ExpiryDate | datetime2 | |

#### Donors *(TPT)*

| Column | Type | Notes |
|---|---|---|
| Id | uniqueidentifier | PK + FK → AspNetUsers.Id |
| NameEN | nvarchar(200) | |
| NameAR | nvarchar(200) | |
| BloodType | tinyint | enum |
| Gender | tinyint | enum |
| DateOfBirth | date | |
| Bio | nvarchar(1000) | nullable |
| AvatarUrl | nvarchar(500) | nullable |
| IsAvailableToDonate | bit | default true |
| ReminderEnabled | bit | default false |
| LastDonationDate | datetime2 | nullable |
| TotalDonations | int | default 0 |

#### GuestUsers *(TPT)*

| Column | Type | Notes |
|---|---|---|
| Id | uniqueidentifier | PK + FK → AspNetUsers.Id |
| NameEN | nvarchar(200) | |
| NameAR | nvarchar(200) | |
| AvatarUrl | nvarchar(500) | nullable |

#### Hospitals *(TPT)*

| Column | Type | Notes |
|---|---|---|
| Id | uniqueidentifier | PK + FK → AspNetUsers.Id |
| HospitalNameEN | nvarchar(300) | |
| HospitalNameAR | nvarchar(300) | |
| LicenseNumber | nvarchar(100) | unique |
| LogoUrl | nvarchar(500) | nullable |
| Status | tinyint | enum: PendingApproval/Active/Rejected/Deactivated |
| PricePerUnit | decimal(10,2) | |
| AverageRating | decimal(3,2) | default 0.00 |
| ApprovedAt | datetime2 | nullable |
| ApprovedByAdminId | uniqueidentifier | nullable, FK → AspNetUsers.Id |
| RejectionReason | nvarchar(500) | nullable |

#### Admins *(TPT)*

| Column | Type | Notes |
|---|---|---|
| Id | uniqueidentifier | PK + FK → AspNetUsers.Id |

#### DonationRequests

| Column | Type | Notes |
|---|---|---|
| Id | uniqueidentifier | PK |
| DonorId | uniqueidentifier | FK → Donors.Id |
| HospitalId | uniqueidentifier | FK → Hospitals.Id |
| Status | tinyint | enum: Pending/Confirmed/Rejected |
| RequestedAt | datetime2 | |
| RespondedAt | datetime2 | nullable |
| HospitalNote | nvarchar(500) | nullable |
| IsRated | bit | default false |

#### BloodDeliveryOrders

| Column | Type | Notes |
|---|---|---|
| Id | uniqueidentifier | PK |
| GuestUserId | uniqueidentifier | FK → GuestUsers.Id |
| HospitalId | uniqueidentifier | FK → Hospitals.Id |
| BloodType | tinyint | enum |
| Units | tinyint | max 3 |
| DeliveryAddress | nvarchar(500) | |
| TotalAmount | decimal(10,2) | |
| Status | tinyint | enum: Pending/Paid/Processing/Dispatched/Delivered |
| PaymentMethod | tinyint | enum: Paymob/FawryPay |
| PaymentReferenceId | nvarchar(200) | nullable |
| OrderedAt | datetime2 | |
| IsRated | bit | default false |
| SnapshotFullName | nvarchar(200) | immutable snapshot |
| SnapshotPhoneNumber | nvarchar(50) | immutable snapshot |
| SnapshotCity | nvarchar(100) | immutable snapshot |
| SnapshotAddress | nvarchar(500) | immutable snapshot |

#### HospitalWallets

| Column | Type | Notes |
|---|---|---|
| Id | uniqueidentifier | PK |
| HospitalId | uniqueidentifier | FK → Hospitals.Id, unique |
| Balance | decimal(12,2) | default 0.00 |
| LastUpdatedAt | datetime2 | |

#### WalletTransactions

| Column | Type | Notes |
|---|---|---|
| Id | uniqueidentifier | PK |
| WalletId | uniqueidentifier | FK → HospitalWallets.Id |
| Amount | decimal(10,2) | |
| Type | tinyint | enum: Credit/Debit |
| ReferenceId | nvarchar(200) | nullable |
| Description | nvarchar(300) | |
| CreatedAt | datetime2 | |

#### BloodInventoryItems

| Column | Type | Notes |
|---|---|---|
| Id | uniqueidentifier | PK |
| HospitalId | uniqueidentifier | FK → Hospitals.Id |
| BloodType | tinyint | enum |
| UnitsAvailable | int | default 0 |
| LastUpdatedAt | datetime2 | |

*Unique constraint on (HospitalId, BloodType)*

#### HospitalRatings

| Column | Type | Notes |
|---|---|---|
| Id | uniqueidentifier | PK |
| HospitalId | uniqueidentifier | FK → Hospitals.Id |
| ReviewerId | uniqueidentifier | FK → AspNetUsers.Id |
| ReviewerType | tinyint | enum: Donor/GuestUser |
| Stars | tinyint | 1–5 |
| Comment | nvarchar(1000) | nullable |
| SubmittedAt | datetime2 | |
| DonationRequestId | uniqueidentifier | nullable, FK → DonationRequests.Id |
| BloodDeliveryOrderId | uniqueidentifier | nullable, FK → BloodDeliveryOrders.Id |

---

### 7.5 MongoDB Collections

#### posts
```json
{
  "_id": "ObjectId",
  "authorId": "string (Guid)",
  "authorType": "string (Donor | GuestUser | Hospital)",
  "title": "string",
  "body": "string (Arabic supported)",
  "postType": "string (AvailableToDonate | BloodRequest | Campaign | Awareness | General)",
  "bloodType": "string | null",
  "status": "string (Active | Fulfilled | Closed)",
  "createdAt": "ISODate",
  "closedAt": "ISODate | null"
}
```
**Indexes:** `authorId`, `postType`, `bloodType`, `status`, `createdAt` desc

#### chatrooms
```json
{
  "_id": "ObjectId",
  "postId": "string (ObjectId ref)",
  "responderId": "string (Guid)",
  "responderType": "string (Donor | GuestUser)",
  "postAuthorId": "string (Guid)",
  "postAuthorType": "string (Donor | GuestUser | Hospital)",
  "status": "string (Active | Archived)",
  "createdAt": "ISODate",
  "archivedAt": "ISODate | null",
  "unreadCountResponder": "int",
  "unreadCountAuthor": "int"
}
```
**Indexes:** `postId`, `responderId`, `postAuthorId`, `status`

#### chatmessages
```json
{
  "_id": "ObjectId",
  "chatRoomId": "string (ObjectId ref)",
  "senderId": "string (Guid)",
  "body": "string",
  "isStructuredConfirmation": "bool",
  "confirmationPayload": {
    "hospitalName": "string",
    "donorName": "string",
    "donationAddress": "string",
    "confirmedDonationDate": "ISODate",
    "locationLatitude": "double",
    "locationLongitude": "double",
    "googleMapsLink": "string"
  },
  "sentAt": "ISODate",
  "isRead": "bool"
}
```
**Indexes:** `chatRoomId`, `sentAt` desc

#### notifications
```json
{
  "_id": "ObjectId",
  "recipientId": "string (Guid)",
  "title": "string",
  "body": "string",
  "type": "string (BloodAlert | DonationRequestUpdate | OrderStatusUpdate | RegistrationUpdate | ReminderEligible | NewChatMessage | NewRating)",
  "isRead": "bool",
  "createdAt": "ISODate"
}
```
**Indexes:** `recipientId`, `isRead`, `createdAt` desc

---

### 7.6 Redis Cache Design

| Key Pattern | Value | TTL | Invalidated On |
|---|---|---|---|
| `donors:search:{bloodType}:{lat}:{lng}:{radius}` | JSON array of donor results | 5 min | Donor profile update, eligibility change |
| `hospitals:list:{bloodType}:{lat}:{lng}:{radius}` | JSON array of hospital results | 5 min | Hospital profile update, inventory change |
| `hospital:profile:{hospitalId}` | Hospital profile JSON | 10 min | Hospital profile update |
| `donor:eligibility:{donorId}` | bool + daysRemaining | 1 hour | Donation confirmed |
| `bloodtypes:info` | Blood type compatibility data | 24 hours | Never (static) |
| `admin:stats:platform` | Platform-wide analytics snapshot | 15 min | Any major transaction |

---

### 7.7 SignalR Hubs

| Hub | Route | Purpose |
|---|---|---|
| `NotificationHub` | `/hubs/notifications` | Real-time blood alerts, order updates, donation request updates |
| `ChatHub` | `/hubs/chat` | Real-time messaging within chat rooms |

**NotificationHub Groups:**
- User joins personal group on connect: `user:{userId}`
- Hospital blood alert broadcasts to group: `bloodtype:{bloodType}`

**ChatHub Groups:**
- Each chat room is a SignalR group: `chatroom:{chatRoomId}`
- Both participants join on opening the chat

---

### 7.8 Hangfire Background Jobs

| Job | Schedule | Description |
|---|---|---|
| `DonorEligibilityReminderJob` | Daily 8:00 AM | Finds donors who became eligible today, sends notification |
| `ExpireStalePostsJob` | Daily 12:00 AM | Auto-closes BloodRequest posts with no activity > 30 days |
| `ArchiveStaleChatsJob` | Daily 1:00 AM | Archives chat rooms 7 days after their post is Fulfilled/Closed |
| `PaymentWebhookRetryJob` | Every 10 min | Retries unprocessed payment webhook events |
| `WalletReconciliationJob` | Daily 3:00 AM | Verifies wallet balance matches transaction sum |

---

### 7.9 API Controllers

| Controller | Base Route | Responsibility |
|---|---|---|
| `AuthController` | `/api/auth` | Register, Login, Refresh, Reset Password, OAuth |
| `DonorController` | `/api/donors` | Donor profile, eligibility, donation history |
| `GuestUserController` | `/api/guest-users` | GuestUser profile, order history |
| `HospitalController` | `/api/hospitals` | Hospital profile, inventory, search, blood alerts |
| `DonationRequestController` | `/api/donation-requests` | Submit, approve, reject donation requests |
| `PostController` | `/api/posts` | CRUD for all post types, feed, filtering |
| `ChatController` | `/api/chats` | Chat room creation, history, unread counts |
| `OrderController` | `/api/orders` | Blood delivery orders, payment initiation |
| `PaymentController` | `/api/payments` | Paymob/FawryPay webhooks, wallet payouts |
| `NotificationController` | `/api/notifications` | List, mark read, preferences |
| `MapController` | `/api/maps` | Dijkstra nearest donors/hospitals, Google Maps data |
| `RatingController` | `/api/ratings` | Submit and retrieve hospital ratings |
| `AdminController` | `/api/admin` | Hospital approvals, user management, analytics |

---

### 7.10 Phase 4 Module Build Order

| # | Module | Depends On |
|---|---|---|
| 01 | Project Scaffolding & Clean Architecture Setup | Nothing |
| 02 | Database Context, EF Core Config, Identity Setup | 01 |
| 03 | Authentication & JWT (Register, Login, Refresh, OAuth) | 02 |
| 04 | Donor Module (Profile, Eligibility, Reminder) | 03 |
| 05 | GuestUser Module (Profile) | 03 |
| 06 | Hospital Module (Profile, Inventory, Approval Flow) | 03 |
| 07 | Admin Module (Dashboard, User Management, Approvals) | 04, 05, 06 |
| 08 | Location & Maps Module (Dijkstra, Google Maps) | 04, 06 |
| 09 | Post Module (CRUD, Feed, Filtering) | 04, 05, 06 |
| 10 | Donation Request Module | 04, 06 |
| 11 | Real-Time Chat Module (SignalR) | 09 |
| 12 | Notification Module (SignalR, Email, Telegram, Hangfire) | 04, 05, 06 |
| 13 | Blood Delivery & Orders Module | 05, 06 |
| 14 | Payment Module (Paymob, FawryPay, Wallet) | 13 |
| 15 | Rating Module | 10, 13 |
| 16 | Redis Caching Layer | 04, 06, 08 |
| 17 | Angular Frontend — Auth & Routing | 03 |
| 18 | Angular Frontend — Donor & Hospital Dashboards | 04, 05, 06 |
| 19 | Angular Frontend — Social Feed & Chat | 09, 11 |
| 20 | Angular Frontend — Orders, Payments & Maps | 08, 13, 14 |
| 21 | Docker & CI/CD Setup | All backend modules |

---

### 7.11 Infrastructure & Deployment

```
┌─────────────────────────────────────────┐
│           GitHub Actions CI/CD          │
│   build → test → docker build → deploy  │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│        Docker Compose (Production)      │
│  ┌──────────────┐  ┌─────────────────┐  │
│  │  hayaa-api   │  │  hayaa-angular  │  │
│  │ (.NET 10)    │  │  (Nginx serve)  │  │
│  └──────┬───────┘  └─────────────────┘  │
│         │                               │
│  ┌──────▼──────┐  ┌────────────────┐    │
│  │ SQL Server  │  │    MongoDB     │    │
│  └─────────────┘  └────────────────┘    │
│         │                               │
│  ┌──────▼──────┐  ┌────────────────┐    │
│  │    Redis    │  │   Hangfire     │    │
│  │   (cache)   │  │  (uses SQL)    │    │
│  └─────────────┘  └────────────────┘    │
└─────────────────────────────────────────┘
         │
         ▼
  MonsterASP.NET Hosting
```

---

*End of Document — Phase 3 Complete*
*Next: Phase 4 — Implementation, Module 01: Project Scaffolding & Clean Architecture Setup*
