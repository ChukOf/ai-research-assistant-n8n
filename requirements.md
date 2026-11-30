# Requirements Specification

## 1. Project Description

The AI Research Assistant is an n8n-based workflow that retrieves academic research papers from arXiv and uses a locally hosted Ollama model to generate summaries. The workflow accepts a topic through a webhook and returns a consolidated text report.

## 2. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Accept an HTTP POST request through the `research-topic` webhook. | High |
| FR-02 | Extract the research topic from the request input. | High |
| FR-03 | Query the arXiv API using the submitted topic. | High |
| FR-04 | Request up to five results, beginning at result offset zero. | High |
| FR-05 | Parse the XML response returned by arXiv. | High |
| FR-06 | Extract paper title, abstract, author names, and link/identifier. | High |
| FR-07 | Send paper information to the Ollama generation endpoint. | High |
| FR-08 | Use the configured `phi` model with non-streaming generation. | High |
| FR-09 | Request three summary bullet points, a key contribution, and a real-world application. | High |
| FR-10 | Assemble model responses into a consolidated report. | High |
| FR-11 | Return the report as plain text named `report.txt`. | High |

## 3. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | The workflow should use clearly named nodes that communicate each processing stage. |
| NFR-02 | The workflow should use a locally hosted model for inference through Ollama. |
| NFR-03 | The workflow should produce a readable, consistently structured text report. |
| NFR-04 | The workflow should use standard HTTP communication for external and local service requests. |
| NFR-05 | The workflow should be maintainable through n8n's visual workflow editor and its JavaScript Code nodes. |
| NFR-06 | The workflow should not require users to manually parse the arXiv XML response. |
| NFR-07 | The project documentation should identify prerequisites, configuration, limitations, and usage steps. |

## 4. Assumptions

- The n8n instance is installed and accessible.
- The machine running Ollama has the configured `phi` model available.
- The arXiv API is reachable over the internet.
- The n8n runtime can reach the Ollama API at the configured address.
- In the provided workflow, `host.docker.internal` is used to reach the host machine from a Docker-based n8n environment.
- The request supplies a research topic in a format the workflow can read.
- arXiv returns records in the expected Atom/XML structure.
- The AI summary is generated from the paper information provided to the model; the workflow does not independently verify the summary.

## 5. Project Scope

### In Scope
- Webhook input for a research topic.
- Searching arXiv.
- Retrieving up to five results.
- Parsing XML.
- Extracting paper metadata.
- Generating summaries through Ollama.
- Combining summaries into a text report.
- Returning a downloadable plain-text response.

### Out of Scope
- Full-text PDF downloading and analysis.
- User registration and authentication.
- Persistent database storage.
- Advanced relevance ranking.
- Citation verification.
- A separate web or mobile front end.
- Guaranteed factual verification of AI-generated content.

## 6. External Interfaces

### arXiv API
- Endpoint: `http://export.arxiv.org/api/query`
- Query parameter: `search_query=all:<topic>`
- Query parameter: `start=0`
- Query parameter: `max_results=5`

### Ollama API
- Endpoint configured in the workflow: `http://host.docker.internal:11434/api/generate`
- Method: POST
- Model: `phi`
- Streaming: disabled (`false`)

### Webhook
- Method: POST
- Path: `research-topic`
- Expected topic field: `body.topic` or `topic`

## 7. Acceptance Criteria

The project meets its documented functional goals when a valid topic can be submitted to the webhook, the workflow can retrieve and parse arXiv records, paper information can be sent to the configured Ollama model, and a consolidated text report can be returned. These criteria should be verified by running the workflow in the target environment; runtime verification is not claimed by this documentation package.
