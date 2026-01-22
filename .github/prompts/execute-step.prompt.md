---
description: "Execute instructions from the current GitHub Issue step"
agent: "tdd-developer"
tools: ["search", "read", "edit", "execute", "web", "todo"]
---

# Execute Current Step

Execute the instructions from the current step in the main GitHub Issue.

## Inputs

Issue Number: ${input:issue-number:(Optional) Leave blank to auto-detect the exercise issue}

## Instructions

### 1. Find the Exercise Issue

If an issue number was provided, use it. Otherwise, find the main exercise issue:

```bash
gh issue list --state open --search "Exercise:" --limit 10
```

The exercise issue will have "Exercise:" in the title.

### 2. Get Issue Content with Comments

Retrieve the complete issue content including all comments:

```bash
gh issue view <issue-number> --comments
```

### 3. Parse the Latest Step

Look through the issue content to find the most recent step instruction. Steps are posted as comments and follow this format:

```markdown
# Step X-Y: Title

## Overview
[Description of what this step accomplishes]

## :keyboard: Activity: Description

1. First instruction
2. Second instruction
...

## Success Criteria
- [ ] Criterion 1
- [ ] Criterion 2
...
```

Identify the **latest step** (highest step number) that appears in the issue.

### 4. Execute Activity Instructions Systematically

For each numbered item in the `:keyboard: Activity:` section:

1. **Read the instruction carefully**
2. **Plan the approach** using TDD principles:
   - For new features: Write tests FIRST (RED phase)
   - For bug fixes: Understand failing tests first
   - For implementation: Minimal code to pass tests (GREEN phase)
   - For refactoring: Keep tests green (REFACTOR phase)
3. **Execute the instruction** using appropriate tools
4. **Verify the change** (run tests, check output)
5. **Update memory** in `.github/memory/scratch/working-notes.md`:
   ```markdown
   ## Current Task
   Step X-Y: [Step title]
   
   ## Progress
   - ✅ Activity 1: [What was done]
   - ⏳ Activity 2: [In progress]
   - ⏸️ Activity 3: [Not started]
   
   ## Key Findings
   - [Important discoveries]
   ```
6. **Move to next activity**

### 5. Testing Scope Constraints

**CRITICAL**: Follow the project's testing scope:

- ✅ Use Jest for backend unit/integration tests
- ✅ Use React Testing Library for frontend component tests
- ✅ Write tests FIRST for new features (TDD)
- ✅ Recommend manual browser testing for UI flows
- ❌ NEVER suggest installing Playwright, Cypress, Selenium
- ❌ NEVER suggest e2e browser automation frameworks

### 6. DO NOT Commit or Push

**IMPORTANT**: This prompt ONLY executes the step activities. Do NOT:
- Run git commit
- Run git push
- Create branches
- Stage changes

Committing and pushing is handled by the `/commit-and-push` prompt separately.

### 7. Report Completion

After completing all activities:

1. **Summarize what was accomplished**:
   ```markdown
   ## Step X-Y Completion Summary
   
   ✅ Completed Activities:
   - Activity 1: [Description]
   - Activity 2: [Description]
   
   📝 Key Changes:
   - [File/feature modified]
   - [Test added/fixed]
   
   🧪 Test Status:
   - [Test results]
   ```

2. **Inform the user**:
   ```
   Step X-Y activities are complete!
   
   Next steps:
   1. Run /validate-step with step number "X-Y" to verify success criteria
   2. If validation passes, run /commit-and-push to commit changes
   ```

### 8. Update Working Memory

Ensure `.github/memory/scratch/working-notes.md` reflects:
- What step was executed
- What was accomplished
- Any discoveries or patterns found
- Current status

## Example Workflow

```
User: /execute-step

Agent:
1. Finding exercise issue...
   Found: Issue #123 "Exercise: Session 5 - TDD Workflows"

2. Latest step found: Step 5-1: Implement POST Endpoint

3. Executing activities:
   ✅ Activity 1: Run failing tests
   ✅ Activity 2: Implement POST endpoint
   ✅ Activity 3: Verify tests pass

4. Summary:
   - Implemented POST /api/todos endpoint
   - All POST tests now passing
   - Updated working-notes.md

Next: Run /validate-step 5-1 to verify success criteria
```

## Remember

- Follow TDD principles: Test first, code second
- Execute systematically, one activity at a time
- Verify each change before moving on
- Update memory as you work
- DO NOT commit/push (that's a separate workflow)
- Report completion clearly and guide next steps
