---
description: "Validate that all success criteria for the current step are met"
agent: "code-reviewer"
tools: ["search", "read", "execute", "web", "todo"]
---

# Validate Step Success Criteria

Validate that all success criteria for a specific step have been met.

## Inputs

Step Number: ${input:step-number:Step number to validate (e.g., 5-0, 5-1, 5-2)}

## Instructions

### 1. Validate Step Number Format

Ensure the step number is provided in the correct format (e.g., "5-0", "5-1", "5-2").

If not provided or incorrectly formatted:
```
ERROR: Step number is required.

Format: X-Y (e.g., 5-0, 5-1, 5-2)

Example: /validate-step 5-1

Please run /validate-step again with a valid step number.
```

### 2. Find the Exercise Issue

Use gh CLI to find the main exercise issue:

```bash
gh issue list --state open --search "Exercise:" --limit 10
```

The exercise issue will have "Exercise:" in the title.

### 3. Get Issue with Comments

Retrieve the complete issue content including all step comments:

```bash
gh issue view <issue-number> --comments
```

### 4. Locate the Step Section

Search through the issue content to find the specific step:

**Pattern to search for**: `# Step <step-number>:`

For example, if validating step 5-1, look for:
```markdown
# Step 5-1: <Title>
```

### 5. Extract Success Criteria

Find the "Success Criteria" section within that step. It will look like:

```markdown
## Success Criteria
- [ ] All tests pass
- [ ] No ESLint errors
- [ ] POST endpoint returns 201 with todo object
- [ ] New todos include id, title, completed, createdAt
```

Parse each criterion into a checklist.

### 6. Validate Each Criterion

For each success criterion, check the current workspace state:

**Common Validation Checks**:

#### ✅ "All tests pass"
```bash
npm test
```
**Pass if**: All tests pass with no failures
**Fail if**: Any test failures or errors

#### ✅ "No ESLint errors"
```bash
npm run lint
```
**Pass if**: No errors (warnings may be acceptable depending on context)
**Fail if**: Any ESLint errors

#### ✅ "Endpoint returns [specific response]"
```bash
# If tests exist for this, check test output
npm test -- --testNamePattern="<relevant test>"
```
**Pass if**: Related tests pass
**Fail if**: Tests fail or don't exist

#### ✅ "Feature works in browser" (manual verification)
```
Ask user: "Have you manually tested this feature in the browser?"
- If yes and works: ✅ Pass
- If no or doesn't work: ❌ Fail
```

#### ✅ "File/code exists"
```bash
# Check if file exists
ls <file-path>

# Or search for specific code pattern
grep -r "<pattern>" <directory>
```
**Pass if**: File/pattern found
**Fail if**: Not found

### 7. Generate Validation Report

Create a comprehensive report showing:

```markdown
## Step <step-number> Validation Report

### Success Criteria Status

✅ **Criterion 1**: All tests pass
   - Ran: npm test
   - Result: 12/12 tests passing
   
❌ **Criterion 2**: No ESLint errors
   - Ran: npm run lint
   - Result: 3 errors found in packages/backend/src/app.js
   - Details: Unused variable 'error' on line 45
   
✅ **Criterion 3**: POST endpoint returns 201
   - Verified via test: "should create a new todo"
   - Result: Test passing
   
⚠️ **Criterion 4**: Feature works in browser
   - Status: Requires manual verification
   - Action: Please test in browser and confirm

### Overall Status

**Result**: ❌ INCOMPLETE (2/4 criteria met)

### Next Steps

To complete this step:

1. **Fix ESLint errors**:
   - Run: npm run lint --workspace=packages/backend
   - Fix unused variable on line 45
   - Consider using @code-reviewer agent: `/switch code-reviewer`

2. **Manual browser testing**:
   - Start app: npm run start
   - Test POST functionality by creating a new todo
   - Verify response includes all required fields

3. **Re-validate**:
   - Run: /validate-step <step-number>
```

### 8. Provide Clear Next Actions

Based on validation results:

**If ALL criteria met** ✅:
```
🎉 Congratulations! Step <step-number> is complete!

All success criteria have been met:
✅ [List all criteria]

You can now:
1. Commit and push if not already done: /commit-and-push <branch-name>
2. Move to the next step
3. Create a Pull Request if this completes the exercise
```

**If ANY criteria NOT met** ❌:
```
Step <step-number> validation incomplete.

Completed: [X/Y criteria]
Remaining: [List incomplete criteria]

Recommended actions:
1. [Specific action for first incomplete item]
2. [Specific action for second incomplete item]

After addressing these, run: /validate-step <step-number>
```

### 9. Update Working Memory

Update `.github/memory/scratch/working-notes.md`:

```markdown
## Validation Results - Step <step-number>

**Date**: <current-date>
**Status**: [Complete/Incomplete]

**Criteria Met**: [X/Y]

**Issues Found**:
- [List any failures]

**Next Actions**:
- [List recommended actions]
```

## Example Workflow

```
User: /validate-step 5-1

Agent:
1. Finding exercise issue...
   Issue #123: "Exercise: Session 5 - TDD Workflows"

2. Locating Step 5-1...
   Found: "Step 5-1: Implement POST Endpoint"

3. Extracting success criteria...
   - All POST tests pass
   - No ESLint errors in backend
   - Endpoint returns 201 with correct structure

4. Validating criteria...

   ✅ All POST tests pass
      npm test -- --testNamePattern="POST"
      3/3 tests passing
   
   ❌ No ESLint errors in backend
      npm run lint --workspace=packages/backend
      2 unused variables found
   
   ✅ Endpoint returns 201 with correct structure
      Verified via passing tests

5. Results: 2/3 criteria met

Next steps:
1. Fix ESLint errors using @code-reviewer
2. Re-run /validate-step 5-1
```

## Validation Automation

For common checks, use these commands:

**Test Status**:
```bash
npm test 2>&1 | grep -E "(PASS|FAIL|Tests:)"
```

**Lint Status**:
```bash
npm run lint 2>&1 | grep -E "(error|warning|✖|problems)"
```

**File Existence**:
```bash
test -f <file-path> && echo "EXISTS" || echo "MISSING"
```

## Remember

- Be thorough but efficient in validation
- Provide specific, actionable feedback
- Use automated checks when possible
- Ask for manual verification when needed
- Report clearly: ✅ Pass, ❌ Fail, ⚠️ Needs verification
- Guide user on next steps based on results
- Update working memory with validation status
