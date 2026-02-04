# new-feature

Start working on a new feature or bug fix connected to a GitHub issue.

## Process

1. **Get context:**
   - Ask: "What's the GitHub issue number or URL?"
   - Fetch the issue details with `gh issue view <number>`
   - Read and understand the requirements
   - Review @coding-guidelines.md to understand architecture patterns

2. **Clarify before building:**
   - If requirements are unclear, ask up to 5 clarifying questions
   - Ensure there's no ambiguity before starting implementation
   - Don't assume — if something could be interpreted multiple ways, ask

3. **Create branch:**
   - Branch from main: `git checkout main && git pull && git checkout -b <type>/<issue>-<short-description>`
   - Use `feat/` for features, `fix/` for bugs (e.g., `feat/123-add-dark-mode`)

4. **Quick validation:**
   - Summarize what needs to be done in 2-3 sentences
   - Ask: "Does this match your understanding? Anything to add or clarify?"

5. **Start working:**
   - Once confirmed, begin implementation
