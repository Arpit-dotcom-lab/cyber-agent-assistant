# Cyber agent Assistant

**IBM University Engagement Project Submission**  
*“Exploring the Power of Agentic AI with IBM Cloud Orchestrate”*

- **Student:** Arpit Shahu
- **Project Title:** Cyber agent Assistant
- **Problem Statement:** Problem Statement 24 — AI Cybersecurity Awareness and Fraud Prevention Agent
- **Domain:** Cybersecurity & Digital Safety
- **Platform:** IBM watsonx Orchestrate + IBM Cloud (`au-syd` / Sydney)

## Included Files
- **`Cyber_Agent_Assistant_Final.pdf`** — 13-slide project presentation PDF with agent screenshots, custom cybersecurity illustration, and earned certificate.
- **`Problem_Statement_24.pdf`** — Problem Statement 24 specification (SB4UE Problem Statements 2026–27).
- **`IBM_SkillsBuild_Certificate_Arpit_Shahu.pdf`** — IBM SkillsBuild *Getting Started with Artificial Intelligence* certificate ([Verify on Credly](https://www.credly.com/badges/40698b92-cb3d-43bb-9d3c-aded7805a636)).
- **`Cyber_Agent_Assistant_Presentation.html`** & **`assets/`** — Source slides and embedded screenshots/illustrations.

## Core Capabilities
1. **Phishing Message Analysis** — Flags urgency, impersonation, mismatched sender cues, and OTP/credential requests in emails, SMS, and DMs.
2. **Suspicious URL Assessment** — Reviews submitted URLs as plain text for typosquatting, lookalike domains, unusual TLDs, and insecure HTTP links.
3. **Fraud Awareness Assistant** — Explains UPI/digital payment fraud, KYC scams, OTP theft, identity theft, and social engineering tactics.
4. **Security Recommendation Engine** — Provides actionable checklists for strong passwords, MFA/2FA, and account hardening.
5. **Structured Risk Summary & Guardrails** — Outputs `Low / Medium / High` risk ratings, Do/Don't actions, and official reporting guidance (`cybercrime.gov.in` / `1930`) without collecting real passwords, OTPs, or CVVs.

## IBM Cloud Instance Details
- **Service:** `watsonx Orchestrate-d4` (`au-syd` / Sydney, Trial plan)
- **Model shown on Trial workspace:** `GPT-OSS 120B — OpenAI (via Groq)` *(Problem Statement lists IBM Granite as mandatory tech stack; locked to `GPT-OSS 120B` on this Trial workspace)*
- **Agent Style:** `ReAct Core (Recommended)`
