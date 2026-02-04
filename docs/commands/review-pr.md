# review-pr

Pre-review checklist to run before asking a human to review your PR.

## Pre-flight Check

**Start fresh:** If you've been working in this session, the context may be polluted.

Ask the user: "Is this a fresh chat session? (yes/no)"
- If no: "Please start a new chat and run /review-pr again."
- If yes: Proceed with the review.

## Process

1. **Run automated checks:**
   ```bash
   npx turbo run lint check-types && npm test
   ```
   - Fix all errors and warnings before proceeding
   - If tests fail, investigate and fix the root cause

2. **Review the diff:**
   - Run `git diff main` to see all changes
   - Check for component reuse - are we duplicating existing components?
   - Verify styles match the rest of the app
   - Look for hardcoded values that should be constants or configs
   - Ensure no console.logs or debugging code left behind

3. **Code quality check:**
   - Proper error handling where needed
   - No unused imports or variables
   - Consistent naming conventions
   - Types are specific (avoid `any`)

4. **Architecture compliance:**
   - Review @coding-guidelines.md
   - Verify hooks use `isServer` pattern
   - Verify services use `unstable_cache`
   - Check semantic colors only (no `bg-gray-*`, use `bg-muted` etc.)
   - Ensure components use hooks, not direct API calls

5. **Security check:**
   - No hardcoded secrets, API keys, or credentials
   - Input validation on user-facing endpoints
   - Sensitive data not logged or exposed in errors
   - No dangerous patterns (eval, dangerouslySetInnerHTML without sanitization)

6. **Report findings:**
   - List any issues found with file locations
   - Suggest fixes or improvements
   - Confirm when all checks pass

## Output

End with a summary:
- ✅ Checks passed / ❌ Issues found
- List of changes made (if any)
- "Ready for human review" or "Fix these issues first"
