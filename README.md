# Work Documentation Repository

[![Build & Deploy Documentation](https://github.com/thanA1412/my-docs/actions/workflows/ci.yml/badge.svg)](https://github.com/thanA1412/my-docs/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A production-ready, highly accessible centralized Knowledge Base and Standard Operating Procedure (SOP) repository built with **MkDocs** and **Material for MkDocs**.

The primary objective of this repository is: **Anyone with basic computer skills should be able to follow the documentation from start to finish without asking another person for help.**

---

## 🌟 Key Features

- 📱 **Responsive & Mobile-Friendly**: Fluid UI optimized for desktop, tablet, and mobile browsers.
- 🌓 **Light & Dark Mode**: Dynamic theme switching with system auto-detection support.
- 🔍 **Full-Text Instant Search**: Search headers, body text, and keywords instantly with search suggestions.
- 🧱 **Standardized 14-Section Document Template**: Ensures consistent structure across every single guide and SOP.
- 📊 **Mermaid Diagram Support**: Flowcharts and sequence diagrams rendered client-side directly from Markdown.
- 📋 **Task Lists & Interactive Checklists**: Track progress directly within procedure documentation.
- 🚀 **Automated CI/CD**: Automatic Markdown validation, strict link checking, and GitHub Pages deployment on push to `main`.

---

## 🛠️ Technology Stack

- **Site Generator**: [MkDocs](https://www.mkdocs.org/) (Python-based static site generator)
- **Theme**: [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- **Markup**: Extended Markdown (Pymdown Extensions)
- **Language**: Python 3.9+
- **Hosting**: GitHub Pages
- **Automation**: GitHub Actions

---

## 📂 Repository Structure

```text
work-documentation/
│
├── docs/                        # All documentation source files
│   ├── index.md                 # Homepage
│   ├── getting-started/         # Getting Started guides
│   ├── installation/            # Tool installation walkthroughs
│   │   ├── git.md
│   │   └── docker-desktop.md
│   ├── workflow/                # Operational workflows & SOPs
│   │   ├── cloning-repository.md
│   │   ├── pull-request.md
│   │   └── zabbix-adding-hosts.md
│   ├── tutorials/               # Step-by-step learning materials
│   ├── standards/               # Architectural & coding standards
│   ├── tools/                   # Internal tools & software guides
│   ├── troubleshooting/         # Issue resolution procedures
│   │   └── git-errors.md
│   ├── faq/                     # Frequently asked questions
│   ├── checklist/               # Operational verification checklists
│   ├── glossary/                # Terminology & definitions
│   ├── references/              # Third-party documentation & links
│   ├── images/                  # Static screenshot assets
│   └── assets/                  # Diagrams & downloadable templates
│
├── overrides/                   # Material theme customizations
│   └── main.html
│
├── .github/
│   └── workflows/
│       └── ci.yml               # Automated CI/CD pipeline
│
├── mkdocs.yml                   # MkDocs master configuration
├── requirements.txt             # Python dependencies
├── README.md                    # Project README
├── LICENSE                      # MIT Open Source License
└── .gitignore                   # Git exclusion rules
```

---

## 💻 Local Development Setup

### Prerequisites

- Python 3.9 or higher installed.
- Git installed on your local machine.

### Installation

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/thanA1412/my-docs.git
   cd my-docs
   ```

2. **Create and Activate a Virtual Environment**:
   ```bash
   # Windows (PowerShell)
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1

   # macOS / Linux
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

---

## 🚀 Running Locally

Start the MkDocs live-reloading dev server:

```bash
mkdocs serve
```

Open your web browser and navigate to:
[http://127.0.0.1:8000/](http://127.0.0.1:8000/)

Any edits saved in the `docs/` folder will automatically refresh in your browser in real-time.

---

## 🚢 Deployment

Deployment is fully automated using GitHub Actions.

- When changes are pushed to the `main` branch, the `.github/workflows/ci.yml` pipeline triggers automatically.
- The pipeline builds the site using `mkdocs build --strict` and deploys the static output to the `gh-pages` branch.

To trigger a manual build test locally:

```bash
mkdocs build --strict
```

---

## 📝 Writing Standard & Document Template

Every document added to this repository MUST strictly follow the 14-section template:

1. **Title**
2. **Purpose**
3. **Audience**
4. **Prerequisites**
5. **Basic Knowledge**
6. **Workflow Overview**
7. **Step-by-Step Guide**
8. **Expected Result**
9. **Verification**
10. **Common Errors**
11. **Troubleshooting**
12. **FAQ**
13. **Checklist**
14. **References**

---

## 🤝 Contribution Guide

1. Fork or branch from `main` (e.g., `feature/new-sop-guide`).
2. Add your Markdown document under the appropriate subdirectory in `docs/`.
3. Add your new page entry to the `nav` section in `mkdocs.yml`.
4. Test locally using `mkdocs serve`.
5. Submit a Pull Request targeting the `main` branch.

---

## 📄 License

This repository is licensed under the [MIT License](LICENSE).
