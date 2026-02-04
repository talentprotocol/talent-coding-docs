# test

Run the full test suite and systematically fix any failures.

## Process

1. **Run all checks:**
   ```bash
   npx turbo run lint check-types && npm test
   ```

2. **On failure:**
   - Fix one issue at a time
   - Re-run after each fix
   - Never skip or disable tests without explicit user approval

3. **Report:**
   - ✅ All checks pass / ❌ N issues found
   - Brief summary of fixes made
