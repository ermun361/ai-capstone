# AI‑Assisted Software‑Engineering Capstone

[![CI](https://github.com/ermun361/ai-capstone/actions/workflows/ci.yml/badge.svg)](https://github.com/ermun361/ai-capstone/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Table of Contents
- [Overview](#overview)
- [Quick‑Start](#quick-start)
- [Demo](#demo)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Scripts](#scripts)
- [Testing](#testing)
- [Linting](#linting)
- [CI/CD](#cicd)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## Overview
This repository showcases a capstone project that explores **AI‑assisted development** with Claude Code. It demonstrates how large‑language‑model tooling can speed up a typical software‑engineering workflow while still producing production‑grade code that follows the Conventional Commits convention.

### Key aspects
- Automated code generation & refactoring guided by Claude.
- Conventional‑Commit enforcement via a pre‑commit hook.
- End‑to‑end CI pipeline (lint → test → build).

## Quick‑Start
```bash
# Clone the repo
git clone https://github.com/ermun361/ai-capstone.git
cd ai-capstone

# Install dependencies (Node.js ≥ v18)
npm ci   # clean install based on package‑lock

# Start the dev server
npm start
```
Open `http://localhost:3000` (or the port printed by the server) in a browser to explore the AI‑assisted workflow.

## Demo
![Demo GIF](docs/demo.gif "Demo of AI‑assisted feature addition")
*The animation shows a new component added via an AI‑generated snippet.*

## Tech Stack
- **HTML5 / CSS3** – UI markup and styling.
- **JavaScript (ES6+)** – Core application logic.
- **Node.js v18+** – Runtime for the server and tooling.
- **Git & GitHub** – Version control, PR workflow, CI.

*Rationale*: The stack keeps the front‑end lightweight, leverages a familiar Node.js environment for scripting/CI, and lets GitHub Actions enforce the Conventional Commits standard defined in `CLAUDE.md`.

## Features
- AI‑driven code suggestions (via Claude Code) integrated directly into the development workflow.
- Conventional‑Commit enforcement with a pre‑commit hook.
- Simple CI pipeline that runs linting, tests, and a build on every push.
- Transparent documentation of AI‑generated edits for reproducibility.

## Prerequisites
- **Node.js** ≥ v18 – install from https://nodejs.org/
- **Git** – version‑control client.
- Internet access for the Claude‑Code CLI and CI runs.

## Installation
```bash
# If you haven't cloned yet
git clone https://github.com/ermun361/ai-capstone.git
cd ai-capstone

# Install exact dependencies
npm ci
```
> `npm ci` guarantees a reproducible install based on `package-lock.json`.

## Usage
1. **Start the server**
   ```bash
   npm start   # or `node server.js` if your entry point differs
   ```
2. Open `http://localhost:3000` in your browser.
3. **Run the AI helper** (replace with your actual command):
   ```bash
   npx claude-code suggest src/utils.js
   ```
4. **Commit** using Conventional Commits:
   ```bash
   git add .
   git commit -m "feat: add AI‑generated utility function"
   ```

## Project Structure
```
├─ src/                # Application source code
│   ├─ index.html
│   ├─ style.css
│   └─ app.js
├─ test/               # Test suite (Jest/Mocha)
├─ .github/
│   └─ workflows/ci.yml
├─ .gitignore
├─ package.json
└─ README.md
```

## Scripts
Useful npm scripts defined in `package.json`:
- `npm start` – launch the development server.
- `npm test` – run the test suite.
- `npm run lint` – execute ESLint (or your preferred linter).
- `npm run ci` – run the full CI pipeline (lint → test → build).

## Testing
```bash
npm test
```
If you don’t have a test framework yet, consider adding **Jest** or **Mocha**.

## Linting
```bash
npm run lint
```
The project follows the ES6+ style guidelines in `CLAUDE.md` (camelCase, small functions, minimal comments).

## CI/CD
GitHub Actions run on every push and perform:
- **Lint** – code‑style checks.
- **Test** – test suite execution.
- **Build** – production build verification.
> The CI badge at the top reflects the current status.

## Roadmap
- [ ] Automated AI‑generated documentation.
- [ ] Jest test suite with coverage reporting.
- [ ] Docker image for reproducible builds.
- [ ] VS Code extension for in‑editor AI suggestions.

## Contributing
Contributions are welcome! Follow these steps:
1. Fork the repo and create a feature branch (`git checkout -b feat/your-feature`).
2. Write clear **Conventional Commit** messages.
3. Run `npm run lint` and ensure all tests pass.
4. Open a Pull Request with a concise description.

See `CLAUDE.md` for detailed coding‑style guidelines.

## License
This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for full terms.

## Author
**Eric Munyi** – eric.munyi@example.com
[GitHub](https://github.com/ermun361) | [LinkedIn](https://linkedin.com/in/munyi-eric)
