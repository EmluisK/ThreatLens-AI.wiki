# EI - Personal Log

---

## Week 6 - June 1, 2026
Implemented the POST /ingest/iot endpoint that accepts a behavioral feature vector, runs classification through the IoT classifier service, and creates an Alert record with the predicted family and severity. Added the GET /ingest/iot/status endpoint that reports whether the LightGBM model artifacts are loaded. Implemented the severity mapping logic that derives alert severity from the predicted family and confidence score. Updated the admin audit log endpoint to include malware_family in its response payload.

---

## Week 5 - May 9, 2026
Implemented the analyst backend endpoints including alert listing, log retrieval by ID, triage history, and the alert triage submission endpoint. Built the viewer endpoints for the stats dashboard and read-only alert listing. Developed the external log ingest API endpoint at POST /ingest/logs that allows authenticated external applications to push log content directly to the platform, triggering anomaly detection automatically on arrival.

---

## Week 4 - May 9, 2026
Reviewed the backend endpoint spec for the Analyst and Admin routes. Planned the implementation approach for alert severity calculation, log parsing with enrollment checks, and triage submission handling. Coordinated with AD on responsibilities split for the admin and viewer backend work.

---

## Week 3 - April 14, 2026
Researched backend endpoint design for log ingestion and alert generation. Reviewed the database entry structure needed for alerts, logs, and triage history. Discussed validation requirements for role-based access with the team.

---

## Week 2 - April 8, 2026
Reviewed backend requirements for log ingestion and anomaly scoring endpoints. Began planning the data flow between the FastAPI backend and the PostgreSQL database. Discussed schema design with AD.

---

## Week 1 - April 6, 2026
Attended the first team meeting at University Metropolitan Tirana. Agreed on the tech stack and project scope. Assigned alongside AD to set up the FastAPI project structure, design the PostgreSQL schema, and configure the database.
