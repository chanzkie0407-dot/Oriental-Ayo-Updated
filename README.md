# O'Riental Ayo Wellness Spa Management System

A responsive static-site prototype that can be hosted on GitHub Pages.

## Run locally
Open `index.html` in a browser. Camera access generally requires HTTPS or localhost. GitHub Pages provides HTTPS.

## Demo accounts
- Admin: `admin` / `admin123`
- Receptionist: `receptionist` / `recep123`
- Therapist accounts: create them after signing in as Admin.

Change the demo passwords before testing with real business information.

## Included
- Separate Admin, Receptionist, and Therapist navigation
- Sales dashboard and transaction search by date
- Client names, returning/new client marker, optional contact information
- Multiple services per transaction, editable session duration, proportional price calculation
- Editable service base prices and home-service fee
- Therapist accounts, daily allowance, commission percentage and threshold tiers
- Clock-in and clock-out camera capture
- Therapist-only transaction/attendance views
- Rest-day, password-change, and transaction-correction request workflow
- Payroll estimate and browser print / Save as PDF payslip
- JSON backup and restore

## Important limitations before real-world use
This is a **static, browser-only prototype**, not a secure production payroll or attendance system.

1. **Data is local to one browser/device.** It does not sync between reception and therapists' personal phones. GitHub Pages hosts the files; it does not provide a database or cloud storage.
2. **Camera capture is not facial recognition or liveness verification.** It saves a photo snapshot only. Real face matching requires a secure backend and a suitable verification service, with consent and privacy safeguards.
3. **Passwords and role restrictions are not secure in a static site.** Browser JavaScript and localStorage can be inspected or modified. Therapist passwords cannot be guaranteed secret from a technically capable admin using the same device. Do not use real passwords or sensitive customer records in this prototype.
4. **Password-reset approval is a workflow demo.** For production, use server-side authentication and password hashing; never store a therapist's new password in a request record.
5. **Payroll is an estimate.** Commission tier behavior is implemented as the highest reached threshold amount, or percentage if no threshold is reached. Confirm the exact contract formula, deductions, rest-day rules, and cutoff handling before relying on payroll.
6. **Attendance auto-label:** a missing clock-in is displayed as “Rest Day / No clock-in” for the date. It should not be treated as an approved rest day without schedule validation.
7. **Transaction edit/delete authorization is only a demo check** and is not tamper-proof. A production system needs server-side authorization, audit logs, and approvals.

## Recommended production architecture
Keep this interface, then connect it to a backend (for example Supabase or Firebase) with:
- Auth and role-based access policies
- Cloud database for clients, services, transactions, attendance, requests, payroll and audit logs
- Secure storage for attendance evidence, with restricted retention
- Server-side commission and payslip calculations
- Per-therapist access rules enforced by the database, not just hidden UI
- Audit trail for every edit, delete, payroll adjustment and approval

Before production, confirm the exact commission rules for every therapist, whether packages get discounted, how overtime/home-service commissions work, and the required privacy/consent process for face photos.
