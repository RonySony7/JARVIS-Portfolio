# JARVIS — System Architecture

## 1. Introduction

JARVIS is a modular, local-first personal AI assistant developed using Python, Ollama and SQLite.

The system combines a locally hosted language model with conventional application logic and specialised modules.

Instead of delegating every operation to an AI model, the application separates responsibilities so that deterministic operations can be handled directly by Python while language-model processing is used where it adds value.

The guiding principle is:

**LOCAL BY DEFAULT. NETWORK ONLY WHEN EXPLICITLY REQUIRED.**

This document describes the high-level architecture and the responsibilities of the main components.

---

## 2. Architectural Overview

The application is organised around several cooperating components.

| Component | Main responsibility |
|---|---|
| Main application | Entry point and application coordination |
| Ollama brain | Language-model interaction and conversational processing |
| Memory manager | Persistent memory operations |
| Memory intelligence modules | Memory extraction, analysis and retrieval |
| Command router | Handling supported utility commands |
| File router | Controlled file discovery and operations |
| Web router | Optional network-dependent information retrieval |
| Assignment engine | Document, presentation and project-generation workflows |
| Design system and writers | Formatting and file-generation operations |
| SQLite | Persistent structured data storage |

The components are separated to reduce unnecessary coupling and make individual areas easier to maintain and test.

---

## 3. High-Level Workflow

The following diagram illustrates the conceptual interaction between the user, application and its main subsystems.

```mermaid
flowchart TD
    A[User Input] --> B[Main Application]
    B --> C{Input Handling}

    C --> D[Command Router]
    C --> E[Ollama Brain]
    C --> F[File Router]
    C --> G[Web Router]
    C --> H[Assignment Engine]

    E --> I[Memory Intelligence]
    I --> J[Memory Manager]
    J --> K[(SQLite Database)]

    E --> L[Ollama Local Model]

    H --> M[Design System and Writers]

    D --> N[Application Response]
    E --> N
    F --> N
    G --> N
    H --> N
```

This is a conceptual view of the system, not a claim that every request passes through every component.

---

## 4. Main Components

### 4.1 Main Application

The main application provides the entry point for JARVIS.

Its responsibilities include:

- Starting the application.
- Coordinating the assistant's operation.
- Handling the primary interaction loop.
- Preparing components required during execution.

It acts as the integration point for the application's specialised modules.

### 4.2 Ollama Brain

The Ollama brain is responsible for language-model interaction and conversational processing.

Its responsibilities include:

- Communicating with locally hosted Ollama models.
- Preparing prompts and conversational context.
- Processing AI-generated responses.
- Coordinating memory-related operations.
- Handling selected personal-information and preference questions.

This component provides the connection between the application and its local language model.

### 4.3 Memory System

The memory system provides persistent storage and memory-related intelligence.

It consists of several cooperating modules.

**Memory Manager**

Responsible for database operations, including:

- Initialising the SQLite database.
- Saving memories.
- Retrieving stored information.
- Searching memories.
- Updating and deactivating records.
- Organising memories by category.

**Memory Extractor**

Responsible for identifying information that may be suitable for persistent storage.

**Memory Gate**

Determines when memory-related processing should be considered.

**Question Analyzer**

Analyses user questions to identify relevant characteristics, including memory-related questions, preferences and their subjects.

**Vector Memory**

Provides embedding-based memory functionality and similarity-search capabilities.

Together, these components explore a combination of structured database operations and semantic retrieval.

### 4.4 Command Router

The command router handles supported utility commands through dedicated Python logic.

Examples include:

- Mathematical calculations.
- Time-related commands.
- Timers.
- Notes.
- Opening supported applications.

The goal is to handle predictable operations without unnecessarily relying on language-model generation.

### 4.5 File Router

The file router provides a dedicated interface for file-related operations.

Its functionality includes:

- Listing files.
- Reading file content.
- Finding specific content.
- Searching files.
- Preparing content for summarisation.
- Applying path-related safeguards.

Separating file operations from conversational processing helps keep file access logic organised.

### 4.6 Web Router

The web router handles selected information requests that require network access.

Its functionality includes components for:

- Web search.
- Wikipedia information.
- News retrieval.
- Weather information.
- Local time and timezone information.
- Location disambiguation.

Network access is therefore an optional capability rather than a requirement for every interaction.

### 4.7 Assignment Engine

The assignment engine coordinates document, presentation and project-generation workflows.

Its responsibilities include:

- Managing generation workflows.
- Preparing file-generation plans.
- Applying document-generation rules.
- Checking word counts and content constraints.
- Validating project structures and code.
- Checking consistency across generated files.
- Supporting review and confirmation before saving.

Supporting modules handle document writing and presentation design.

---

## 5. Data Storage

JARVIS uses SQLite for persistent memory storage.

The memory manager provides the application-level interface to the database.

The database stores structured memory records, including information such as:

- Memory content.
- Memory category.
- Creation timestamp.
- Active or inactive status.

This provides persistent storage without requiring a separate database server.

Vector-based memory functionality is implemented separately from the core SQLite memory operations.

---

## 6. Local AI Integration

Ollama provides the local model execution layer.

The Python application communicates with the Ollama API running on the local machine.

The general interaction is:

1. The application prepares the required input.
2. Python communicates with the local Ollama service when model processing is needed.
3. The model generates a response.
4. The application processes the result and prepares its final output.

Model selection is controlled through application configuration.

This design keeps local model execution separate from the broader application architecture.

---

## 7. Design Principles

### Local-first execution
Local processing is preferred wherever practical. Network-dependent functionality is handled separately.

### Separation of responsibilities
Each major subsystem has a defined role, helping reduce coupling between application features.

### Deterministic processing
Predictable operations should use conventional application logic where appropriate instead of depending entirely on generated responses.

### Persistent and structured memory
SQLite provides a straightforward foundation for storing and managing information across sessions.

### Validation and reliability
Dedicated tests and validation logic are used to identify incorrect behaviour and improve application reliability.

### Incremental development
The system is developed in stages, allowing individual components to be improved without requiring a complete redesign.

---

## 8. Current Development Direction

JARVIS remains an active development project.

Current engineering priorities include:

- Improving memory retrieval and relevance.
- Handling preferences and contradictory information more reliably.
- Improving conversational consistency.
- Strengthening component integration.
- Expanding automated testing.
- Improving maintainability and documentation.

The architecture is expected to evolve as these areas develop.

---

## 9. Summary

JARVIS explores a hybrid approach to personal AI assistant development.

It combines local language-model execution with deterministic Python logic, structured persistent storage and specialised application modules.

The architecture is designed around one central idea:

**An effective AI assistant should not depend on a language model for everything. It should combine AI capabilities with reliable software engineering.**


