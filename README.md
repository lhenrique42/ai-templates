# AI Templates

A curated collection of reusable **templates** and **boilerplates** designed to accelerate the development of AI‑powered projects. This repository provides ready‑to‑use examples for **agents**, **skills**, **prompts**, and **instruction sets**, making it easy to jump‑start your next AI application.

---

## Table of Contents

- [Overview](#overview)
- [Directory Structure](#directory-structure)
- [Getting Started](#getting-started)
- [License](#license)
- [Support](#support)

---

## Overview

The goal of **AI Templates** is to provide a **plug‑and‑play** foundation for common AI development patterns:

- **Agents** – reusable skeletons for autonomous or tool‑driven agents.
- **Skills** – modular functions that can be composed into agents.
- **Prompts** – well‑structured prompt templates with placeholders for dynamic data.
- **Instructions** – step‑by‑step guides and best‑practice documents.

---

## Directory Structure

```text
ai-templates/
│
├─ agents/        # Agent skeletons (e.g., react, planner, tool‑using agents)
├─ skills/        # Re‑usable skill modules, typically pure functions
├─ prompts/       # Prompt files with Jinja‑style placeholders
├─ instructions/  # Markdown guides for best practices and workflows
└─ README.md
```

- **agents/** – Contains starter code for different agent architectures. Each agent includes a README with usage notes.
- **skills/** – Small, isolated functions that can be imported by agents.
- **prompts/** – Prompt templates written in Markdown with `{{variable}}` placeholders for easy interpolation.
- **instructions/** – Best‑practice documents, such as code quality guidelines, agent development guidelines, etc.

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/lhenrique42/ai-templates.git
   cd ai-templates
   ```
2. **Choose a template** – Browse the sub‑folders and copy the relevant files into your project.

- Most templates rely on common AI tools such as copilot, claude and antigravity.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support

If you encounter any issues or have questions, feel free to open an issue on GitHub
