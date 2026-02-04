# ship-feature

> ⚠️ **WIP**: This command is a work in progress. Versioning and changelog workflows are not yet established.

Post-merge cleanup after a PR has been merged.

## When to Use

Run this after your PR has been merged to main.

## Process

1. **Confirm merge:**
   - Ask: "Has the PR been merged? What was the PR number?"
   - Verify the PR is closed/merged on GitHub

2. **Update GitHub issue:**
   - Close the linked issue if not auto-closed
   - Add a comment summarizing what was implemented
   - Link to the merged PR

3. **Changelog entry:** *(future)*
   - Create `docs/changelog/YYYY-MM-DD-<short-description>.md`
   - Include: what changed, why, any breaking changes
   - Keep it user-facing (not implementation details)

4. **Version bump:** *(future)*
   - Determine bump type: patch (fixes), minor (features), major (breaking)
   - Ask user to confirm before bumping

5. **Documentation:**
   - Ask: "Does this feature need documentation updates?"
   - If yes, identify what docs need updating
   - Update inline code comments if helpful for future maintainers

## Output

Summary of post-merge tasks completed:
- ✅ Issue closed
- ✅ Changelog entry created
- ✅ Docs updated (if needed)
