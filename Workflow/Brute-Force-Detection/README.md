# AI-Powered Brute Force Detection and Incident Enrichment

## Project Overview

This project demonstrates an automated brute-force alert enrichment workflow using Splunk, n8n and Google Gemini.

It receives security alerts through a webhook, evaluates failed login activity against a configured threshold, enriches qualifying alerts using AI and sends an investigation report to SOC analysts.

## Technologies Used

- Splunk – Security alert generation
- n8n – Workflow automation
- Google Gemini 2.5 Flash – AI incident enrichment
- Gmail – SOC notifications
- JavaScript – Workflow processing
- MITRE ATT&CK – Attack technique mapping

## Workflow Mechanism

1. Receive security alerts through an n8n webhook.
2. Evaluate failed login attempts against a configured threshold.
3. Forward qualifying alerts to Google Gemini.
4. Generate an incident report containing source IP, severity, impact and investigation steps.
5. Include MITRE ATT&CK context and recommended actions.
6. Send the AI-enriched report to SOC analysts through Gmail.

## Key Features

- Automated security alert ingestion.
- Brute-force threshold evaluation.
- AI-based incident enrichment.
- MITRE ATT&CK mapping.
- Investigation recommendations.
- Automated email notifications.

## Security Considerations

AI-generated findings must be reviewed by a SOC analyst before taking response actions.

The workflow does not automatically block IP addresses or disable user accounts.

## Future Improvements

- Dynamic failed-login threshold evaluation.
- Threat intelligence enrichment.
- Analyst approval workflow.
- SIEM integration.
- Incident tracking and logging.
