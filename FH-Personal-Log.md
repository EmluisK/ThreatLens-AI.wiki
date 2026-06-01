# FH - Personal Log

---

## Week 6 - June 1, 2026
Built the IoT Classifier component in the Admin dashboard including a model status indicator, a JSON feature payload textarea, a submit button, and a results panel showing the predicted family, confidence score, and per-class probability bars. Added the FamilyBadge component and a FAMILY column to the Audit Log table with distinct color coding per malware family. Updated the Analyst dashboard to surface the malware_family field on IoT-sourced alerts.

---

## Week 5 - May 9, 2026
Built all three role-based dashboards for the frontend. The Admin dashboard covers platform overview stats, user management with inline user creation and deletion, log file upload, and audit log view. The Analyst dashboard covers active alert listing with clickable rows, log explorer, triage console with AI response display, and triage history. The Viewer dashboard covers a read-only stats overview and a triaged alerts table. All pages follow the shared design system and connect to the backend via an Axios API service layer with JWT auth headers.

---

## Week 4 - May 9, 2026
Planned the full Analyst dashboard structure covering the six main pages. Reviewed Tailwind CSS patterns for each page and discussed the API integration approach with GZ.

---

## Week 3 - April 14, 2026
Began planning the Viewer dashboard UI with tabbed navigation using Tailwind CSS. Reviewed the Viewer role requirements and identified the components needed for the read-only alert and dashboard views.

---

## Week 2 - April 8, 2026
Reviewed Tailwind CSS component patterns for the Analyst-facing UI. Discussed frontend responsibilities with the team and confirmed scope for the dashboard builds alongside GZ.

---

## Week 1 - April 6, 2026
Attended the first team meeting at University Metropolitan Tirana. Agreed on the tech stack and project scope. Assigned alongside GZ to set up the React and Tailwind CSS project and scaffold the main pages including the Analyst and Viewer dashboards.
