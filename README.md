# AI-Powered Phishing Email Investigation & SOC Automation

## Project Overview

This project demonstrates an AI-powered phishing email investigation workflow built using n8n. It automates the initial analysis of phishing alerts and helps SOC analysts investigate suspicious emails more efficiently.

The workflow combines VirusTotal URL reputation checks with a locally hosted Large Language Model (LLM) to generate an investigation summary and identify indicators that require further analyst review.

## Tools & Technologies

- **n8n** – Workflow automation
- **Ollama** – Local LLM execution
- **Qwen 2.5 (1.5B)** – AI-powered email analysis
- **VirusTotal API** – URL reputation analysis
- **Gmail** – Investigation report notifications
- **JavaScript** – Data processing and validation

## Workflow

1. Receive phishing alerts through a webhook.
2. Extract sender, recipient, subject, email body and URLs.
3. Submit extracted URLs to VirusTotal.
4. Send alert information to the local Qwen model for investigation.
5. Validate the AI-generated investigation report.
6. Identify unsupported AI claims and missing information.
7. Generate a structured SOC investigation report.
8. Send the final report through Gmail.

## Key Features

- Automated phishing alert processing.
- URL reputation checking using VirusTotal.
- Local AI-based phishing investigation.
- Validation of AI-generated findings.
- Detection of unsupported AI claims.
- Automated SOC investigation reports.
- Gmail notifications for analyst review.

## Important Security Considerations

The AI-generated analysis is not treated as ground truth. Validation checks are used to identify unsupported claims and ensure that alerts requiring further investigation are flagged.

VirusTotal detections are indicators and do not independently prove compromise.

The workflow does not automatically block URLs, quarantine emails or isolate endpoints. Human analyst review is required.

## Test Environment

The workflow was tested using synthetic phishing alert data and a publicly available Safe Browsing test URL.

The test results are for demonstration purposes and do not represent a confirmed real-world security incident.

## Future Improvements

- Analyst approval workflow.
- Incident tracking and logging.
- Integration with SIEM platforms.
- Automated enrichment using additional threat intelligence sources.

## Author

Cybersecurity / SOC Analyst

**Project Focus:** Security Operations Center (SOC), Phishing Investigation, AI and Security Automation.
