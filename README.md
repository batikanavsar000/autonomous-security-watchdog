# 🛡️ Autonomous Security Watchdog

**Autonomous Security Watchdog** is an automated SecOps / DevSecOps workflow powered by **n8n** and a local LLM (**Ollama - Llama 3.2**). It automatically ingests raw security vulnerability scan outputs (e.g., container or application scans), parses them using a local AI model to evaluate severity, and triggers structured alerts for critical security findings.

---
![n8n Workflow](./workflow.png)

## 🚀 Features

- **Automated Scan Ingestion:** Accepts raw security scan reports containing CVE information and package details.
- **Local AI Analysis:** Utilizes **Ollama** running **Llama 3.2 (1B)** locally to parse, evaluate, and extract key security insights without sending sensitive data to external APIs.
- **Severity Evaluation:** AI acts as a defensive security analyst, categorizing issues into structured formats (`SEVERITY: <level> | SUMMARY: <details>`).
- **Conditional Alerting:** Evaluates the AI output and dynamically routes critical findings for high-priority notification handling.
- **Privacy & Cost-Efficient:** Runs completely on local infrastructure via n8n and local LLM endpoints.

---

## 🏗️ Workflow Architecture

[ Manual Trigger / Event ]
│
▼
[ Edit Fields (Raw Scan Data) ]
│
▼
[ HTTP Request (Ollama API - Llama 3.2:1b) ]
│
▼
[ If Node (Check for 'CRITICAL' Severity) ]
│         │
True │         │ False
▼         ▼
[ Alert Node ]  (End)

1. **Trigger:** Manual trigger (can be replaced with Webhooks, S3 events, or CI/CD pipelines).
2. **Scan Data Ingestion:** Receives raw scan logs containing CVE findings (e.g., `CVE-2024-3094`, `CVE-2023-44487`).
3. **AI Inference:** Sends prompt to local Ollama API endpoint (`http://127.0.0.1:11434/api/generate`).
4. **Conditional Logic:** Filters out non-critical alerts and isolates high-risk findings.
5. **Alert Generation:** Formats dynamic alert payload containing critical findings.

---

## 🧰 Prerequisites

Before importing and running this workflow, ensure you have the following installed:

- **[n8n](https://n8n.io/)** (v1.x or higher)
- **[Ollama](https://ollama.com/)** running locally on port `11434`
- **Llama 3.2** model downloaded:
  ```bash
  ollama pull llama3.2:1b

  git clone [https://github.com/batikanavsar000/autonomous-security-watchdog.git](https://github.com/batikanavsar000/autonomous-security-watchdog.git)
cd autonomous-security-watchdog

Make sure Ollama is running locally and serving the llama3.2:1b model:ollama run llama3.2:1b

## 📝 Example Output


Scan of webapp :
latest. Findings: CVE-2024-3094 CRITICAL xz-utils backdoor allowing remote code execution; CVE-2023-44487 HIGH nginx denial of service; CVE-2023-0286 MEDIUM openssl type confusion.


SEVERITY: CRITICAL | SUMMARY:
 A critical xz-utils backdoor was discovered, allowing remote code execution, making it a significant security vulnerability in the webapp:latest application.


 {
  "alert": "🚨 CRITICAL VULNERABILITY DETECTED! AI analysis: SEVERITY: CRITICAL | SUMMARY: A critical xz-utils backdoor was discovered..."
}

## 🧠 What I Learned

- **SecOps & DevSecOps Automation:** Building end-to-end event-driven security workflows using **n8n** to streamline vulnerability triaging and incident response.
- **Local LLM Integration:** Leveraging local AI models (**Ollama / Llama 3.2**) via HTTP APIs to analyze sensitive security logs without exposing data to third-party cloud providers.
- **Prompt Engineering for SecOps:** Crafting precise system prompts that force AI models to produce structured, deterministic output for reliable downstream filtering and alerting.
- **Context-Aware Alerting:** Applying conditional routing based on AI severity classifications to minimize alert fatigue and prioritize critical security threats.
- **AI-Driven Threat Triage:** Understanding how Generative AI can assist SOC analysts by instantly summarizing complex CVE findings into actionable insights.

---

## 👤 Author

**Batikan Avsar** — Computer Engineering student  
**GitHub:** [@batikanavsar000](https://github.com/batikanavsar000)