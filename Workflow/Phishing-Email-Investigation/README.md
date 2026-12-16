# AI-Powered Phishing Email Investigation

## Project Overview

An AI-powered phishing email investigation workflow built using n8n, Ollama, Qwen and VirusTotal.

The objective is to automate initial phishing alert analysis and assist SOC analysts in identifying suspicious indicators.

## Technologies Used

- n8n – Workflow automation
- Ollama – Local LLM execution
- Qwen 2.5 (1.5B) – AI investigation
- VirusTotal API – URL reputation checks
- Gmail – SOC notifications
- JavaScript – Data processing and validation

## Workflow Mechanism

1. Receive phishing email alerts through a webhook.
2. Extract sender, recipient, subject, email body and URLs.
3. Submit extracted URLs to VirusTotal.
4. Send alert information to Qwen for AI investigation.
5. Validate the AI-generated investigation report.
6. Identify unsupported AI claims and missing information.
7. Generate a structured SOC investigation report.
8. Send the final report to the analyst through Gmail.

## Key Features

- Automated phishing alert processing.
- URL reputation enrichment.
- Local AI-powered investigation.
- AI output validation.
- Detection of unsupported claims.
- Automated SOC reporting.
- Analyst review notification.

## Security Considerations

AI findings are not treated as ground truth. VirusTotal detections require analyst verification and do not independently prove compromise.

The workflow does not automatically block URLs or quarantine emails.

## Test Environment

Tested using synthetic phishing alert data and a public Safe Browsing test URL.

## Future Improvements

- Analyst approval workflow.
- Incident tracking.
- SIEM integration.
- Additional threat intelligence enrichment.
