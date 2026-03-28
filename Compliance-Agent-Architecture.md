# Compliance Agent Architecture

The **CMMC AI Compliance Platform** is built on an agentic architecture that treats compliance as a dynamic, machine-orchestrated process rather than a static checklist.

## Core Agent Components

### 1. The Controller Agent (Orchestrator)
The Orchestrator is responsible for parsing the **OSCAL (Open Security Controls Assessment Language)** catalogs and breaking them down into actionable tasks. It manages the state of the overall assessment and delegating sub-tasks to specialized agents.

### 2. Evidence Harvester Agents
These specialized agents are configured via the **Model Context Protocol (MCP)** to interface with technical systems (e.g., AWS, GitHub, Jira, SIEMs).
- **Function**: Automatically pull evidence (logs, configuration snippets, screenshots).
- **Mapping**: Each piece of evidence is tagged with metadata that maps it directly to a CMMC Control ID (e.g., `AC.L1-3.1.1`).

### 3. Scoring & Logic Engine
This engine implements the **SPRS (Supplier Performance Risk System)** scoring methodology.
- **Input**: Assessment statuses (Implemented, Partially Implemented, Not Implemented).
- **Output**: A weighted score that accurately reflects the organization's compliance posture according to DoD standards.

## Workflow Integration via MCP

The platform leverages MCP to provide a unified interface for agents to interact with the compliance backend.

```python
# Example MCP Tool Definition for Assessment Submission
@mcp.tool()
def submit_assessment(control_id: str, status: str, comments: str):
    """
    Submits an assessment for a specific CMMC control.
    Status must be one of: 'Implemented', 'Partially Implemented', 'Not Implemented'.
    """
    # Logic to update the database and trigger score recalculation
    pass
```

## Data Flow Diagram

```mermaid
graph TD
    A[OSCAL Catalog] --> B[Orchestrator Agent]
    B --> C[Evidence Harvesters]
    C --> D[Technical Systems]
    D --> C
    C --> E[Evidence Repository]
    E --> F[Scoring Engine]
    B --> G[SSP/POAM Generator]
    F --> H[Compliance Dashboard]
```

## Design Principles
- **Machine-Readability**: All controls and evidence are stored in structured JSON/Markdown formats.
- **Traceability**: Every assessment must have linked evidence metadata for audit-readiness.
- **Scalability**: The system supports CMMC Levels 1 and 2, with an extensible schema for Level 3 and other NIST-based frameworks.