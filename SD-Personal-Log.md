# SD - Personal Log

---

## Week 5 - May 9, 2026
Built the anomaly detection service using scikit-learn Isolation Forest to flag unusual lines in uploaded log files. Implemented feature extraction from log lines including error keyword weighting, IP address detection, and port references to improve detection accuracy. Developed the AI triage service that calls the local Ollama LLM, implemented JSON response parsing with fallback handling, and added a context window feature that passes the surrounding log lines to the model alongside the flagged line for more informed triage output.

---

## Week 4 - May 9, 2026
Continued refining the AI triage integration plan and the JSON schema for structured alert output from the Ollama model. Reviewed prompt validation approaches and discussed the triage flow with EK.

---

## Week 3 - April 14, 2026
Evaluated Ollama local deployment options and identified the most suitable model configuration for alert triage. Presented findings to the team and discussed how the triage panel will be embedded in the Analyst dashboard. Began planning the conversational alert engine logic.

---

## Week 2 - April 8, 2026
Started testing Ollama local deployment and reviewed available models. Drafted initial triage prompt structures for alert classification and began planning the JSON output schema for structured triage responses.

---

## Week 1 - April 6, 2026
Attended the first team meeting at University Metropolitan Tirana. Agreed on the tech stack and project scope. Assigned alongside EK to research Ollama local deployment and contribute to the prompt architecture and JSON output schema design for alert triage.
