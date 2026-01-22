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

---

## Express Input Validation Pattern

**Context**: REST API endpoints that accept user input (POST, PUT, PATCH requests)

**Problem**: Need to validate required fields and return appropriate HTTP status codes before processing

**Solution**: Check for required fields early in the handler, return 400 Bad Request with error message if validation fails, use early returns to avoid nesting

**Example**:
```javascript
// POST endpoint with validation
app.post('/api/todos', (req, res) => {
  const { title } = req.body;
  
  // Validate required field
  if (!title || title.trim() === '') {
    return res.status(400).json({ error: 'Title is required' });
  }
  
  // Process valid request
  const newTodo = { id: nextId++, title, completed: false };
  todos.push(newTodo);
  res.status(201).json(newTodo);
});
```

**Related Files**:
- `packages/backend/src/app.js` - POST /api/todos validation

**Notes**:
- Use 400 for client errors (missing/invalid input)
- Use 404 for resource not found
- Use 500 for server errors
- Always include descriptive error messages
- Check both undefined and empty strings for text fields

---

## Toggle Boolean State Pattern

**Context**: Endpoints that need to flip a boolean value between true/false

**Problem**: How to toggle a boolean value without checking current state

**Solution**: Use the NOT operator (!) to flip the current value: `value = !value`

**Example**:
```javascript
// ✅ CORRECT - Toggle using NOT operator
app.patch('/api/todos/:id/toggle', (req, res) => {
  const todo = todos.find(t => t.id === id);
  todo.completed = !todo.completed; // Flips true↔false
  res.json(todo);
});

// ❌ INCORRECT - Always sets to same value
app.patch('/api/todos/:id/toggle', (req, res) => {
  const todo = todos.find(t => t.id === id);
  todo.completed = true; // BUG: Never toggles to false!
  res.json(todo);
});
```

**Related Files**:
- `packages/backend/src/app.js` - PATCH /api/todos/:id/toggle

**Notes**:
- The NOT operator (!) always produces the opposite boolean
- No conditional logic needed
- More concise and less error-prone than if/else

---

## Array Mutation with splice Pattern

**Context**: Removing items from an array by index

**Problem**: Need to delete an item from an array and handle case where item doesn't exist

**Solution**: Use `findIndex()` to locate item, check for -1 (not found), then use `splice()` to remove

**Example**:
```javascript
// DELETE endpoint with splice
app.delete('/api/todos/:id', (req, res) => {
  const id = parseInt(req.params.id);
  const index = todos.findIndex(t => t.id === id);
  
  if (index === -1) {
    return res.status(404).json({ error: 'Todo not found' });
  }
  
  todos.splice(index, 1); // Remove 1 item at index
  res.json({ message: 'Todo deleted' });
});
```

**Related Files**:
- `packages/backend/src/app.js` - DELETE /api/todos/:id

**Notes**:
- `findIndex()` returns -1 when item not found
- `splice(index, 1)` modifies array in-place
- Always check for -1 before calling splice
- Alternative: `filter()` creates new array (non-mutating)

---
