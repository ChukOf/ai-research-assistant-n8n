# AI Research Assistant

An n8n workflow that automates academic paper discovery using the arXiv API and generates AI-assisted summaries with a locally hosted Ollama model.

## Project Overview

The AI Research Assistant accepts a research topic through an HTTP webhook, searches arXiv for up to five papers, parses the returned XML, extracts paper metadata, sends the paper information to Ollama, and combines the generated responses into a downloadable plain-text report.

The project is intended to support preliminary academic research and discovery. It does not replace reading the original papers or verifying scientific claims.

## Features

- Webhook-based research-topic input.
- Academic paper retrieval through the arXiv API.
- XML response parsing.
- Extraction of titles, abstracts, authors, and paper links.
- Local AI summarization through Ollama.
- Summary prompt requesting three bullet points, a key contribution, and a real-world application.
- Consolidation of generated summaries into a text report.
- Plain-text webhook response with filename `report.txt`.

## Workflow Architecture

`Webhook → Edit Fields → arXiv HTTP Request → XML → JavaScript Metadata Extraction → Ollama HTTP Request → JavaScript Report Assembly → Respond to Webhook`

See `docs/PROJECT_PLAN.md` for the detailed node-by-node architecture.

## Technologies Used

- n8n
- arXiv API
- XML
- JavaScript
- Ollama
- Phi model (`phi`)
- HTTP
- Docker-based local connectivity (in the configured setup)
- Git and GitHub

## Prerequisites

1. A running n8n instance.
2. Ollama installed and running.
3. The `phi` model downloaded in Ollama.
4. Internet connectivity to access arXiv.
5. If n8n runs in Docker, a network configuration that allows it to reach Ollama on the host. The exported workflow currently uses `host.docker.internal`.

## Installation and Setup

### 1. Install and start Ollama

Install Ollama using the official instructions: https://ollama.com/

Download the model used by the workflow:

```bash
ollama pull phi
```

Start the Ollama service if it is not already running. The workflow expects the Ollama API at port `11434`.

### 2. Start n8n

Use the installation method appropriate for your environment. For a Docker-based installation, consult the official n8n documentation: https://docs.n8n.io/hosting/installation/docker/

Confirm that n8n is running and accessible in your browser.

### 3. Import the workflow

1. Open n8n.
2. Use the workflow import option.
3. Select `workflow/ai-research-assistant.json`.
4. Review the imported nodes and connections.
5. Confirm that the Ollama URL is reachable from the n8n runtime.

### 4. Configure and activate

The exported workflow is marked inactive. Review the webhook and service configuration in your environment, save the workflow, and activate it if you intend to use the production webhook URL. Use the test webhook option when testing manually.

## Usage Guide

The workflow expects a POST request containing a topic. Example request body:

```json
{
  "topic": "artificial intelligence in healthcare"
}
```

Example using `curl` (replace the URL with the test or production webhook URL shown by your n8n instance):

```bash
curl -X POST "YOUR_N8N_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d "{\"topic\":\"artificial intelligence in healthcare\"}" \
  --output report.txt
```

The workflow searches arXiv, processes up to five records, sends paper information to Ollama, and returns the generated report as `report.txt`.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ff5db9a6-f6ea-4f0a-ab78-73ca2e21dcab" />


## Known Limitations

- The workflow requests up to five arXiv results.
- Summaries are based on the abstract/metadata supplied to the model, not a full-text PDF analysis.
- AI-generated summaries may omit context or contain inaccuracies and should be checked against the original paper.
- The workflow's exported JSON does not itself include the n8n or Ollama runtime.
- The workflow currently has no persistent database or user interface beyond the webhook.
- The current export does not establish that all failure cases have been handled.

## Future Enhancements

- Add explicit validation for missing or empty research topics.
- Add branches for no-result and API-failure conditions.
- Handle Ollama connection errors and missing model responses.
- Add configurable result counts and date filters.
- Support exporting reports as Markdown or PDF.
- Add optional full-text paper analysis.
- Store previous searches and summaries.
