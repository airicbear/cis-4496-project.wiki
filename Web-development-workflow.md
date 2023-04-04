## Steps

1. Make changes to website in `vercel` branch.

2. Stage and commit changes in `vercel` branch. (If needed, squash multiple commits into one)

3. Checkout to different branch (e.g., `website` branch).

4. Use `git cherry-pick` to cherry pick the changes from `vercel` branch onto current (`website`) branch.

5. `git push origin website`

6. Create new pull request from `website` to `master` branch.

7. Review changes and then squash and commit changes.