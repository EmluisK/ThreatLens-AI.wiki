# AD - Personal Log

---

## Week 6 - June 1, 2026
Implemented the iot_classifier.py service responsible for loading the LightGBM fusion model from ml_artifacts at startup and running inference via the classify() function. Updated the Alert model to add the malware_family column and make log_id nullable so IoT-sourced alerts can be stored without a linked log file. Added idempotent ALTER TABLE migrations to main.py so schema changes apply automatically on backend startup without requiring a manual migration step.

---

## Week 5 - May 9, 2026
Implemented the AI triage service that connects the Ollama local model to the FastAPI backend. Built the service layer that constructs the context window from surrounding log lines, sends the prompt to Ollama, and parses the structured JSON response back into the triage schema. Integrated the anomaly detection step into the log ingest pipeline so alerts are created automatically when a log is submitted. Worked with EI to wire all backend services together into a consistent end-to-end flow.

---

## Week 4 - May 9, 2026
Built the admin backend endpoints covering user listing, user deletion, log file management, and the audit log view. Coordinated with EI on the responsibilities split for the remaining admin and viewer routes to avoid overlap. Reviewed the AI service integration points with EK and SD and confirmed the contract between the triage endpoint and the Ollama client.

---

## Week 3 - April 14, 2026
Built the authentication system including password hashing with bcrypt, JWT token creation and decoding, and the OAuth2 login endpoint. Implemented the role-based access dependency used across all protected routes to enforce admin, analyst, and viewer permissions. Reviewed the full route structure with EI to confirm all endpoints follow the same auth pattern.

---

## Week 2 - April 8, 2026
Set up the FastAPI project structure including app configuration, database engine setup with SQLAlchemy, and the session dependency used across all routes. Defined the SQLAlchemy models for User, Log, Alert, and Triage. Discussed the schema design with EI and aligned on the relationships between tables and the nullable/required fields for each model.

---

## Week 1 - April 6, 2026
Attended the first team meeting at University Metropolitan Tirana. Agreed on the tech stack and project scope. Assigned alongside EI to set up the FastAPI project structure, design the PostgreSQL schema, and configure the database connection.
