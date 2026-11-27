# JARVIS — Local AI Personal Assistant

**A modular, local-first AI assistant built with Python, Ollama and SQLite.**

JARVIS is an ongoing software engineering project exploring how a personal AI assistant can combine locally hosted language models, deterministic Python logic and persistent memory in a modular application.

Its central design principle is:

> **LOCAL BY DEFAULT. NETWORK ONLY WHEN EXPLICITLY REQUIRED.**

The project focuses on practical AI integration, memory management, application architecture, automation and reliable software behaviour.

---

## Overview

Rather than relying entirely on a language model, JARVIS combines AI-powered responses with conventional Python components responsible for specific tasks.

This hybrid approach allows different responsibilities to be handled by the components best suited to them:

- Language models for natural-language interaction and reasoning.
- Python logic for application control and deterministic operations.
- SQLite for persistent structured memory.
- Dedicated modules for file operations, commands and other capabilities.

The result is a modular assistant architecture designed to evolve incrementally.

## Key Capabilities

### Persistent Personal Memory
- Stores information in an SQLite database.
- Organises memories into categories.
- Supports saving, searching, updating and deactivating memories.
- Includes memory extraction and retrieval components.
- Explores preference handling and contradictory information.

### Local AI Integration
- Uses Ollama to run language models locally.
- Connects Python application logic to the locally hosted model.
- Keeps model configuration explicit.
- Separates language-model interaction from other application responsibilities.

### Command Processing
- Routes supported commands to dedicated Python logic.
- Includes utilities for mathematical operations, time-related commands, timers and notes.
- Uses controlled expression evaluation for mathematical input.

### File Operations
- Provides a dedicated file-routing component.
- Supports file discovery, reading, searching and locating content.
- Includes path validation and safeguards for file operations.

### Document and Project Generation
- Includes components for generating documents and presentations.
- Uses dedicated document-writing and design modules.
- Incorporates validation and checks into generation workflows.

### Optional Web Functionality
- Includes a web-routing component for selected information requests.
- Supports functionality such as search, weather, news and location-related queries.
- Network-dependent functionality is separate from the local-first core.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application logic and module integration |
| Ollama | Local language-model execution |
| SQLite | Persistent memory storage |
| SQL | Structured database operations |
| Git | Version control |
| PowerShell | Development and environment management |

## Architecture

JARVIS follows a modular architecture in which different components handle distinct responsibilities.

At a high level:

1. The user interacts with the main application.
2. The application processes the input and determines the appropriate handling path.
3. Dedicated Python modules handle commands, memory, files or other supported operations.
4. The local language model is used when AI-powered processing is required.
5. Persistent information is managed through the memory system and SQLite.
6. The application returns the resulting response.

For more detail, see [System Architecture](documentation/ARCHITECTURE.md).

## Engineering Principles

- **Local-first design:** Prefer local processing and explicitly separate network-dependent functionality.
- **Modularity:** Keep application responsibilities separated into maintainable components.
- **Deterministic logic:** Use conventional Python logic where predictable behaviour is preferable to model-generated output.
- **Persistent storage:** Use structured database storage for information that needs to survive application restarts.
- **Incremental development:** Build, test and improve functionality in manageable stages.
- **Validation:** Use dedicated checks and automated tests to improve reliability.

## Development Status

JARVIS is an actively evolving personal software project.

Current development focuses on improving memory intelligence, conversational reliability, modularity and the interaction between deterministic application logic and local language models.

The architecture and capabilities may change as development continues.

## Repository Contents

This public repository is a curated project portfolio containing selected materials such as:

- Architecture documentation
- Project screenshots
- Design and workflow diagrams
- Reviewed code examples
- Development documentation

It intentionally does not contain the complete private application source code.

## Screenshots and Demonstrations

Screenshots and selected demonstrations will be added as the portfolio develops.

## About the Project

JARVIS is an independent software development project built to explore practical applications of local AI.

It combines interests in Python development, database management, software architecture and language-model integration into one evolving application.

---

**Project:** JARVIS  
**Category:** Local AI / Personal Assistant  
**Primary Language:** Python  
**Architecture:** Modular, local-first  
**Status:** In active development


