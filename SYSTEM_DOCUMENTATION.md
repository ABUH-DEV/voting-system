# Online Voting System (Demo) — System Documentation

Version: 1.0
Last updated: 2025-09-25

NOTE: This is a client-side demo application for testing/learning. It is NOT secure for real elections. All data is stored in the browser’s localStorage.

Table of Contents
- Overview
- Architecture and Components
- Data Model (localStorage)
- Pages and User Flows
  - Voter App (index.html)
  - Admin Console (admin.html)
  - Aspirant Application (aspirants.html)
- UI/UX and Accessibility
- Setup and Running Locally
- Administration and Maintenance
- Security Considerations (Demo Limitations)
- Troubleshooting
- Future Improvements
- Appendix: Positions and Labels
- Screenshots (placeholders)

Overview
The Online Voting (Demo) simulates a simplified voting system:
- Voters can register, log in, and cast ballots for a set of positions.
- Aspirants can submit applications to vie for positions.
- Admin can log in, approve/reject aspirants, and view tallies and turnout.
- All data is stored in localStorage (no backend).

Architecture and Components
The system is a static web app with three main pages:
- index.html: Voter registration, authentication, and voting experience.
- admin.html: Admin authentication, tallies dashboard, and aspirant approvals.
- aspirants.html: Aspirant self-service application form.
- styles.css: Shared design tokens and UI components.

Key characteristics:
- Client-side only (HTML/CSS/JS); no server-side persistence.
- Data stored in localStorage under defined keys (see Data Model).
- Admin login is a client-side demonstration using SHA-256 password hashing in the browser and a local session object.
- Candidates list is dynamic: approved aspirants are merged into the static candidates per position.

Data Model (localStorage)
The app uses the following localStorage keys:
- kdvs_users (object):
  - Shape: { [voterId: string]: { password: string, phone?: string, county: string, sub: string, ward: string, polling: string, votes?: { [position]: candidateName }, voted: boolean, createdAt: ISODate, votedAt?: ISODate } }
  - Purpose: Store registered voter accounts and, after submission, their votes.

- kdvs_aspirants (object):
  - Shape: { [applicationId: string]: { id: string, name: string, position: PositionKey, manifesto?: string, status: 'pending'|'approved'|'rejected', createdAt: ISODate } }
  - Purpose: Store aspirant applications and their approval status.

- kdvs_admin_users (object):
  - Shape: { [username: string]: { passHash: sha256Hex, createdAt: ISODate } }
  - Purpose: Admin accounts (demo only). A default admin is created on first load.

- kdvs_admin_session (object):
  - Shape: { username: string, exp: numberEpochMs }
  - Purpose: Admin session storage (demo only). Expires after 8 hours by default.

Pages and User Flows
Voter App (index.html)
- Welcome section
  - Entry point with quick actions: Register, Login, Apply as Aspirant, and a footer link to Admin.
  - Screenshot placeholder: ![Welcome](./screenshots/welcome.png)

- Registration
  - Collects: ID (8 digits), password/confirm, optional phone, and boundary selections (County → Sub-county → Ward → Polling station).
  - CAPTCHA to deter accidental submissions.
  - Validations: ID format, password length, match, required boundary fields, CAPTCHA match.
  - On success: Voter is saved to kdvs_users; user is prompted to log in.
  - Screenshot placeholder: ![Registration](./screenshots/registration.png)

- Login
  - Requires ID and password. Validates ID length and credentials.
  - If already voted, user is shown a summary of final votes.
  - Screenshot placeholder: ![Login](./screenshots/login.png)

- Voting
  - Positions are shown as cards with candidate tiles.
  - Candidate list = Static candidates + approved aspirants from kdvs_aspirants.
  - Keyboard-accessible selection (Enter/Space). Visual selection state.
  - Must select a candidate for every position before proceeding.
  - Screenshot placeholder: ![Voting — Candidates](./screenshots/voting_candidates.png)

- Review
  - Shows a read-only summary of chosen candidates per position.
  - Actions: Edit votes or proceed to Rules.
  - Screenshot placeholder: ![Review](./screenshots/review.png)

- Rules & Final Submit
  - Requires user to accept rules before final submission.
  - On final submit, the votes are recorded in kdvs_users and voter is marked as voted.
  - Screenshot placeholder: ![Rules](./screenshots/rules.png)
  - Screenshot placeholder: ![Final Submit Success](./screenshots/final_submit.png)

- Done (Receipt)
  - Displays final votes and voter metadata (ID, boundary data).
  - Logout action returns to the Welcome view.
  - Screenshot placeholder: ![Done](./screenshots/done.png)

Admin Console (admin.html)
- Demo Authentication
  - Default credentials: admin / Admin@123 (created client-side on first visit).
  - Auth stores a demo session in kdvs_admin_session with an expiry.
  - Screenshot placeholder: ![Admin Login](./screenshots/admin_login.png)

- Dashboard
  - Stats: Registered voters, ballots submitted, turnout %.
  - Tally tables per position: Candidate vs. Votes, sorted by count.
  - Actions: Export CSV (tally data per voter), Clear Demo Data (voters only), Refresh, Logout.
  - Screenshot placeholder: ![Admin Dashboard — Stats](./screenshots/admin_dashboard_stats.png)
  - Screenshot placeholder: ![Admin Dashboard — Tallies](./screenshots/admin_dashboard_tallies.png)

- Aspirant Applications Management
  - Table of applications with Name, Position, Manifesto (short), Status (badge), Actions.
  - Actions: Approve/Reject. Approved names become available as candidates in the voter app.
  - Search box to filter by name or position.
  - Screenshot placeholder: ![Admin — Applications](./screenshots/admin_applications.png)
  - Screenshot placeholder: ![Admin — Approve Toast](./screenshots/admin_approve_toast.png)

Aspirant Application (aspirants.html)
- Aspirant form
  - Fields: Full name, Position, Manifesto.
  - On submit: Creates a new record in kdvs_aspirants with status=pending.
  - Admin reviews and can approve or reject.
  - Screenshot placeholder: ![Aspirant Apply](./screenshots/aspirant_apply.png)

UI/UX and Accessibility
- Shared styling (styles.css)
  - Design tokens: Colors, borders, and shadows for consistency.
  - Components: Buttons, ghost buttons, badges, cards, tables, grids.
  - Toast notifications: Non-blocking feedback for success/info/error states.

- Accessibility
  - Skip link to jump to main content.
  - Visible focus indicators for interactive elements.
  - Keyboard interaction for candidate selection (Enter/Space).
  - Mobile-friendly tap targets (44px min height).

- Responsiveness
  - Layouts adjust for small screens; buttons stack to full width.
  - Fixed background disabled for small screens to reduce scroll jank.

Setup and Running Locally
- Prerequisites: Any static server (e.g., XAMPP/Apache) or open directly in a modern browser.
- Suggested path (from your environment):
  - C:\xammp 2\htdocs\Online_Voting\voting-system
- Start:
  - Open http://localhost/Online_Voting/voting-system/index.html
  - Or double-click index.html to open in your browser (some features may require a server depending on browser security settings).

Administration and Maintenance
- Admin login (demo): admin / Admin@123
  - Change password by editing admin.html logic if desired (demo only).

- Export CSV (admin dashboard)
  - Downloads a CSV containing voter rows and their selections.

- Clearing demo data
  - Admin: “Clear Demo Data” removes kdvs_users. This resets registered voters and tallies.
  - Note: It does NOT remove kdvs_aspirants or admin users.

- Data backup
  - Since data is in localStorage, it is browser-specific. Use CSV export to backup votes.

Security Considerations (Demo Limitations)
- Client-only: All data resides in localStorage—can be edited by end users.
- No server-side validation or data integrity.
- Voter passwords are stored in plaintext in localStorage (demo only).
- Admin passwords are hashed client-side but stored and validated entirely on the client (not secure).
- Do NOT use in production or for real-world voting.

To make it production-ready, you would need:
- A secure backend (accounts, roles, encrypted storage, auditable logs).
- Strong authentication/authorization for admin and voters.
- Server-side validation and tallying.
- Anti-fraud measures, rate limiting, and integrity checks.

Troubleshooting
- I don’t see approved aspirants as candidates:
  - Ensure their status is set to approved in the Admin Applications table.
  - Refresh the voting page (index.html) and the admin page.

- CSV is empty or missing rows:
  - Ensure voters actually submitted (voted=true). Registration alone doesn’t add votes.

- Admin login not working:
  - Confirm the default credentials (admin / Admin@123) or clear kdvs_admin_users to recreate defaults.

- Data not persisting:
  - localStorage is per-browser and per-origin. Switching browsers or clearing site data resets everything.

Future Improvements
- Replace localStorage with a backend API and database.
- Real authentication (voter and admin) and sessions.
- Role-based access control; audit logs.
- Stronger validation, rate limiting, and tamper detection.
- Richer candidate profiles (avatars, party affiliation).
- Dark mode and internationalization.

Appendix: Positions and Labels
- president → President
- governor → Governor
- senator → Senator
- mp → Member of Parliament (MP)
- mca → Member of County Assembly (MCA)
- women → Women Representative
- pwd → People With Disability Representative
- youth → Youth Representative

Screenshots (placeholders)
Place your screenshots under ./screenshots and replace these placeholders:
1. Welcome: ![Welcome](./screenshots/welcome.png)
2. Registration: ![Registration](./screenshots/registration.png)
3. Login: ![Login](./screenshots/login.png)
4. Voting — Candidates: ![Voting — Candidates](./screenshots/voting_candidates.png)
5. Review: ![Review](./screenshots/review.png)
6. Rules: ![Rules](./screenshots/rules.png)
7. Final Submit Success: ![Final Submit](./screenshots/final_submit.png)
8. Done: ![Done](./screenshots/done.png)
9. Admin Login: ![Admin Login](./screenshots/admin_login.png)
10. Admin Dashboard — Stats: ![Admin Stats](./screenshots/admin_dashboard_stats.png)
11. Admin Dashboard — Tallies: ![Admin Tallies](./screenshots/admin_dashboard_tallies.png)
12. Admin — Applications: ![Admin Applications](./screenshots/admin_applications.png)
13. Admin — Approve Toast: ![Admin Approve Toast](./screenshots/admin_approve_toast.png)
14. Aspirant Apply: ![Aspirant Apply](./screenshots/aspirant_apply.png)
