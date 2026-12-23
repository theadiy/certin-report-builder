# CERT-In Report Builder

A single-page tool for writing CERT-In style VAPT audit reports in the browser.
**Use it online:** https://theadiy.github.io/certin-report-builder/

- Fill in the engagement details, scope, team, tools and findings. Your work is saved in your browser only.
- **✨ Generate with AI:** describe a vulnerability in one sentence and an LLM fills in the finding: title, observations, CWE, CVSS 4.0, severity, recommendation and references. Add your API key under **⚙ AI Settings**. OpenAI, DeepSeek, Anthropic, Gemini, OpenRouter, Groq, Ollama and any OpenAI-compatible API are supported. The key stays in your browser and is never exported.
- **Business Risk Summary:** once every finding is entered, generate one short paragraph for management from all of them. Finding titles, severities, CWEs and short observations are sent to your AI provider, with web addresses, IPs, emails, the affected host and the client's full name masked. PoC notes and screenshots are not sent.
- Use **Generate Word Report** to download the report, or **Export JSON** to save your data.
