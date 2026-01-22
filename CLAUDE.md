# CLAUDE.md - AI Assistant Guide

**Last Updated:** 2026-01-22
**Repository:** mukhramvishwakarma19-dotcom/claude
**Current Branch:** `claude/claude-md-mkp9ab7owrtxsqgz-iaU17`

---

## Repository Status

⚠️ **This repository is currently empty and awaiting initial project setup.**

This document serves as a comprehensive guide for AI assistants working on this codebase. As the project evolves, this document should be updated to reflect the current state, structure, and conventions.

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Technology Stack](#technology-stack)
4. [Development Workflow](#development-workflow)
5. [Key Conventions](#key-conventions)
6. [Testing Strategy](#testing-strategy)
7. [Build and Deployment](#build-and-deployment)
8. [Git Workflow](#git-workflow)
9. [AI Assistant Guidelines](#ai-assistant-guidelines)
10. [Common Tasks](#common-tasks)

---

## Repository Overview

### Purpose
<!-- TODO: Describe the project's purpose and goals -->

### Current State
- **Status:** Empty repository (initialized)
- **Commits:** None
- **Files:** None (awaiting initial commit)

### Key Stakeholders
<!-- TODO: List key stakeholders, maintainers, or owners -->

---

## Codebase Structure

### Directory Layout

```
/
├── .git/                 # Git repository metadata
└── CLAUDE.md            # This file
```

**Note:** As the project grows, update this section with the actual directory structure.

### Recommended Structure (Template)

```
/
├── src/                 # Source code
│   ├── components/      # Reusable components
│   ├── services/        # Business logic and services
│   ├── utils/           # Utility functions
│   └── types/           # Type definitions (TypeScript)
├── tests/               # Test files
├── docs/                # Documentation
├── config/              # Configuration files
├── scripts/             # Build and utility scripts
├── public/              # Static assets (if applicable)
├── .github/             # GitHub workflows and templates
├── package.json         # Project dependencies (Node.js)
├── tsconfig.json        # TypeScript configuration
├── .gitignore           # Git ignore patterns
├── README.md            # Project documentation
└── CLAUDE.md            # AI assistant guide (this file)
```

---

## Technology Stack

### Core Technologies
<!-- TODO: Fill in as technologies are added -->

- **Language:** TBD
- **Framework:** TBD
- **Runtime:** TBD

### Development Tools
<!-- TODO: Fill in as tools are configured -->

- **Package Manager:** TBD
- **Build Tool:** TBD
- **Linter:** TBD
- **Formatter:** TBD
- **Testing Framework:** TBD

### Dependencies
<!-- TODO: List key dependencies once package.json is created -->

---

## Development Workflow

### Initial Setup

1. **Clone the repository:**
   ```bash
   git clone http://127.0.0.1:54783/git/mukhramvishwakarma19-dotcom/claude
   cd claude
   ```

2. **Install dependencies:**
   ```bash
   # TODO: Add installation commands once package manager is chosen
   # npm install / yarn install / pnpm install
   ```

3. **Configure environment:**
   ```bash
   # TODO: Add environment setup instructions
   ```

### Development Server

```bash
# TODO: Add dev server commands
```

### Code Quality Checks

```bash
# TODO: Add linting, formatting, and type-checking commands
```

---

## Key Conventions

### Code Style

#### Naming Conventions
<!-- TODO: Define naming conventions -->

- **Files:** TBD (e.g., camelCase, kebab-case, PascalCase)
- **Variables:** TBD (e.g., camelCase)
- **Constants:** TBD (e.g., UPPER_SNAKE_CASE)
- **Functions:** TBD (e.g., camelCase)
- **Classes:** TBD (e.g., PascalCase)
- **Types/Interfaces:** TBD (e.g., PascalCase)

#### File Organization
<!-- TODO: Define file organization patterns -->

- One component/module per file
- Co-locate tests with source files or in separate test directory
- Group related functionality together

#### Comments and Documentation

- Use JSDoc/TSDoc for function documentation
- Comment complex logic and business rules
- Keep comments up-to-date with code changes
- Avoid obvious comments (code should be self-documenting)

### Architecture Patterns
<!-- TODO: Document architectural patterns once established -->

- **Design Pattern:** TBD
- **State Management:** TBD
- **API Communication:** TBD
- **Error Handling:** TBD

---

## Testing Strategy

### Test Structure
<!-- TODO: Define test structure -->

```
tests/
├── unit/           # Unit tests
├── integration/    # Integration tests
└── e2e/           # End-to-end tests
```

### Running Tests

```bash
# TODO: Add test commands
# npm test / yarn test / pnpm test
```

### Test Coverage

```bash
# TODO: Add coverage commands
```

### Testing Best Practices

- Write tests for all new features
- Maintain test coverage above X% (TODO: define threshold)
- Test edge cases and error conditions
- Keep tests isolated and independent
- Use descriptive test names

---

## Build and Deployment

### Build Process

```bash
# TODO: Add build commands
# npm run build / yarn build / pnpm build
```

### Build Artifacts
<!-- TODO: Define build output -->

### Deployment
<!-- TODO: Document deployment process -->

---

## Git Workflow

### Branch Naming Convention

- **Feature branches:** `claude/<descriptive-name>-<session-id>`
- **Main branch:** `main` or `master` (TODO: confirm)
- **Development branch:** TBD

### Branch Strategy

Current working branch: `claude/claude-md-mkp9ab7owrtxsqgz-iaU17`

**Important:** All AI assistant development should happen on branches matching the pattern:
- Prefix: `claude/`
- Suffix: session ID
- Example: `claude/feature-name-iaU17`

### Commit Message Format

Use clear, descriptive commit messages following this format:

```
<type>: <subject>

<body>

<footer>
```

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Code style changes (formatting, no logic change)
- `refactor:` Code refactoring
- `test:` Adding or updating tests
- `chore:` Maintenance tasks

**Example:**
```
feat: add user authentication module

Implement JWT-based authentication with login and logout functionality.
Includes password hashing and token validation.

Closes #123
```

### Push Procedure

```bash
# Always use -u flag for first push
git push -u origin <branch-name>

# Branch name MUST start with 'claude/' and end with session ID
```

**Retry Policy:** If push fails due to network errors, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s).

### Pull Request Guidelines

1. Create PR from feature branch to main branch
2. Use descriptive PR title and description
3. Reference related issues
4. Ensure all tests pass
5. Request review if applicable

---

## AI Assistant Guidelines

### General Principles

1. **Read Before Modifying**
   - Always read files before suggesting changes
   - Understand existing patterns and conventions
   - Maintain consistency with existing code

2. **Minimal Changes**
   - Make only necessary changes
   - Avoid over-engineering
   - Don't add features beyond what's requested
   - Don't refactor code unnecessarily

3. **Security First**
   - Watch for OWASP Top 10 vulnerabilities
   - Validate input at system boundaries
   - Avoid command injection, XSS, SQL injection
   - Fix security issues immediately when noticed

4. **Code Quality**
   - Write self-documenting code
   - Add comments only where logic isn't obvious
   - Follow existing patterns and conventions
   - Keep functions small and focused

5. **Testing**
   - Write tests for new features
   - Update tests when changing functionality
   - Ensure tests pass before committing

### Task Management

Use TodoWrite tool to:
- Plan multi-step tasks
- Track progress
- Break down complex work
- Provide visibility to users

### Communication

- Be concise and clear
- Avoid emojis unless requested
- Use code references with `file:line` format
- Output text directly (don't use bash echo)

### Tool Usage

- **File Operations:** Use Read, Edit, Write (not bash cat/sed/echo)
- **Search:** Use Grep/Glob for specific queries, Task/Explore for broad searches
- **Parallel Execution:** Run independent operations in parallel
- **Sequential Execution:** Chain dependent operations with &&

### What NOT to Do

- ❌ Don't commit without explicit user request
- ❌ Don't push to wrong branch
- ❌ Don't add backwards-compatibility hacks
- ❌ Don't create premature abstractions
- ❌ Don't add unused error handling
- ❌ Don't modify git config
- ❌ Don't skip hooks (--no-verify)
- ❌ Don't force push to main/master
- ❌ Don't guess at missing information

---

## Common Tasks

### Adding a New Feature

1. Read relevant existing code
2. Plan implementation (use TodoWrite)
3. Write feature code
4. Add tests
5. Update documentation
6. Commit with descriptive message
7. Push to feature branch

### Fixing a Bug

1. Read code to understand the issue
2. Identify root cause
3. Write test that reproduces bug (if possible)
4. Implement fix
5. Verify tests pass
6. Commit and push

### Refactoring Code

**Only refactor when explicitly requested by the user.**

1. Ensure tests exist and pass
2. Make incremental changes
3. Run tests after each change
4. Maintain existing functionality
5. Update documentation if needed

### Updating Documentation

1. Keep CLAUDE.md current with codebase changes
2. Update README.md for user-facing changes
3. Add inline documentation for complex logic
4. Document breaking changes clearly

---

## Project-Specific Notes

### Critical Files
<!-- TODO: List critical files that require extra care -->

### Known Issues
<!-- TODO: Document known issues or technical debt -->

### Performance Considerations
<!-- TODO: Document performance requirements or bottlenecks -->

### Security Considerations
<!-- TODO: Document security requirements or concerns -->

---

## Maintenance

### Updating This Document

This document should be updated when:
- Project structure changes
- New technologies are added
- Conventions are established or modified
- Important patterns emerge
- Common issues are identified

**Last Review:** 2026-01-22

### Version History

- **2026-01-22:** Initial CLAUDE.md created for empty repository

---

## Resources

### Documentation Links
<!-- TODO: Add links to external documentation -->

### Related Projects
<!-- TODO: List related or dependent projects -->

### Contact Information
<!-- TODO: Add contact information for questions -->

---

## Quick Reference

### Essential Commands

```bash
# Setup
git clone <repo-url>
# TODO: Add install command

# Development
# TODO: Add dev server command
# TODO: Add test command
# TODO: Add build command

# Git Operations
git status
git add .
git commit -m "message"
git push -u origin claude/<branch-name>-<session-id>

# Code Quality
# TODO: Add lint command
# TODO: Add format command
# TODO: Add type-check command
```

### Important Paths

- **Main Branch:** TBD
- **Feature Branches:** `claude/<name>-<session-id>`
- **Source Code:** TBD
- **Tests:** TBD
- **Documentation:** `/docs/` (when created)

---

**Note to AI Assistants:** This is a living document. As you work on this repository and learn more about its structure and conventions, please update this file to help future AI assistants (and human developers) understand the codebase better.
