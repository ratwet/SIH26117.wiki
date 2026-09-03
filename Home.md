Welcome to the SIH26117 wiki!
# MRPL Sovereign On-Premise Agentic AI Workbench
**Competition:** Smart India Hackathon (SIH) 2026  
**Organization:** Mangalore Refinery and Petrochemicals Limited (MRPL)  
**Problem Statement ID:** 26117  
**Category:** Software | **Theme:** Smart Automation  
**System Classification:** Air-Gapped, Self-Hosted, Sovereign Industrial AI Workbench  

---

## 1. Executive Summary & Problem Context

Refineries, PSUs, defense manufacturing units, and critical infrastructure organizations generate large amounts of sensitive, confidential information, including Piping & Instrumentation Diagrams (P&IDs), inspection reports, approval notes, internal code, and unreleased designs. Due to strict confidentiality, regulatory, and corporate policies, this data cannot be processed using public cloud AI services (e.g., ChatGPT, Claude, Codex).

The **MRPL Sovereign On-Premise Agentic AI Workbench** provides a fully local, self-hosted, air-gapped alternative running on organizational infrastructure. It utilizes open-weight multimodal models to execute multi-step agentic workflows, perform local RAG knowledge retrieval, execute code in isolated sandboxes, and generate tangible deliverables (`.docx`, `.xlsx`, `.pptx`, `.py`) while offering verifiable technical proof of zero outbound network egress.

---

## 2. Core Project Objectives

1. **Air-Gapped Data Sovereignty:** Guarantee zero external network calls during runtime, backed by visible network monitoring evidence.
2. **Dynamic Multi-Model Routing:** Automatically select specialized open-weight models based on task type (e.g., Coder models for code execution, Vision LLMs for scanned PDFs/diagrams, Reasoning LLMs for analysis)[cite: 1].
3. **Agentic Workflows:** Implement multi-step task planning, local tool calling, error recovery, and loop safety limits[cite: 1].
4. **Tangible Artifact Generation:** Output structured Word approval notes, Excel sheets, PowerPoint presentations, and validated code rather than simple chat responses[cite: 1].
5. **Grounded Local Knowledge Base:** Integrate local SOPs, manuals, and technical correspondence via an air-gapped RAG architecture with exact source citations[cite: 1].
6. **Sandboxed Code Execution:** Isolate AI-generated scripts in a restricted Docker sandbox container with CPU/RAM caps and disabled network access[cite: 1].

---

## 3. Prioritized System Requirements

### 3.1 Functional Requirements (MoSCoW Matrix)

* **FR-01 (Must Have): Local Inference Subsystem**  
  Self-hosted model serving via Ollama supporting multiple open-weight models loaded dynamically[cite: 1].
* **FR-02 (Must Have): Dynamic Model Router**  
  Heuristic and intent-based routing to direct incoming requests to specialized model capabilities (Code, Vision, Reasoning, Small/Fast)[cite: 1].
* **FR-03 (Must Have): Agentic Execution Engine**  
  LangGraph state machine for multi-step execution, tool selection, observation, and state persistence[cite: 1].
* **FR-04 (Must Have): Isolated Code Sandbox**  
  Containerized code execution environment (Docker) enforced with no network connectivity and resource ceilings[cite: 1].
* **FR-05 (Must Have): Structured Artifact Builder**  
  Dedicated generation modules for `.docx` approval notes, `.xlsx` spreadsheets, and `.py` source scripts[cite: 1].
* **FR-06 (Must Have): Grounded Local RAG**  
  Vector retrieval store (ChromaDB/FAISS) with local embeddings (`nomic-embed-text`) providing cited answers over ingested MRPL SOPs[cite: 1].
* **FR-07 (Must Have): Multimodal & OCR Engine**  
  Optical Character Recognition (PaddleOCR) and Vision-LLM integration for processing scanned PDFs and engineering drawings[cite: 1].
* **FR-08 (Should Have): Execution Trace Summary**  
  UI timeline displaying high-level agent steps without exposing raw internal reasoning tokens[cite: 1].

### 3.2 Non-Functional & Security Requirements

* **NFR-01 (Sovereignty Verification):** 100% execution without external egress; provable via local packet capturing tools (`tcpdump`, `NetHogs`)[cite: 1].
* **SR-01 (Path & Tool Sandboxing):** Tool access restricted to whitelisted execution functions and bounded directory paths (`/workspace/outputs/`)[cite: 1].
* **SR-02 (Auditability):** Comprehensive audit logging recording user ID, timestamp, prompt, model selection, tool calls, and created files[cite: 1].

---

## 4. System Architecture & Repository Layout

### 4.1 High-Level Control & Data Flow

```text
[ User Interface ] ---> [ FastAPI Gateway / Router ] ---> [ LangGraph Agent Engine ]
                             |                                  |
                             +---> [ Ollama Model Server ]      +---> [ Local Tools ]
                                   ├── Reasoning Model                ├── OCR & Vision
                                   ├── Coder Model                    ├── RAG Vector Store
                                   └── Vision Model                   ├── Artifact Builder (.docx/.xlsx)
                                                                      └── Docker Sandbox (No Network)



----------------------------------------------------------------------------------------------------------------------------------------------
mrpl-sih-workbench/
├── backend/                        # Python FastAPI & Agent Logic
│   ├── api/                        # REST endpoints (chat, docs, models)
│   ├── agents/                     # LangGraph multi-step workflows
│   │   ├── router.py               # Logic to auto-select best LLM
│   │   ├── coder_agent.py          # Coding & sandbox interaction logic
│   │   └── inspector_agent.py      # Document analysis & Word generation
│   ├── tools/                      # Local tools the AI can use
│   │   ├── sandbox_executor.py     # Triggers Docker code execution
│   │   ├── file_io.py              # Secure local file read/write
│   │   ├── ocr_vision.py           # Handles scanned PDFs/Images
│   │   └── artifact_builder.py     # Generates .docx, .xlsx outputs
│   ├── rag/                        # Local Knowledge Base logic
│   │   ├── ingest.py               # Parses and embeds local SOPs
│   │   └── retrieve.py             # Vector search functionality
│   ├── config.py                   # Model paths and system configuration
│   └── requirements.txt            # Python dependencies
│
├── frontend/                       # Web Workbench User Interface
│   ├── src/                        # UI Components (Chat UI, File Uploads)
│   ├── public/                     # Static assets (MRPL branding)
│   └── package.json                # Frontend dependencies
│
├── sandbox/                        # Isolated Code Execution Environment
│   ├── Dockerfile.sandbox          # Minimal locked-down execution image
│   └── seccomp_profile.json        # Security policy blocking sandbox egress
│
├── data/                           # Local Storage (Excluded from Git)
│   ├── knowledge_base/             # Ingested MRPL SOPs and manuals
│   ├── vector_store/               # ChromaDB/FAISS persistent database
│   ├── workspace_in/               # Uploaded engineering documents
│   └── workspace_out/              # Final generated artifacts (.docx, .xlsx)
│
├── scripts/                        # Automation & Demonstration Scripts
│   ├── setup_env.sh                # Automated environment setup
│   ├── start_workbench.sh          # Boots Ollama, Backend, and Frontend
│   └── verify_sovereignty.sh       # Live network egress verification tool
│
├── docker-compose.yml              # Multi-container local orchestration
└── README.md                       # Installation and SIH Demonstration Guide