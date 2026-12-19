---
name: git-add-commit-push
description: Stage all repository changes, write a commit description from the repository status and diff, and push the current branch. Activate this skill whenever the user says "push that shit", "pts", or asks for a fast Git add/commit/push workflow.
---

# Git add, commit, and push

Use this skill when the user wants to stage the current repository changes,
commit them with a description, and push the current branch.

## Workflow

1. Inspect the repository status before changing anything:

   ```sh
   git status --short
   ```

2. Review the changed files and their diff to understand what changed:

   ```sh
   git diff --stat
   git diff
   ```

3. Write a concise commit subject based on the observed changes. Prefer an
   imperative summary such as "Add 3D furniture alignment controls". Do not use
   a generic subject such as "Update files". Do not ask the user for a commit
   description unless the changes are ambiguous or potentially destructive.

4. Stage all repository changes:

   ```sh
   git add -A
   ```

5. Review the staged changes:

   ```sh
   git diff --cached --stat
   ```

6. Create the commit using the generated subject and include the required
   co-author trailer:

   ```sh
   git commit -m "<generated commit subject>" -m "Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>"
   ```

7. Push the current branch:

   ```sh
   git push
   ```

8. Report the generated commit subject and push result.

## Safety

- Do not stage or commit secrets, credentials, generated artifacts, or files
  the user did not intend to include.
- If `git status --short` shows unrelated or unexpected changes, stop and ask
  whether to include them.
- If the repository has no upstream branch, do not guess a remote or branch.
  Report that `git push` needs an upstream, and offer the exact command
  `git push -u <remote> <branch>` only after the remote and branch are known.
- If a commit or push fails, report the exact error and do not retry with
  destructive options.
