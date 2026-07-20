[README.md](https://github.com/user-attachments/files/30205113/README.md)
# ParentCare
Kids Booklet Digitalization: A digital platform that enables administrators, nurses, and parents to manage and access children's health records, immunization schedules, growth monitoring, medical history, and appointment information, improving healthcare coordination, record accuracy, and timely access to child health information.
# ParentCare — Digital Road to Health Companion

A web-based healthcare tracking system for South African parents and clinic staff, built on the official **Road to Health Booklet**. It digitises child growth tracking, immunisation records, developmental screenings, and clinic visit management using Supabase as the backend database.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Backend SMS Service](#backend-sms-service)
- [Database Schema](#database-schema)
- [Authentication Flow](#authentication-flow)
- [Important Notes](#important-notes)
- [Known Issues](#known-issues)

---

## Project Overview

ParentCare is a two-role application:

| Role | Purpose |
|------|---------|
| **Parent** | View their child's growth charts, vaccination schedule, developmental milestones, and the digital Road to Health booklet content. |
| **Clinic Staff / Nurse** | Register children, link parents, record growth measurements, immunisations, development screenings, vitamin doses, oral health checks, clinical notes, and generate PDF reports. |

The system uses **Supabase** (PostgreSQL) for data storage and **Supabase Auth** for parent account creation. SMS appointment reminders are sent via **Twilio**.

> **Status: The Supabase database is currently paused.** The database instance has been paused due to inactivity on the free tier. All functionality that depends on Supabase (login, registration, data queries, dashboard charts) will not work until the database is resumed from the Supabase dashboard at [app.supabase.com](https://app.supabase.com). No data has been lost — the database and all tables remain intact.

---

## Features

### Parent Portal
- Growth tracking with weight, height, and MUAC charts
- Vaccination schedule viewer
- Developmental milestone checklists (Nutrition, Love & Play, Protection, Health Care, Extra Care)
- Digital Road to Health booklet content
- Account registration with email verification (EmailJS welcome emails)
- Remember-me session management

### Nurse / Clinic Staff Dashboard
- Child registration and parent linking
- Growth record entry (weight, height, MUAC with classification)
- Immunisation recording with vaccine batch tracking
- Developmental screening checklists
- Vitamin A and deworming tracking
- Oral health assessments
- Clinical notes with follow-up dates
- Medication stock management and usage tracking
- PDF report generation (html2pdf.js)
- Email notifications to parents (EmailJS)
- SMS appointment reminders (Twilio)

### General
- Responsive design (mobile-friendly)
- Danger signs awareness section
- Parent information guide (Nutrition, Protection, Extra Care, Contacts)

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | Vanilla HTML, CSS, JavaScript (no framework) |
| **Database** | Supabase (PostgreSQL) |
| **Auth** | Supabase Auth + client-side SHA-256 password hashing (CryptoJS) |
| **Charts** | Chart.js + chartjs-plugin-annotation (WHO growth standards) |
| **Email** | EmailJS (welcome emails, parent notifications) |
| **SMS** | Twilio (appointment reminders) |
| **PDF** | html2pdf.js (nurse report generation) |
| **Backend** | Node.js + Express.js (SMS service only) |
| **Styling** | Custom CSS, Tailwind CSS (nurse login only), Font Awesome icons |

---

## Project Structure

```
ParentDasboardsupabaseOrganized Sipho modified/
├── index.html                          Landing page (parent-facing)
├── nurse-index.html                    Role selection page (nurse entry)
├── package.json                        Node.js manifest (Express + Twilio)
├── package-lock.json
│
├── pages/
│   ├── info.html                       Parent information guide
│   ├── auth/
│   │   ├── parent-login.html           Parent login form
│   │   ├── nurse-login.html            Nurse/staff login form
│   │   ├── register.html              Parent registration form
│   │   └── forgot-password.html        Password reset page
│   ├── parent/
│   │   ├── dashboard.html              Parent dashboard (charts)
│   │   ├── dashboard-advanced.html     Parent dashboard (WHO standards)
│   │   └── child-dashboard.html        Digital Road to Health booklet
│   └── nurse/
│       └── dashboard.html              Nurse/clinic staff dashboard
│
├── assets/images/
│   ├── logo/
│   │   └── parentcare-logo.png         Application logo
│   └── illustrations/                  Page illustrations and images
│
├── database/
│   ├── schema.sql                      Full database schema (DDL + seed data)
│   ├── seed.sql                        Seed data only (for existing schemas)
│   ├── schema-updates.sql              Complete Supabase schema export
│   └── database.js                     JS schema reference (Node.js compatible)
│
├── backend/
│   ├── server.js                       Express server (SMS via Twilio)
│   └── .env                            Twilio credentials (DO NOT commit)
│
└── _archive/                           Archived/duplicate files
    ├── Duplicates/                     Older versions of dashboard files
    ├── root-images/                    Duplicate images from project root
    └── TODO/                           Empty placeholder files
```

---

## Getting Started

### Prerequisites

- A modern web browser
- [Node.js](https://nodejs.org/) v18+ (for the SMS backend only)
- A [Supabase](https://supabase.com) project with the schema applied
- (Optional) A [Twilio](https://www.twilio.com) account for SMS reminders
- (Optional) An [EmailJS](https://www.emailjs.com) account for email notifications

### Frontend (Static Files)

The frontend is entirely static HTML files. Open `index.html` in a browser to view the landing page, or serve the project folder with any HTTP server:

```bash
# Using Python
python -m http.server 8080

# Using Node.js (npx)
npx serve .
```

### Database Setup

1. Create a Supabase project at [app.supabase.com](https://app.supabase.com)
2. Run the SQL in `database/schema.sql` in the Supabase SQL Editor to create all tables
3. Run `database/seed.sql` to populate demo data (optional)
4. Update the Supabase URL and anon key in all HTML files (search for `SUPABASE_URL` and `SUPABASE_ANON_KEY`)

### Backend SMS Service

```bash
# Install dependencies
npm install

# Configure Twilio credentials in backend/.env
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_PHONE_NUMBER=+1234567890

# Start the server
npm start
# or
npm run dev
```

The SMS server runs on `http://localhost:3000` with the following endpoints:

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/send-sms` | Send SMS reminder. Body: `{ "name": "...", "date": "...", "phone": "082..." }` |
| GET | `/health` | Health check |

---

## Database Schema

The database uses Supabase (PostgreSQL) with the following tables:

### Core Tables (pre-existing)
| Table | Description |
|-------|-------------|
| `babies` | Child records (name, ID number, DOB, gender) |
| `parents` | Parent accounts (name, email, password hash, phone) |
| `staff` | Clinic staff accounts (name, staff number, email) |
| `admin_users` | Admin accounts |

### Health Tracking Tables
| Table | Description |
|-------|-------------|
| `growth_records` | Weight, height, MUAC measurements per visit |
| `immunisations` | Vaccine records (vaccine, route, batch, date) |
| `development_screenings` | Milestone checklists (JSONB checks array) |
| `clinic_visits` | Visit summaries and notes |
| `clinical_notes` | Observations, actions, follow-up dates |
| `oral_health` | Oral health findings and follow-ups |
| `vitamins` | Vitamin A and deworming records |
| `medication_stock` | Medication inventory levels |
| `medication_usage` | Medication dispensing records |
| `medication_movements` | Stock movement tracking |

### Relationship Tables
| Table | Description |
|-------|-------------|
| `baby_parents` | Many-to-many link between babies and parents |

### System Tables
| Table | Description |
|-------|-------------|
| `audit_logs` | Action audit trail |
| `notifications` | User notifications |
| `system_settings` | Application configuration |
| `user_sessions` | Session management |

---

## Authentication Flow

### Parent Authentication
1. **Registration** (`register.html`): Creates a Supabase Auth account + inserts into the `parents` table with SHA-256 hashed password + sends welcome email via EmailJS
2. **Login** (`parent-login.html`): Queries `parents` table by email, compares SHA-256 hash of entered password with stored `password_hash`
3. **Session**: Stored in `localStorage` as `parentcare_user_session` with 24-hour expiry

### Nurse Authentication
1. **Login** (`nurse-login.html`): Queries `staff` table by `staff_number`, compares password in plain text
2. **Session**: Stored in `localStorage` as `currentStaff`

---

## Important Notes

> **The Supabase database is currently paused.** The free-tier Supabase project has been paused due to inactivity. To resume:
> 1. Log in to [app.supabase.com](https://app.supabase.com)
> 2. Select the ParentCare project
> 3. Click **"Restore project"** in the project settings
> 4. All data and schema remain intact — no data has been lost
>
> Until the database is restored, all features requiring Supabase (login, registration, data queries, dashboard charts, child registration) will not function. Static pages (landing page, info page, forgot password) will still load normally.

### Supabase Configuration

The Supabase URL and anon key are embedded in each HTML file. If you fork or deploy this project, update these values in every file that contains `SUPABASE_URL` and `SUPABASE_ANON_KEY`:

- `index.html`
- `nurse-index.html`
- `pages/auth/parent-login.html`
- `pages/auth/nurse-login.html`
- `pages/auth/register.html`
- `pages/parent/dashboard.html`
- `pages/parent/dashboard-advanced.html`
- `pages/parent/child-dashboard.html`
- `pages/nurse/dashboard.html`

### Security Considerations

- Parent passwords are hashed client-side with SHA-256 (CryptoJS). For production, use server-side bcrypt hashing via a Supabase Edge Function or API.
- Nurse passwords are compared in **plain text** — this should be upgraded to hashed password comparison.
- The `backend/.env` file contains live Twilio credentials. **Never commit this file to a public repository.**
- Session data is stored in `localStorage`, which is vulnerable to XSS attacks. Consider using HTTP-only cookies for production.
- The Supabase anon key is exposed in client-side HTML files, which is standard for Supabase but means Row Level Security (RLS) policies should be configured on the Supabase dashboard.

---

## Known Issues

- `pages/parent/dashboard-advanced.html` (WHO growth standards version) is not linked from any page in normal navigation. Access it directly or add a link from the main dashboard.
- The `forgot-password.html` page is a static UI mockup — password reset functionality is not implemented.
- The `info.html` page has no navigation links back to the main application.
- Most images in `assets/images/illustrations/` are currently unused by any HTML page.

---

## License

ISC
