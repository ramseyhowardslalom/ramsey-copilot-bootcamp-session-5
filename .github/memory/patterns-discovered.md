# Discovered Code Patterns

## Purpose
This file catalogs recurring patterns found in the codebase. These patterns serve as templates for implementing similar functionality in the future.

## Pattern Template

```markdown
## [Pattern Name]

**Context**: [When/where this pattern applies]
**Problem**: [What problem does this pattern solve?]
**Solution**: [How does the pattern solve it?]
**Example**: [Code example or reference to existing code]
**Related Files**: [Where this pattern is used]
**Notes**: [Additional considerations, gotchas, variations]

---
```

## Discovered Patterns

---

## Service Initialization Pattern

**Context**: At the start of service files (e.g., app.js, data services)

**Problem**: How to properly initialize service state to avoid "undefined" errors and ensure predictable behavior

**Solution**: Initialize all state variables at the top of the file, before defining routes or handlers:
- Arrays should be initialized as empty arrays: `let todos = []`
- Counters should start at 1 (for user-facing IDs): `let nextId = 1`
- Objects should be initialized as empty objects: `let cache = {}`
- Never leave state variables uninitialized (undefined)

**Example**:
```javascript
// ✅ CORRECT - Initialize at top of file
let todos = [];
let nextId = 1;

// Routes defined after initialization
app.get('/api/todos', (req, res) => {
  res.json(todos); // Safe - todos is always an array
});

app.post('/api/todos', (req, res) => {
  const todo = {
    id: nextId++, // Safe - nextId is initialized
    title: req.body.title,
    completed: false,
    createdAt: new Date().toISOString()
  };
  todos.push(todo);
  res.status(201).json(todo);
});
```

```javascript
// ❌ INCORRECT - Uninitialized state
// let todos; // undefined!
// let nextId; // undefined!

app.get('/api/todos', (req, res) => {
  res.json(todos); // Error: todos is undefined
});
```

**Related Files**:
- `packages/backend/src/app.js` - Main service initialization

**Notes**:
- This pattern prevents the most common initialization bugs
- Always initialize before defining routes/handlers
- Use `const` for state that won't be reassigned, `let` for mutable state
- Counter starting at 1 is more user-friendly than 0 for IDs

---

## Add More Patterns Below

*Document new patterns as you discover them during development.*
