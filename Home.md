Welcome to the SIH26117 wiki!
# MRPL Sovereign On-Premise Agentic AI Workbench
**Competition:** Smart India Hackathon (SIH) 2026  
**Organization:** Mangalore Refinery and Petrochemicals Limited (MRPL)  
**Problem Statement ID:** 26117  
**Category:** Software | **Theme:** Smart Automation  
**Deployment Infrastructure:** 3-Node Physical Offline Ubuntu LAN (Server, Admin, User)  

---

## 1. Executive Summary & Context

Refineries, PSUs, defense manufacturing units, and critical infrastructure organizations generate large amounts of sensitive, confidential information, including Piping & Instrumentation Diagrams (P&IDs), inspection reports, approval notes, internal code, and unreleased designs. Due to strict confidentiality, regulatory, and corporate policies, this data cannot be processed using public cloud AI services (e.g., ChatGPT, Claude, Codex).

The **MRPL Sovereign On-Premise Agentic AI Workbench** provides a fully local, self-hosted, air-gapped solution running on organizational infrastructure. The system is deployed across three physical Ubuntu Linux laptops connected via an isolated physical Ethernet switch with zero external network connectivity. It utilizes open-weight multimodal models to execute multi-step agentic workflows, perform local RAG knowledge retrieval, execute code in isolated Docker sandboxes, and generate tangible deliverables (`.docx`, `.xlsx`, `.pptx`, `.py`) while offering verifiable technical proof of zero outbound network egress.

---

## 2. Core Project Objectives

1. **Air-Gapped Data Sovereignty:** Guarantee zero external network calls during runtime, backed by visible network monitoring evidence.
2. **Dynamic Multi-Model Routing:** Automatically select specialized open-weight models based on task type (e.g., Coder models for code execution, Vision LLMs for scanned PDFs/diagrams, Reasoning LLMs for analysis).
3. **3-Node Physical Architecture:** Deploy across dedicated Ubuntu Server, Admin, and User nodes via an offline LAN switch.
4. **Isolated Proxy Gateway:** Bind Ollama LLM serving strictly to local loopback (`127.0.0.1`), routing all client traffic through an audited FastAPI gateway on `192.168.1.100:8000`.
5. **Agentic Workflows:** Implement multi-step task planning, local tool calling, error recovery, and loop safety limits.
6. **Tangible Artifact Generation:** Output structured Word approval notes, Excel spreadsheets, PowerPoint presentations, and validated code.
7. **Grounded Local Knowledge Base:** Integrate local SOPs, manuals, and technical correspondence via an air-gapped RAG architecture with exact source citations.

---

## 3. Physical 3-Node Network & Topology Specs

```text
               +-------------------------------------------------------+
               |  OFFLINE LOCAL ETHERNET SWITCH (Zero Internet WAN)    |
               +-------------------------------------------------------+
                                  |
         +------------------------+------------------------+
         | (192.168.1.100)        | (192.168.1.101)        | (192.168.1.102)
         v                        v                        v
+------------------+    +------------------+    +------------------+
| UBUNTU NODE 1:   |    | UBUNTU NODE 2:   |    | UBUNTU NODE 3:   |
| SERVER           |    | ADMIN / AUDIT    |    | USER WORKBENCH   |
| - FastAPI Gateway|    | - Egress Monitor |    | - Web UI Client  |
| - Ollama (127.0.1|    | - Audit Dashboard|    | - Doc Upload     |
| - LangGraph Core |    | - System Rules   |    | - Deliverable    |
| - Docker Sandbox |    +------------------+    |   Downloads      |
| - Vector DB      |                            +------------------+
+------------------+
-------------------------------------------------------------------------------------------------------------------------------------------
Ubuntu Netplan Configuration (/etc/netplan/01-sih-lan.yaml)
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      addresses:
        - 192.168.1.100/24 # .100 for Server Node, .101 for Admin Node, .102 for User Node
      routes: []           # NO default gateway = strictly offline OS kernel
      nameservers:
        addresses: []     # NO external DNS resolution configured
--------------------------------------------------------------------------------------------------------------------------------------------
Functional Requirements (MoSCoW Matrix)
FR-01 (Must Have): Local Inference SubsystemSelf-hosted model serving via Ollama supporting multiple open-weight models loaded dynamically.
FR-02 (Must Have): Dynamic Model RouterHeuristic and intent-based routing to direct incoming requests to specialized model capabilities (Code, Vision, Reasoning, Small/Fast).
FR-03 (Must Have): Agentic Execution EngineLangGraph state machine for multi-step execution, tool selection, observation, and state persistence.
FR-04 (Must Have): Isolated Code SandboxContainerized code execution environment (Docker) enforced with no network connectivity and resource ceilings.
FR-05 (Must Have): Structured Artifact BuilderDedicated generation modules for .docx approval notes, .xlsx spreadsheets, and .py source scripts.
FR-06 (Must Have): Grounded Local RAGVector retrieval store (ChromaDB/FAISS) with local embeddings (nomic-embed-text) providing cited answers over ingested MRPL SOPs.
FR-07 (Must Have): Multimodal & OCR EngineOptical Character Recognition (PaddleOCR) and Vision-LLM integration for processing scanned PDFs and engineering drawings.
FR-08 (Should Have): Execution Trace SummaryUI timeline displaying high-level agent steps without exposing raw internal reasoning tokens.
------------------------------------------------------------------------------------------------------------------------------------------
Non-Functional & Security Requirements
NFR-01 (Sovereignty Verification): 100% execution without external egress; provable via local packet capturing tools (tcpdump, NetHogs) on the Admin Node.
SR-01 (Path & Tool Sandboxing): Tool access restricted to whitelisted execution functions and bounded directory paths (/workspace/outputs/)[cite: 1].
SR-02 (Auditability): Comprehensive audit logging recording user ID, IP address, timestamp, prompt, model selection, tool calls, and created files[cite: 1].
---------------------------------------------------------------------------------------------------------------------------------------------
Project Monorepo Structure

mrpl-sih-workbench/
├── backend/                        # Python FastAPI & Agent Logic
│   ├── api/                        # REST endpoints (chat, docs, models, admin)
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
│   ├── src/                        # UI Components (Chat UI, File Uploads, Admin Panel)
│   ├── public/                     # Static assets (MRPL branding)
│   └── package.json                # Frontend dependencies
│
├── sandbox/                        # Isolated Code Execution Environment
│   ├── Dockerfile.sandbox          # Minimal locked-down execution image
│   └── seccomp_profile.json        # Security policy blocking sandbox egress
│
├── data/                           # Local Storage (Excluded from Git)
│   ├── knowledge_base/             # Ingested MRPL SOPs and manuals
│   ├── vector_store/               # ChromaDB persistent database
│   ├── workspace_in/               # Uploaded engineering documents
│   └── workspace_out/              # Final generated artifacts (.docx, .xlsx)
│
├── scripts/                        # Automation & Demonstration Scripts
│   ├── setup_lan_nodes.sh          # Static IP & Netplan network setup for Ubuntu
│   ├── start_workbench.sh          # Boots Ollama, Backend, and Frontend
│   └── verify_sovereignty.sh       # Live network egress verification tool
│
├── docker-compose.yml              # Multi-container local orchestration
└── README.md                       # Installation and SIH Demonstration Guide

--------------------------------------------------------------------------------------------------------------------------------------------
Complete Engineering Decision Ledger (ADR Log)

ADR-001 — Core System Architecture & Inference Stack: Use Ollama for local LLMs, FastAPI for REST API, LangGraph for orchestration, and Docker for code execution[cite: 1].

ADR-002 — Dynamic Model Routing Architecture: Heuristic and intent-driven router distributing requests across Coder, Vision, and General Reasoning models[cite: 1].

ADR-003 — Target Industrial Demonstration Scenarios: Focus on Inspection Processing, Sandboxed Calculation/Coding, P&ID Diagram Parsing, and SOP RAG Search[cite: 1].

ADR-004 — MVP Scope Locking (MoSCoW): Freeze core MVP features to Must-Have functional requirements for the 20-day sprint[cite: 1].

ADR-005 — Monorepo Folder Architecture: Standardize repository hierarchy isolating backend agents, web frontend, sandbox definitions, and scripts[cite: 1].

ADR-006 — Physical 3-Node Offline LAN Architecture: Deploy across three physical Ubuntu laptops connected via an offline Ethernet switch (Server, Admin, User)[cite: 1].

ADR-007 — Isolated Proxy Gateway & Zero-Gateway Netplan: Bind inference to loopback (127.0.0.1) on Server, proxy via FastAPI gateway on 192.168.1.100:8000, and strip default routes in Ubuntu Netplan[cite: 1].

------------------------------------------------------------------------------------------------------------------------------------------


I will continue it .............................soon.