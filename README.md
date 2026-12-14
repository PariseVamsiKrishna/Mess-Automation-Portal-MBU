# MBU Mess Automation Portal — Frontend

A minimalist, responsive web portal for Mohan Babu University (MBU) students to configure automated daily hostel mess bookings via **SpaceBasic**.

* **Live Portal:** [parisevamsikrishna.github.io/Mess-Automation-Portal-MBU](https://parisevamsikrishna.github.io/Mess-Automation-Portal-MBU/)
* **Backend Repository:** [PariseVamsiKrishna/spacebasic-mess-Automation](https://github.com/PariseVamsiKrishna/spacebasic-mess-Automation)

---

## How the Project Works

1. **Configure Once in the Portal:**
   Enter your name, authenticate with SpaceBasic, pick your diet preference (**Vegetarian**, **Eggetarian**, or **Non-Vegetarian**), and toggle which meals (**Breakfast**, **Lunch**, **Dinner**) you want booked for each day of the week (Monday–Sunday).
2. **Secure Handoff to Backend:**
   Submitting the form sends your settings over **HTTPS** directly to the Vercel backend (`POST /api/register`). **No database keys or Supabase credentials exist in the frontend.**
3. **Automated Daily Booking:**
   The backend runs automatically **3 times a day** (**11:30 AM**, **2:10 PM**, and **7:30 PM IST**), checks tomorrow's SpaceBasic menu, matches your diet preference and weekly schedule, and submits the RSVP booking for you.

---

## Purpose of Collecting Email & Password

SpaceBasic login tokens (JWTs) expire every **20 days**.

* **Why Email & Password (Auto-Renew Mode):**
  If you choose **Email & Password**, the backend verifies your SpaceBasic login right away, extracts your User ID and Tenant ID automatically, and stores your password **encrypted server-side** using authenticated symmetric encryption (Fernet/AES). When your 20-day token is about to expire (within 12 hours) or is rejected, the backend automatically re-logs into SpaceBasic, saves a fresh 20-day token, and completes your meal booking without interruption.
* **DPDPA 2023 Consent:**
  Credentials mode requires explicitly checking the DPDPA 2023 consent box before submission.
* **Optional Manual Alternative (Bearer Token Mode):**
  If you prefer not to share your password, switch to the **Bearer Token** tab to paste your SpaceBasic User ID, Tenant ID, and JWT token manually. No password is stored in this mode (you simply update the token manually whenever it expires).

---

## How Our Backend Works

The frontend communicates solely with the serverless Python backend hosted on Vercel (`spacebasic-mess-Automation`):

1. **Registration Endpoint (`POST /api/register`):**
   * Enforces strict **CORS** so only the authorized frontend origin (`https://parisevamsikrishna.github.io`) can submit requests.
   * In **Credentials** mode, validates login against SpaceBasic (`SPACEBASIC_LOGIN_URL`), encrypts the password using a server-only `ENCRYPTION_KEY`, and saves the profile to Supabase.
   * In **Token** mode, clears any stored credentials and saves the manually provided token.
   * Writes to Supabase using `SUPABASE_SERVICE_ROLE_KEY` behind **Row Level Security (RLS)** so browser clients can never query the `users` table directly.
2. **Scheduled Booking Worker (`GET /api/index`):**
   * Triggered by Vercel Cron at **11:30 AM**, **2:10 PM**, and **7:30 PM IST** (protected by `CRON_SECRET`).
   * Refreshes expiring or rejected JWTs automatically for credential-mode users.
   * Calls SpaceBasic `GET /api/v3/messmanager/mealsmenu` for tomorrow's date in IST, scores meal options (`Non-Veg > Egg > Veg` fallback for Non-Vegetarian; `Egg > Veg` for Eggetarian; `Veg` only for Vegetarian), and submits `POST /api/v3/messmanager/rsvpmeal`.

---

## Frontend Features & Tech Stack

* **Theme System:** Switch between **Luxury Black & White** (`#F5F3EE` / `#FFFFFF` / `#171717` / `#B49A65`), **Obsidian Dark**, and **Minimal** themes via CSS variables (persisted in `localStorage`).
* **Responsive Design:** Two-column desktop workspace (`1024px+`) that adapts cleanly to tablets and single-column mobile day-cards (`360px+`) with `44px+` touch targets and zero horizontal overflow.
* **Live Controls & Feedback:** Live backend connectivity badge (`OPTIONS /api/register`), password & token visibility toggles, weekly schedule presets (`Select All`, `Weekdays`, `Clear All`), real-time **Automation Summary** card (meal count, diet, readiness, next IST run), and toast notifications.
* **Tech Stack:** Pure HTML5, CSS3, and Vanilla JavaScript (zero third-party runtime dependencies), deployed on **GitHub Pages**.

---

## Local Preview

```bash
git clone https://github.com/PariseVamsiKrishna/Mess-Automation-Portal-MBU.git
cd Mess-Automation-Portal-MBU
```

Open `index.html` in a browser (or serve locally). Note that live submissions require an origin permitted by the backend's `ALLOWED_ORIGINS` setting.
