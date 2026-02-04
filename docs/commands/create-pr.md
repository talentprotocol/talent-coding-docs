# create-pr

## Overview
Create a well-structured pull request with proper description, labels, and reviewers.

## Steps
1. **Pre-flight check**
   - Ask the user: "Have you run `/review-pr` in a fresh session? (yes/no)"
   - If no, prompt them to run it first before creating the PR

2. **Prepare branch**
   - Ensure all changes are committed
   - Push branch to remote
   - Verify branch is up to date with main

3. **Write PR description**
   - Summarize changes clearly
   - Include context and motivation
   - List any breaking changes
   - Add screenshots if UI changes

4. **Set up PR**
   - Create PR with descriptive title
   - Add appropriate labels (by default should be "talent-app", but ask user to confirm)
   - Assign reviewers (by default assign to @simaonogueira101 and @0xleal, but ask user to confirm)
   - Make me (@filmacedo) the Assignee
   - Link related issues

## PR Template
- [ ] Feature A
- [ ] Bug fix B
- [ ] Unit tests pass
- [ ] Manual testing completed
