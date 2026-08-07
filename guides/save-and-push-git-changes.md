# How to Save and Push Changes to GitHub Using Git on macOS

## Overview

This guide teaches first-time Git users how to review changes made inside a local repository, stage and commit those changes, and push the commit to GitHub. These instructions use Terminal on macOS.

## Prerequisites

Before beginning this guide, ensure you have the following:

- A Mac running macOS
- Git installed and configured
- A GitHub account
- An existing GitHub repository cloned to the Mac
- Visual Studio Code or another text editor
- At least one saved change inside the local repository

## Check the Repository Status

This section teaches the reader to use `git status` before staging or commiting changes in Git.

1. Open the cloned repository in Visual Studio Code.
2. Select **Terminal**, then **New Terminal**. 
3. Run the following command.

   ```bash
   git status
   ```
4. Review the results displayed in Terminal.

Possible outputs include:

-  `modified` which means Git already tracks the file and detects changes to it.
- `untracked` which means Git detects a new file that has not been added to version control.

## Stage the Changes

This section explains how to choose which changed file will be included in the next commit.

1. Identify the file you want to stage from the `git status` results.
2. Stage the file using the following command.

   ```bash
   git add PATH-TO-FILE
   ```

3. Replace `PATH-TO-FILE` with the file's actual name or location. 

For example: 

```bash
git add README.md
```

**Note:** `git add` stages the file but does not create a commit or upload anything to GitHub.

## Review the Staged Changes

This section confirms that the correct changes will be included before creating the commit.

1. Check which files are staged.

   ```bash
   git status
   ```

2. Confirm the intended files appear under `Changes to be committed`. 
3. Review the actual edits inside the staged files.

   ```bash
   git diff --staged
   ```

4. Confirm that the displayed changes are correct.

**Note:** Both commands are read-only. They display information without changing any files or Git history.

## Commit the Changes

This section explains how to create a saved record of the staged changes.

1. Create a commit using the following command.
   ```bash
   git commit -m "COMMIT MESSAGE"
   ```

2. Replace `COMMIT MESSAGE` with a short description of the changes while keeping the quotation marks.
3. Confirm that Terminal displays a commit summary.

For example: 
```bash 
git commit -m "Add installation guide"
```

**Note:** Creating a commit saves the changes locally but does not upload them to GitHub.

## Push the Commit to GitHub

Pushing sends committed changes from the local repository to GitHub.

1. Push the commit to the `main` branch on GitHub.

   ```bash
   git push origin main
   ```
2. Wait for Git to finish uploading the commit.
3. Confirm that the Terminal output ends with `main -> main`. 

**Note:**

- `origin` is the saved name for the GitHub repository.
- `main` is the branch receiving the commit.
- `git push` uploads committed changes. It does not upload unstaged or uncommitted changes.

## Verify the Changes on GitHub

This section confirms that the push successfully updated the online repository.

1. Open the repository on GitHub.
2. Refresh the page if the repository was already open.
3. Confirm that the latest commit message appears above the list of files.
4. Open the changed file.
5. Confirm that the new content appears correctly.

The local commit was successfully uploaded if the new commit and the file changes appear on GitHub.

## Troubleshooting

### Nothing to Commit

`nothing to commit, working tree clean` means Git does not detect any new changes. 

1. Save the file.
2. Confirm that it is inside the repository.
3. Run `git status` again.

### File Does Not Match

A `pathspec` error usually means the filename or location entered after `git add` is incorrect.

Run `git status` and copy the displayed file path exactly.

### Not a Git Repository

This means Terminal is not currently open inside the cloned repository.

Reopen the repository folder in Visual Studio Code and create a new Terminal there.

### Push Is Rejected

A rejected push may mean the GitHub repository contains changes that are not on the reader's Mac. Do not use a force push.

Instead, retrieve the remote changes using the following command.
```bash
git pull origin main
```

Resolve any reported conflicts before attempting `git push origin main` again.

## Next Steps

The reader is now able to stage, commit, and push changes from a local repository to GitHub. Next steps include:

- Practice making and uploading another small change.
- Learn how to use `git pull` to retrieve changes from GitHub.
- Learn how Git branches separate different areas of work.
- Create a `.gitignore` file to prevent unnecessary files from being tracked.
- Learn how to correct or reverse mistakes safely.

