# templates-lab

Organization dedicated to building and maintaining reusable **development templates**: production-ready starting points that solve, from day one, the decisions that normally get repeated on every new project.

## What you'll find here

Each repo in this organization is a standalone template, focused on a specific stack or project type, typically covering:

- **Architecture** — folder structure, layers, patterns (hexagonal, modular monolith, microservices, etc.) suited to the project type.
- **Tooling** — linting, formatting, dependency management, pre-commit hooks.
- **CI/CD** — base pipelines (build, test, lint, deploy) ready to adapt.
- **Testing** — unit/integration test setup and examples from the start.
- **Infrastructure** — Dockerfiles, IaC, or base manifests where applicable (k8s, Terraform, etc.).
- **Documentation** — commit conventions, contribution guide, architecture decision records (ADRs).

## How to use a template

1. Pick the repo that best fits the project you're starting.
2. Use "Use this template" on GitHub (or `degit`/clone + git reinit) to generate a new repo from it.
3. Adjust the project-specific bits (name, domain, environment variables) and get started.

## Conventions

- Each template is self-contained: it can be cloned and run without depending on other templates in this organization.
- Non-trivial architecture changes or decisions are documented in the repo itself (README or `docs/adr` folder).
