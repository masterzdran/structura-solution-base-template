# structura-solution-base-template

This repository provides a standardized base template for initializing new solution repositories across multiple technology stacks (React, Next.js, Python, .NET, etc.). It is designed for easy adaptation and extension, ensuring consistency and best practices for future solutions.

## Features

- **Consistent Project Structure:** Predefined folders for source code, tests, documentation, scripts, and package feeds.
- **Dev Container Support:** Includes a ready-to-use [devcontainer](.devcontainer/devcontainer.json) configuration for rapid onboarding and reproducible development environments.
- **CI/CD Ready:** Contains sample [GitHub Actions workflow](.github/workflows/github-actions.yml) and [Azure Pipelines configuration](.azure/azure-pipelines.yml).
- **Comprehensive .gitignore:** Supports multiple stacks and tools out of the box.
- **Analysis Tools Configuration:** See [.analisys-tools.yaml](.analisys-tools.yaml) for enabled code quality and security tools.
- **Documentation-First:** Encourages clear documentation from the start.
- **Extensible:** Easily update or extend for new frameworks and languages.

## Project Structure

```
structura-solution-base-template/
├── .azure/                # Azure Pipelines and related files
│   └── azure-pipelines.yml
├── .devcontainer/         # Dev container configuration
│   └── devcontainer.json
├── .github/               # GitHub workflows
│   └── workflows/
│       └── github-actions.yml
├── .vscode/               # VSCode settings and launch configs
│   └── launch.json
├── docs/                  # Documentation files
│   └── README.md
├── package-feed/          # Placeholder for package artifacts
├── scripts/               # Placeholder for automation scripts
├── src/                   # Source code placeholder
├── tests/                 # Test code placeholder
├── .analisys-tools.yaml   # Code quality and security tools configuration
├── .editorconfig          # Editor configuration
├── .gitignore             # Comprehensive ignore rules
├── .project_type.yml      # Project type metadata
├── CHANGELOG.md           # Changelog following Keep a Changelog
├── LICENSE                # MIT License
└── README.md              # This file
```

## Getting Started

1. **Clone this repository** to use as a starting point for your new solution.
2. **Update the placeholder files and folders** (`src/`, `tests/`, `docs/`, etc.) as needed for your specific technology stack.
3. **Add stack-specific configuration** (e.g., `package.json`, `requirements.txt`, `.sln`, etc.) to match your project requirements.
4. **Configure CI/CD** by updating the workflows in [.github/workflows/](.github/workflows/) and/or [.azure/](.azure/).

## Adapting for Different Stacks

| Stack            | Files/Folders to Add or Update                                      |
|------------------|---------------------------------------------------------------------|
| React/TypeScript | `package.json`, `tsconfig.json`, `src/`, `.eslintrc.*`, `public/`   |
| Next.js          | `package.json`, `next.config.js`, `tsconfig.json`, `src/`, `public/`|
| Python           | `requirements.txt`, `pyproject.toml`, `src/` or `app/`, `.env.example`, `setup.py` |
| .NET             | `*.sln`, `src/`, `Directory.Build.props`, `.editorconfig`           |

## Code Quality & Security

The following tools are enabled via [.analisys-tools.yaml](.analisys-tools.yaml):

- Static analysis: ESLint, Pylint, Bandit, Sonar, CodeQL, etc.
- Dependency checks: Snyk, Dependency Check, Trivy
- Test runners: Jest, Pytest, Dotnet Test
- Formatting: Dotnet Format
- Others: CLOC, Gitleaks, SEMGRP

## Dev Container

A ready-to-use [devcontainer](.devcontainer/devcontainer.json) is provided for VS Code, supporting Node.js, Python, and .NET development.

## Contributing

Feel free to fork this template and submit pull requests for improvements or additional stack support.

##