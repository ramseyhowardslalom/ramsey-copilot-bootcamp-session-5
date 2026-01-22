# Development Memory System

## Purpose

This memory system helps track patterns, decisions, and lessons learned during development. It serves as a knowledge base that both you and AI assistants can reference to maintain context across sessions and make informed decisions.

## Memory Types

### Persistent Memory
**Location**: `.github/copilot-instructions.md`

Contains foundational principles, workflows, and guidelines that apply globally to the project. These are stable, well-established rules that rarely change.

**Examples**:
- Project architecture and tech stack
- Test-driven development methodology
- Code style and conventions
- Testing scope and boundaries

### Working Memory
**Location**: `.github/memory/`

Contains discoveries, patterns, and session-specific learnings. This is dynamic and grows as you learn more about the codebase.

## Directory Structure

```
.github/memory/
├── README.md                    # This file - explains the memory system
├── session-notes.md             # Historical summaries of completed sessions
├── patterns-discovered.md       # Accumulated code patterns and best practices
└── scratch/                     # Active session work (NOT committed to git)
    ├── .gitignore               # Ignores all files in scratch/
    └── working-notes.md         # Current session's active notes
```

## File Purposes

### session-notes.md (Committed)
**Purpose**: Historical record of completed development sessions

- Permanent record of what was accomplished
- Key decisions and their rationale
- Lessons learned during the session
- Outcomes and results

**When to Update**: At the END of a development session, after work is complete

**Example Use Case**: "What approach did we take when implementing the delete endpoint in Session 3?"

### patterns-discovered.md (Committed)
**Purpose**: Catalog of recurring code patterns and solutions

- Reusable patterns found in the codebase
- Common problems and their solutions
- Anti-patterns to avoid
- File locations where patterns are used

**When to Update**: When you discover a pattern that will be useful in future work

**Example Use Case**: "How should I initialize service state in this codebase?"

### scratch/working-notes.md (NOT Committed)
**Purpose**: Scratchpad for active session work

- Current task and approach
- Real-time findings and observations
- Decisions being made right now
- Blockers and next steps
- Rough notes and todos

**When to Update**: Throughout the active development session

**Example Use Case**: "What was I working on? What did I just discover? What's next?"

**Important**: This file is ephemeral - at session end, extract key findings into `session-notes.md` and `patterns-discovered.md`, then clear it for the next session.

## Workflow Integration

### During TDD (Red-Green-Refactor)

1. **Red Phase** (Test Fails):
   - Note failing test in `scratch/working-notes.md` → Current Task
   - Document what the test expects

2. **Green Phase** (Make It Pass):
   - Record approach in `scratch/working-notes.md` → Approach
   - Document any discoveries or unusual findings

3. **Refactor Phase**:
   - If you discover a reusable pattern, add to `patterns-discovered.md`
   - Document decisions in `scratch/working-notes.md` → Decisions Made

4. **Session End**:
   - Summarize work into `session-notes.md`
   - Extract patterns into `patterns-discovered.md`

### During Linting/Code Quality

1. **Identify Errors**:
   - Log error categories in `scratch/working-notes.md`
   - Note patterns in errors (e.g., "Many unused imports in API files")

2. **Fix Systematically**:
   - Track which categories are complete
   - Document any non-obvious decisions

3. **Session End**:
   - If you discovered linting patterns, add to `patterns-discovered.md`
   - Summarize linting session in `session-notes.md`

### During Debugging

1. **Problem Discovery**:
   - Document the bug in `scratch/working-notes.md` → Current Task
   - Note symptoms and error messages

2. **Investigation**:
   - Record hypotheses in `scratch/working-notes.md` → Approach
   - Document findings as you narrow down the issue

3. **Solution**:
   - Document the root cause in `scratch/working-notes.md` → Key Findings
   - Record the fix in `scratch/working-notes.md` → Decisions Made

4. **Session End**:
   - If the bug revealed a pattern or anti-pattern, add to `patterns-discovered.md`
   - Summarize debugging session in `session-notes.md`

## How AI Uses This System

When you work with GitHub Copilot or other AI assistants:

1. **Context Awareness**: AI can read memory files to understand project history
2. **Pattern Application**: AI references `patterns-discovered.md` to follow established patterns
3. **Decision Continuity**: AI reviews `session-notes.md` to understand past decisions
4. **Active Collaboration**: AI can help update `scratch/working-notes.md` during work

**Example Prompts**:
- "Check .github/memory/patterns-discovered.md - how should I initialize this service?"
- "Review .github/memory/session-notes.md - what did we learn about error handling?"
- "Update .github/memory/scratch/working-notes.md with this finding: [discovery]"

## Best Practices

### DO ✅
- Update `scratch/working-notes.md` frequently during active work
- Extract learnings to `session-notes.md` at session end
- Document patterns as you discover them
- Use specific examples in pattern documentation
- Reference file locations in patterns
- Keep notes concise and scannable

### DON'T ❌
- Don't let `scratch/working-notes.md` grow forever (summarize and clear it)
- Don't put sensitive data in any memory files
- Don't duplicate content between files
- Don't forget to commit `session-notes.md` and `patterns-discovered.md`
- Don't commit `scratch/` directory (it's gitignored)

## Memory Lifecycle

```
Active Session:
  1. Work on feature/fix
  2. Update scratch/working-notes.md in real-time
  3. Discover patterns or make decisions
  4. Complete work

End of Session:
  5. Review scratch/working-notes.md
  6. Extract key findings → session-notes.md (new entry)
  7. Extract patterns → patterns-discovered.md (new pattern or update existing)
  8. Clear or archive scratch/working-notes.md
  9. Commit session-notes.md and patterns-discovered.md

Next Session:
  10. Review session-notes.md for context
  11. Reference patterns-discovered.md for guidance
  12. Start fresh in scratch/working-notes.md
```

## Example Workflow

**Scenario**: Implementing the DELETE endpoint for todos

1. **Start Session**: Create entry in `scratch/working-notes.md`:
   ```markdown
   ## Current Task
   Implement DELETE /api/todos/:id endpoint
   
   ## Approach
   - TDD: Run failing test first
   - Implement minimal code to pass
   - Add error handling
   ```

2. **During Work**: Add findings:
   ```markdown
   ## Key Findings
   - Array.findIndex() returns -1 when not found
   - Must return 404 for non-existent IDs
   - Array.splice() modifies array in-place
   ```

3. **End Session**: Summarize in `session-notes.md`:
   ```markdown
   ## Session 2025-01-22: DELETE Endpoint Implementation
   - Implemented DELETE /api/todos/:id
   - All tests passing
   - Key finding: Use findIndex() + splice() pattern
   ```

4. **Document Pattern** in `patterns-discovered.md`:
   ```markdown
   ## Array Item Deletion Pattern
   **Problem**: Delete item from in-memory array by ID
   **Solution**: Use findIndex() to locate, check for -1, then splice()
   **Example**: See packages/backend/src/app.js - DELETE endpoint
   ```

Now the pattern is preserved for future endpoints!

---

**Remember**: This system works best when used consistently. Think of it as a conversation with your future self and future AI collaborators.
