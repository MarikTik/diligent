# Diligent

**Diligent** is a student-focused web tool designed to streamline homework submissions—especially for courses that combine handwritten math, programming, and generated outputs.

The core idea is simple:  
**take the messy collection of scans, code files, and images that students already have, and turn it into a clean, submission-ready PDF.**

Diligent prioritizes reliability, transparency, and user control over opaque automation, while still leaving room for advanced personal workflows.

---

## Motivation

As a computer science student who also does a lot of mathematics, my typical homework submission workflow looks like this:

- Solve problems by hand → scan pages using a phone app  
- Write and run code → collect source files and outputs  
- Merge multiple PDFs  
- Upload to Gradescope  
- Manually map questions to pages  

While this process is manageable, it is repetitive and error-prone.  
Diligent was created to reduce friction **before** the submission step, producing a well-structured, deterministic submission artifact that is easy to upload and review.

---

## Core Features (Tier 1 – Public / Serverless)

Diligent’s first tier focuses on a clean, reliable submission-building experience:

- Upload scanned homework PDFs  
- Upload a directory, ZIP file, or Git repository containing code and assets  
- Filter files by extension or path (e.g. ignore build artifacts)  
- Render text files as readable PDF pages (preserving content, not screenshots)  
- Embed images directly into the PDF  
- Merge everything into a single submission-ready PDF  
- Preview page order before download  

This tier is designed to run in a serverless environment and does **not** require user accounts.

---

## Advanced Features (Tier 2 – Personalized Automation, Planned)

Future versions of Diligent explore optional, user-specific automation:

- **Email-based ingestion**  
  - Forward or send scanned PDFs via email  
  - Automatically build a submission from attachments  

- **Reminders and deadline tracking**  
  - Based on user-provided metadata or email parsing  

- **Submission metadata generation**  
  - Assist with question-to-page mapping  

- **Optional local automation tools**  
  - Experimental helpers for upload workflows (kept local for security and reliability)  

These features are intentionally separated from the core app to avoid fragile or opaque behavior.

---

## Design Philosophy

- **Deterministic outputs**  
  Same inputs → same PDF, every time.

- **User-controlled structure**  
  No assumptions about how assignments are organized.

- **Minimal required automation**  
  The tool helps *before* submission, not by taking control of accounts.

- **Incremental complexity**  
  Start simple, add power only where it is clearly beneficial.

---

## Tech Stack (Evolving)

The implementation is intentionally flexible and may evolve as the project grows.  
Current focus is on:

- A modern web framework (e.g. Next.js)  
- Client-side or lightweight serverless PDF generation  
- Git-based CI/CD with automated previews and production deployments  

Exact tooling choices are secondary to clarity, maintainability, and correctness.

---

## Project Status

🚧 **Early development / active design phase**

Initial focus:
- Core PDF merging pipeline  
- File filtering and ordering  
- Clean UI and predictable output  

Automation and integrations will be added incrementally.

---

## Why This Project Exists

Diligent is both:
- A **personal productivity tool** actively used during coursework  
- A **portfolio project** demonstrating end-to-end thinking:
  - problem identification  
  - system design  
  - automation trade-offs  
  - deployment and iteration  

---