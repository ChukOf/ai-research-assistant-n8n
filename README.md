# AI Research Assistant (n8n + Ollama)

## Overview

This project is an automated AI research pipeline that:

* Fetches research papers from arXiv
* Parses XML data into structured format
* Uses a local LLM (Ollama) to summarize papers
* Generates a clean multi-paper report

##  Tech Stack

* n8n (workflow automation)
* Ollama (local LLM inference)
* arXiv API
* JavaScript (data transformation)

##  Workflow

1. Webhook trigger
2. Fetch papers from arXiv API
3. Convert XML → JSON
4. Extract title, authors, abstract
5. Send to Ollama for summarization
6. Generate final formatted report

## 📸 Workflow Screenshot

<img width="1920" height="1080" alt="Screenshot (361)" src="https://github.com/user-attachments/assets/72ba0a2e-8eaa-4c7c-ba5d-155907de0dfe" />


##  Example Output

* AI-generated summaries of 5 research papers
* Structured report with:

  * Title
  * Authors
  * Summary
  * Link

##  Future Improvements

* Frontend UI (React)
* Search/filter papers
* Export to PDF
* Deploy as web app

##  How to Use

1. Import `n8n-workflow.json` into n8n
2. Run Ollama locally
3. Execute the workflow

This is the code I ran in the terminal to execute the workflow. I don't think
it's fully necessary, but it'll be here if you need it.

Invoke-RestMethod -Method POST `
  -Uri http://localhost:5678/webhook-test/research-topic `
  -ContentType "application/json" `
  -Body '{"topic":"AI in healthcare"}'

Built as a hands-on project to explore AI pipelines and automation.
