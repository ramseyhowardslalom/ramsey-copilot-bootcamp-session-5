---
description: "Analyze changes, generate commit message, and push to feature branch"
tools: ["read", "execute", "todo"]
---

# Commit and Push Changes

Analyze current changes, generate a conventional commit message, and push to a feature branch.

## Inputs

Branch Name: ${input:branch-name:Feature branch name (e.g., feature/step-5-1, fix/toggle-bug)}

## Instructions

### 1. Validate Branch Name

Ensure a branch name was provided. If not:

```
ERROR: Branch name is required.

Please provide a branch name following these patterns:
- feature/<descriptive-name> (e.g., feature/step-5-1)
- fix/<descriptive-name> (e.g., fix/toggle-bug)
- chore/<descriptive-name> (e.g., chore/lint-cleanup)

Run /commit-and-push again with a branch name.
```

### 2. Analyze Changes

Get the current git diff to understand what changed:

```bash
git status
git diff
```

Review the changes and categorize them:
- New features added
- Bugs fixed
- Tests added/modified
- Refactoring performed
- Documentation updated
- Linting/code quality improvements

### 3. Generate Conventional Commit Message

Based on the changes, create a commit message following the conventional commit format:

**Format**: `<type>: <description>`

**Types**:
- `feat:` - New feature
- `fix:` - Bug fix
- `test:` - Test additions or modifications
- `refactor:` - Code refactoring without behavior change
- `chore:` - Maintenance tasks (linting, dependencies)
- `docs:` - Documentation changes
- `style:` - Code style/formatting changes

**Examples**:
```
feat: implement POST /api/todos endpoint
fix: correct toggle functionality to properly switch state
test: add integration tests for DELETE endpoint
refactor: extract validation logic into separate function
chore: resolve ESLint unused variable warnings
```

**Guidelines**:
- Use imperative mood ("add" not "added")
- Keep under 72 characters
- Be specific and descriptive
- Reference step number if applicable (e.g., "feat: implement DELETE endpoint (Step 5-3)")

### 4. Create or Switch to Branch

**If branch doesn't exist**, create it:
```bash
git checkout -b <branch-name>
```

**If branch exists**, switch to it:
```bash
git checkout <branch-name>
```

**CRITICAL**: ONLY use the user-provided branch name. NEVER commit directly to `main` or any other branch.

### 5. Stage All Changes

```bash
git add .
```

Verify what will be committed:
```bash
git status
```

### 6. Commit with Generated Message

```bash
git commit -m "<generated-commit-message>"
```

### 7. Push to Remote

Push to the specified feature branch:

```bash
git push origin <branch-name>
```

If this is the first push for this branch, git will automatically set up tracking.

### 8. Report Success

After successful push, provide a summary:

```markdown
## Commit and Push Complete ✅

**Branch**: <branch-name>
**Commit Message**: <commit-message>

**Changes Committed**:
- [List of files changed]

**Next Steps**:
1. Continue working on more changes, or
2. Create a Pull Request if step is complete
3. Run /validate-step to verify success criteria
```

## Example Workflow

```
User: /commit-and-push feature/step-5-1

Agent:
1. Analyzing changes...
   - Modified: packages/backend/src/app.js
   - Modified: packages/backend/__tests__/app.test.js
   
2. Generated commit message:
   "feat: implement POST /api/todos endpoint (Step 5-1)"

3. Creating branch 'feature/step-5-1'...

4. Staging changes...
   2 files staged

5. Committing...
   [feature/step-5-1 a1b2c3d] feat: implement POST /api/todos endpoint (Step 5-1)
   2 files changed, 45 insertions(+), 2 deletions(-)

6. Pushing to origin...
   Branch 'feature/step-5-1' set up to track 'origin/feature/step-5-1'.

✅ Complete! Changes pushed to feature/step-5-1
```

## Branch Naming Conventions

Follow these patterns:

- `feature/step-X-Y` - For exercise step implementations
- `feature/<descriptive-name>` - For new features
- `fix/<bug-description>` - For bug fixes
- `chore/<task-description>` - For maintenance tasks

**Examples**:
```
feature/step-5-1
feature/delete-todos
fix/toggle-always-true
chore/eslint-cleanup
```

## Error Handling

If git operations fail:

1. **Check for uncommitted changes**:
   ```bash
   git status
   ```

2. **Check current branch**:
   ```bash
   git branch
   ```

3. **If push fails**, check for upstream issues:
   ```bash
   git push --set-upstream origin <branch-name>
   ```

4. **Report the error** and suggest resolution steps to the user

## Remember

- Always use the user-provided branch name
- Never commit to main directly
- Generate descriptive, conventional commit messages
- Verify changes before committing
- Push to the correct remote branch
- Provide clear success feedback
