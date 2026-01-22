---
description: "Global instructions for TODO application development with TDD and quality-focused workflows"
---

# TODO Application Development Guidelines

## Project Context

This is a full-stack TODO application with:
- **Frontend**: React application with modern UI components
- **Backend**: Express.js REST API
- **Development Philosophy**: Iterative, feedback-driven development
- **Current Phase**: Backend stabilization and frontend feature completion

The project emphasizes test-driven development, incremental changes, and systematic problem-solving.

## Documentation References

Consult these files to understand the project structure and standards:

- [docs/project-overview.md](../docs/project-overview.md) - Architecture, tech stack, and project structure
- [docs/testing-guidelines.md](../docs/testing-guidelines.md) - Test patterns and testing standards
- [docs/workflow-patterns.md](../docs/workflow-patterns.md) - Development workflow guidance and best practices

## Development Principles

Follow these core principles throughout development:

1. **Test-Driven Development**: Follow the Red-Green-Refactor cycle
   - Write failing tests first
   - Implement minimal code to pass
   - Refactor while maintaining green tests

2. **Incremental Changes**: Make small, testable modifications
   - One feature or fix at a time
   - Each change should be independently verifiable
   - Keep commits focused and atomic

3. **Systematic Debugging**: Use test failures as guides
   - Read error messages carefully
   - Isolate the issue with targeted tests
   - Fix root causes, not symptoms

4. **Validation Before Commit**: Ensure quality at every step
   - All tests must pass
   - No lint errors
   - Code follows project conventions

## Testing Scope

This project uses **unit tests and integration tests ONLY**:

- **Backend**: Jest + Supertest for API endpoint testing
- **Frontend**: React Testing Library for component unit and integration tests
- **UI Verification**: Manual browser testing for full user flows

**Important Constraints**:
- ❌ DO NOT suggest or implement e2e test frameworks (Playwright, Cypress, Selenium)
- ❌ DO NOT suggest browser automation tools
- ✅ Focus on unit/integration tests without e2e complexity

**Testing Approach by Context**:

- **Backend API Changes**: 
  - Write Jest tests FIRST (RED phase)
  - Run tests to confirm failure
  - Implement code to pass tests (GREEN phase)
  - Refactor as needed (REFACTOR phase)

- **Frontend Component Features**:
  - Write React Testing Library tests FIRST for component behavior (RED phase)
  - Run tests to confirm failure
  - Implement component code to pass tests (GREEN phase)
  - Refactor as needed
  - Follow with manual browser testing for full UI flows

**This is true TDD**: Test first, then code to pass the test.

## Workflow Patterns

Follow these development workflows:

### 1. TDD Workflow (Red-Green-Refactor)
1. **Red**: Write a failing test that defines desired behavior
2. **Green**: Write minimal code to make the test pass
3. **Refactor**: Improve code quality while keeping tests green
4. **Repeat**: Move to the next small increment

### 2. Code Quality Workflow
1. **Run Lint**: Execute linter to identify issues
2. **Categorize**: Group errors by type (unused vars, missing deps, etc.)
3. **Fix Systematically**: Address one category at a time
4. **Re-validate**: Run lint again to confirm fixes

### 3. Integration Workflow
1. **Identify Issue**: Clearly define the problem or requirement
2. **Debug**: Use tests and logs to understand current behavior
3. **Test**: Write or update tests to cover the change
4. **Fix**: Implement the solution
5. **Verify End-to-End**: Confirm the complete flow works

## Agent Usage

Use specialized agents for specific workflows:

### tdd-developer Agent
Use for test-related work and Red-Green-Refactor cycles:
- Writing new tests before implementation
- Fixing failing tests
- Following TDD methodology
- Test refactoring and improvement

### code-reviewer Agent
Use for code quality and linting:
- Addressing lint errors systematically
- Code quality improvements
- Ensuring adherence to project standards
- Reviewing changes before commit

## Memory System

The project uses a two-tier memory system to track development discoveries and maintain context:

### Persistent Memory
This file (`.github/copilot-instructions.md`) contains foundational principles and workflows that apply globally to the project. These are stable, well-established rules.

### Working Memory
The `.github/memory/` directory contains discoveries, patterns, and session-specific learnings:

- **session-notes.md** (committed): Historical summaries of completed development sessions
- **patterns-discovered.md** (committed): Catalog of recurring code patterns and solutions
- **scratch/working-notes.md** (NOT committed): Active session scratchpad for real-time notes

### Usage Guidelines

**During Active Development**:
- Take real-time notes in `.github/memory/scratch/working-notes.md`
- Document current task, approach, findings, decisions, and blockers
- Update as you work through TDD cycles, linting, and debugging

**At End of Session**:
- Summarize key findings into `.github/memory/session-notes.md` (new entry)
- Extract reusable patterns into `.github/memory/patterns-discovered.md`
- Commit session-notes.md and patterns-discovered.md
- Clear or archive scratch/working-notes.md for next session

**When Providing Suggestions**:
- Reference `.github/memory/patterns-discovered.md` to follow established patterns
- Review `.github/memory/session-notes.md` to understand past decisions
- Help update `.github/memory/scratch/working-notes.md` during active work

See [.github/memory/README.md](.github/memory/README.md) for comprehensive documentation on the memory system.

## Workflow Utilities

### GitHub CLI Commands

The following commands are available for workflow automation:

```bash
# List all open issues
gh issue list --state open

# Get details for a specific issue
gh issue view <issue-number>

# Get issue with all comments
gh issue view <issue-number> --comments
```

**Exercise Workflow**:
- The main exercise issue will have "Exercise:" in the title
- Individual steps are posted as comments on the main issue
- Use these commands when `/execute-step` or `/validate-step` prompts are invoked
- Parse issue comments to identify current step requirements

## Git Workflow

### Conventional Commits

Use conventional commit format for all commits:

- `feat:` - New feature
- `fix:` - Bug fix
- `chore:` - Maintenance tasks
- `docs:` - Documentation changes
- `test:` - Test additions or modifications
- `refactor:` - Code refactoring without behavior change
- `style:` - Code style/formatting changes

**Example**: `feat: add delete functionality to TODO items`

### Branch Strategy

- **Feature branches**: `feature/<descriptive-name>`
- **Bug fixes**: `fix/<descriptive-name>`
- **Main branch**: Keep stable and deployable

### Commit and Push Process

1. **Stage all changes**: `git add .`
2. **Commit with message**: `git commit -m "type: description"`
3. **Push to correct branch**: `git push origin <branch-name>`

Always verify you're on the correct branch before pushing.
