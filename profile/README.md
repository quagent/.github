# Quagent

### **Build Domain Agents, Not Fine-Tuned Models.**

> *Foundation models don't know your data. Quagent changes that.*

Quagent is an open-source, end-to-end solution for building, packaging, distributing, and running **domain agents** — AI agents specialized on your private knowledge base. No fine-tuning. No GPU cloisters. Just code.

---

## The Problem

Foundation models are broad and shallow. The moment a question depends on your contracts, your runbooks, or your codebase, a general model either guesses or refuses.

The usual answers both fall short. **Fine-tuning** is slow and expensive, and knowledge that changes weekly cannot live in model weights. **Ad-hoc RAG** is quick to prototype and miserable to operate — every team rebuilds the same chunking, embedding, and retrieval stack, and ends up with scripts that only run on the laptop that built them.

The gap isn't intelligence. It's **packaging and distribution**.

## The Solution

Think **Docker for AI agents**. Declare your agent in a `Quagentfile`, point it at your documents, and build. You get a portable, content-hashed `.qgt` artifact containing the frozen config, the vector index, the metadata store, and a locked dependency set. Publish it to a registry, and anyone who pulls it gets identical behavior.

| Reproducible | Private | Portable | Integrated |
| :--- | :--- | :--- | :--- |
| Content-hashed builds with frozen configs and locked dependencies | Ingestion, embedding, and retrieval run entirely on your machine | `.qgt` artifacts build once and run anywhere | MCP servers for VS Code, Cursor, Claude Code, and more |

## How It Works

Three commands. Your first domain agent is live.

### 1. Create Project
Scaffold a new domain agent project with standardized configuration.
```bash
$ quagent new my-agent
```

### 2. Add Data & Build
Drop in your PDFs, Markdown, and code. Quagent handles the indexing.
```bash
$ cp ~/docs/* data/
$ quagent build
```

### 3. Run & Integrate
Expose your agent via CLI or MCP server for VS Code, Cursor, and more.
```bash
$ quagent run my-agent
# or
$ quagent install vscode
```

---

## Who It's For

*   **Developers** who want a real, reproducible artifact out of their corpus — not a notebook.
*   **Platform teams** producing many agents for many departments, without rebuilding the pipeline each time.
*   **Privacy-constrained organizations** where the corpus cannot leave the building, and local execution is the entry requirement.

## Built for Every Industry

*   **Finance**: Instant answers from years of internal reports.
*   **Legal**: Specialized assistants for case law and contracts, running where privilege requires.
*   **Healthcare**: Clinical decision support from protocols that never leave the institution.
*   **Engineering**: Agents that understand your entire codebase — and why it's built that way.

## Key Repositories

*   **[quagent](https://github.com/quagent/quagent)**: The core framework and CLI tool.

---

<div align="center">
  <p>
    <strong>For teams who need AI grounded in private knowledge.</strong><br>
    Unlike fine-tuning or hosted RAG services, Quagent produces a portable, versioned artifact<br>
    that runs on your own infrastructure — so your knowledge stays yours, and your agents travel.
  </p>
  <p>
    We are building in public. Join us in shaping the future of agentic AI.
  </p>
  <p>
    <a href="https://quagent.ai">Website</a> •
    <a href="https://github.com/quagent">GitHub</a>
  </p>
</div>
