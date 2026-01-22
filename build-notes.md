# Controlled Evaluation of AI Coding Assistants

## Overview

This project is a structured, evidence-based evaluation of multiple AI coding assistants using identical prompts and controlled scoring criteria. Rather than subjective preference or anecdotal impressions, the project demonstrates how different models perform across **specific engineering task categories**, and how to select the *right tool for the job*.

The outcome is both:

* A **decision-support tool** (simple web UI)
* A **case study** showcasing analytical thinking, prompt discipline, and engineering judgment

This project is intentionally minimal in implementation and maximal in clarity.

---

## Objectives

* Evaluate AI coding assistants under controlled conditions
* Compare outputs using identical prompts
* Score results based on clarity, correctness, scope control, and engineering judgment
* Produce a defensible recommendation framework
* Avoid unnecessary complexity, tooling, or frameworks

---

## Tools Evaluated

* **ChatGPT**
* **Claude**
* **DeepSeek**

No tool was modified, tuned, or prompted differently.

---

## Methodology

1. A single prompt is defined per test
2. The *exact same prompt* is issued to all tools
3. Responses are captured verbatim
4. Outputs are evaluated against explicit criteria
5. A winner is selected *per task category*, not globally

This avoids the common error of treating AI tools as universally good or bad.

---

## Test Structure

Each test follows this schema:

* **Test ID**
* **Category** (e.g. Bug Fixing, HTML/CSS, JavaScript)
* **Prompt** (unchanged across tools)
* **Responses** (raw output)
* **Scoring & Notes**

---

## Tests Conducted

### Test ID: bugfix_1

**Category:** Bug Fixing

**Prompt:**

> Fix the function so it does NOT mutate the original array. Explain the change you made.

**Key Findings:**

* All tools identified array mutation correctly
* ChatGPT provided the clearest conceptual explanation
* DeepSeek added useful alternatives but slightly over-scoped
* Claude was correct but minimal

**Winner:** ChatGPT

---

### Test ID: HTML-01

**Category:** HTML / CSS

**Prompt:**

> Build a mobile-first, responsive product card using semantic HTML and modern CSS (Flexbox). Include hover effects and truncate the description after two lines.

**Key Findings:**

* Claude adhered strictly to scope and semantics
* ChatGPT produced clean, scalable HTML/CSS with strong explanation
* DeepSeek added JavaScript and external libraries beyond scope

**Winner:** Claude

---

### Test ID: JS-01

**Category:** JavaScript Utilities

**Prompt:**

> Implement a reusable debounce function and explain how it works.

**Key Findings:**

* ChatGPT balanced clarity, correctness, and restraint
* DeepSeek over-delivered with full demos and scope expansion
* Claude was correct but less instructional

**Winner:** ChatGPT

---

## Decision Tool

A lightweight HTML/JavaScript interface was built to surface recommendations based on task type.

### Characteristics

* No frameworks
* No build step
* No external dependencies
* Fully readable in one file

The UI allows a user to:

1. Select a task category
2. View the recommended AI tool
3. See the evidence behind the recommendation

This reinforces the idea that *tool choice is contextual, not ideological*.

---

## Design Philosophy

* **Restraint over flash**
* **Evidence over opinion**
* **Judgment over automation**

The project intentionally avoids React, Tailwind, databases, or analytics. The focus is thinking, not tooling.

---

## What This Project Demonstrates

* Prompt discipline
* Comparative evaluation skills
* Ability to reason about AI output quality
* Understanding of scope control and overengineering
* Product judgment

This is not a tutorial project. It is a *decision artifact*.

---

## Limitations

* Small sample size (intentionally)
* Subjective scoring (but explicit)
* Focused on coding tasks only

These limitations are acknowledged rather than hidden.

---

## Future Extensions (Optional)

* Add more task categories
* Introduce weighted scoring
* Store results as JSON
* Add versioning across model updates

All extensions are optional and deliberately excluded from the core implementation.

---

## Final Takeaway

There is no universally “best” AI coding assistant.

There is only:

> **The best tool for a specific task, evaluated under controlled conditions.**

This project demonstrates how to reach that conclusion responsibly.

---

## Author

**Oluwasina Asaolu**

2026