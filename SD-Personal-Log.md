# SD - Personal Log

---

## Week 6 - June 1, 2026
Executed the full iot_malware_detection.ipynb training pipeline on the CIC-YNU-IoTMal dataset. Ran data cleaning, zero-variance feature removal, gain-based feature selection, and trained the LightGBM fusion model across all four architectures. Validated classification performance across all five malware families on the held-out test set. Exported iot_fusion_model.txt and iot_meta.json to backend/app/ml_artifacts/ and verified end-to-end classification against the live backend.

## Week 5 - May 9, 2026
Performed end-to-end validation from log ingest → anomaly detection → AI triage; refined prompts and documented recommended improvements.

- Work done: Ran end-to-end scenarios, compared AI triage outputs against expected structured schema, and proposed prompt refinements to increase clarity. Logged recommended changes for EK and EI.
- Next steps: Finalize prompt templates, add more testcases, and prepare a short demo of the triage flow for the next team review.

## Week 4 - May 9, 2026
Connected to a dev backend and implemented an initial Ollama integration prototype; validated basic triage outputs.

- Work done: Implemented a minimal Ollama client stub and configuration for local testing. Executed sample triage runs on uploaded logs and recorded outputs and issues (formatting, confidence calibration).
- Issues fixed / open: Resolved a model connection timeout by adjusting request timeouts; documented guidance for model container restart and logs.
- Next steps: Improve output stability and add retries and better error handling.

## Week 3 - April 14, 2026
Iterated prompt design to include surrounding log context and created example prompts/responses for unit tests and API contracts.

- Work done: Built example prompt cases (single-alert, multi-line context, noisy logs) and example JSON outputs. Wrote test descriptions for expected triage fields.
- Coordination: Shared examples with EI (backend endpoints) to align on contract and with EK for prompt tuning.
- Next steps: Integrate prompt tests into CI or a local test harness.

## Week 2 - April 8, 2026
Planned the prompt architecture and triage output schema; evaluated model choices and trade-offs for local deployment.

- Work done: Drafted initial prompt templates and defined required JSON fields for triage (severity, summary, indicators, confidence). Researched sample prompt strategies for log-context windows.
- Blockers / notes: Identified disk and memory needs for chosen models; logged recommended test dataset sizes.
- Next steps: Produce example prompt→response pairs for endpoint contract tests.

## Week 1 - April 6, 2026
Attended the project kickoff and accepted the AI Integration role. Began initial research into local LLM deployment options and Ollama requirements.

- Work done: Reviewed Ollama docs, noted system prerequisites (Docker, model sizes), and listed candidate models (Mistral, Llama-family). Created an infra checklist for local model hosting.
- Coordination: Discussed prompt architecture and output JSON schema with EK.
- Next steps: Define prompt output schema and propose triage JSON format to the team.

